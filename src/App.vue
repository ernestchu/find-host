<script setup>
import { computed, ref } from 'vue';
import rawEntries from '../data.json';

const entries = ref(
  rawEntries.map((entry) => ({
    orig_img: entry.orig_img,
    faces: (entry.faces ?? []).map((faceFile) => ({
      file: faceFile,
      label: 0,
    })),
  }))
);

const annotations = computed(() =>
  entries.value.map((entry) => ({
    orig_img: entry.orig_img,
    faces: entry.faces.map((face) => ({
      image: face.file,
      label: face.label,
    })),
  }))
);

const imageSrc = (fileName) => `/find_host_test_set/${fileName}`;

const toggleFace = (entryIndex, faceIndex) => {
  const face = entries.value[entryIndex].faces[faceIndex];
  face.label = face.label === 1 ? 0 : 1;
};

const exportAnnotations = () => {
  const payload = annotations.value;
  const blob = new Blob([JSON.stringify(payload, null, 2)], {
    type: 'application/json',
  });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
  link.href = url;
  link.download = `annotations-${timestamp}.json`;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);
};
</script>

<template>
  <div class="app">
    <header class="app-header">
      <div class="heading">
        <h1>Face Annotation</h1>
        <p>Select a face to mark it as positive. Unselected faces default to negative.</p>
      </div>
      <button class="export-button" type="button" @click="exportAnnotations">
        Export Annotations
      </button>
    </header>

    <main class="entries">
      <section
        v-for="(entry, entryIndex) in entries"
        :key="entry.orig_img"
        class="entry"
        aria-label="annotation entry"
      >
        <div class="entry-orig">
          <img
            class="entry-image"
            :src="imageSrc(entry.orig_img)"
            :alt="`Original image ${entry.orig_img}`"
          />
          <!-- <span class="image-caption">{{ entry.orig_img }}</span> -->
        </div>

        <div class="entry-faces" role="list">
          <button
            v-for="(face, faceIndex) in entry.faces"
            :key="face.file"
            type="button"
            class="face-button"
            :class="{ active: face.label === 1 }"
            role="listitem"
            @click="toggleFace(entryIndex, faceIndex)"
          >
            <img
              class="face-image"
              :src="imageSrc(face.file)"
              :alt="`Face image ${face.file}`"
            />
            <!-- <span class="image-caption">{{ face.file }}</span> -->
          </button>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  padding: 1.5rem;
  background: #f4f6f8;
  color: #1f2933;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1.5rem;
  gap: 1rem;
  flex-wrap: wrap;
}

.heading h1 {
  margin: 0;
  font-size: 1.75rem;
  font-weight: 600;
}

.heading p {
  margin: 0.25rem 0 0;
  color: #4b5563;
  font-size: 0.95rem;
}

.export-button {
  background: #2563eb;
  color: #fff;
  border: none;
  border-radius: 0.5rem;
  padding: 0.65rem 1.25rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease-in-out;
}

.export-button:hover,
.export-button:focus-visible {
  background: #1d4ed8;
}

.entries {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.entry {
  display: flex;
  gap: 1.5rem;
  padding: 0.5rem;
  border-radius: 0.75rem;
  background: #fff;
  box-shadow: 0 6px 18px rgba(15, 23, 42, 0.08);
  flex-wrap: wrap;
}

.entry-orig {
  max-width: 280px;
  flex: 1 1 220px;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.entry-image {
  width: 100%;
  border-radius: 0.75rem;
  border: 1px solid #d1d5db;
  object-fit: cover;
  background: #e5e7eb;
}

.entry-faces {
  display: flex;
  gap: 0.75rem;
  flex: 3 1 400px;
  flex-wrap: wrap;
  align-content: flex-start;
}

.face-button {
  position: relative;
  border: 2px solid transparent;
  border-radius: 0.75rem;
  background: #f8fafc;
  padding: 0.5rem;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  align-items: center;
  min-width: 130px;
  transition: border 0.2s ease-in-out, box-shadow 0.2s ease-in-out, background 0.2s ease-in-out;
}

.face-button:hover,
.face-button:focus-visible {
  border-color: #cbd5f5;
  background: #eef2ff;
}

.face-button.active {
  border-color: #15803d;
  background: #ecfdf5;
  box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.15);
}

.face-image {
  width: 120px;
  height: 120px;
  border-radius: 0.5rem;
  object-fit: cover;
  background: #e5e7eb;
  border: 1px solid #d1d5db;
}

.image-caption {
  font-size: 0.75rem;
  color: #6b7280;
  text-align: center;
  word-break: break-all;
}

@media (max-width: 768px) {
  .entry {
    flex-direction: column;
  }

  .entry-faces {
    justify-content: flex-start;
  }
}
</style>
