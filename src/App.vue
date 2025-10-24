<script setup>
import { computed, ref } from 'vue';

const entries = ref([]);
const isDragOver = ref(false);
const errorMessage = ref('');
const fileInput = ref(null);

const annotations = computed(() =>
  entries.value.map((entry) => ({
    orig_img: entry.orig_img,
    faces: entry.faces.map((face) => ({
      image: face.file,
      label: face.label,
    })),
  }))
);

const hasData = computed(() => entries.value.length > 0);

const baseImagePath = '/find_host_test_set/';

const imageSrc = (fileName) => {
  if (!fileName) {
    return '';
  }

  const normalized = String(fileName).replace(/^\.\//, '');

  if (/^(https?:)?\/\//.test(normalized) || normalized.startsWith('/')) {
    return normalized;
  }

  const trailingSlash = baseImagePath.endsWith('/') ? baseImagePath : `${baseImagePath}/`;
  const leadingRemoved = normalized.startsWith('/') ? normalized.slice(1) : normalized;

  return `${trailingSlash}${leadingRemoved}`;
};

const toggleFace = (entryIndex, faceIndex) => {
  const face = entries.value[entryIndex].faces[faceIndex];
  face.label = face.label === 1 ? 0 : 1;
};

const createEntry = (rawEntry, index) => {
  if (!rawEntry || typeof rawEntry !== 'object') {
    throw new Error(`Entry ${index + 1} must be an object`);
  }

  if (!rawEntry.orig_img) {
    throw new Error(`Entry ${index + 1} is missing "orig_img"`);
  }

  const faces = Array.isArray(rawEntry.faces) ? rawEntry.faces : [];

  return {
    orig_img: String(rawEntry.orig_img),
    faces: faces.map((faceFile, faceIndex) => {
      if (!faceFile) {
        throw new Error(`Face ${faceIndex + 1} in entry ${index + 1} is invalid`);
      }

      return {
        file: String(faceFile),
        label: 0,
      };
    }),
  };
};

const loadEntries = (rawData) => {
  if (!Array.isArray(rawData)) {
    throw new Error('JSON must be an array of entries');
  }

  entries.value = rawData.map((entry, index) => createEntry(entry, index));
};

const handleFile = async (file) => {
  if (!file) {
    return;
  }

  if (file.type && file.type !== 'application/json' && !file.name.toLowerCase().endsWith('.json')) {
    errorMessage.value = 'Please provide a JSON file.';
    return;
  }

  errorMessage.value = '';

  try {
    const text = await file.text();
    const parsed = JSON.parse(text);
    loadEntries(parsed);
  } catch (error) {
    if (error instanceof Error) {
      errorMessage.value = error.message;
    } else {
      errorMessage.value = 'Unknown error while loading JSON.';
    }
  }
};

const onFileChange = async (event) => {
  const [file] = event.target.files ?? [];
  await handleFile(file);
  event.target.value = '';
};

const onDrop = async (event) => {
  isDragOver.value = false;
  const [file] = event.dataTransfer.files ?? [];
  await handleFile(file);
};

const triggerFileDialog = () => {
  fileInput.value?.click();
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
  <div
    class="app"
    @dragenter.prevent="isDragOver = true"
    @dragover.prevent
    @dragleave.prevent="isDragOver = false"
  >
    <input
      ref="fileInput"
      class="hidden-input"
      type="file"
      accept="application/json"
      @change="onFileChange"
    />

    <section
      v-if="!hasData"
      class="drop-zone"
      :class="{ 'is-over': isDragOver }"
      role="button"
      tabindex="0"
      @click="triggerFileDialog"
      @keydown.enter.prevent="triggerFileDialog"
      @keydown.space.prevent="triggerFileDialog"
      @drop.prevent="onDrop"
    >
      <div class="drop-content">
        <h1>Load annotations data.json</h1>
        <p>Drag and drop your dataset JSON here, or click to choose a file from your computer.</p>
        <p class="hint">Expected format: an array of objects with "orig_img" and "faces" file names.</p>
        <button type="button" class="pick-button" @click.stop="triggerFileDialog">
          Choose File
        </button>
      </div>
    </section>

    <header v-else class="app-header">
      <div class="heading">
        <h1>Face Annotation</h1>
        <p>Select a face to mark it as positive. Unselected faces default to negative.</p>
      </div>
      <div class="header-actions">
        <button class="secondary-button" type="button" @click="triggerFileDialog">
          Load Another File
        </button>
        <button class="export-button" type="button" @click="exportAnnotations">
          Export Annotations
        </button>
      </div>
    </header>

    <main v-if="hasData" class="entries">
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
          <span class="image-caption">{{ entry.orig_img }}</span>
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
            <span class="image-caption">{{ face.file }}</span>
          </button>
        </div>
      </section>
    </main>

    <p v-if="errorMessage" class="error-message" role="alert">
      {{ errorMessage }}
    </p>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  padding: 1.5rem;
  background: #f4f6f8;
  color: #1f2933;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.hidden-input {
  position: absolute;
  width: 0.1px;
  height: 0.1px;
  opacity: 0;
  overflow: hidden;
  z-index: -1;
}

.drop-zone {
  flex: 1;
  border: 2px dashed #94a3b8;
  border-radius: 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 4rem 1rem;
  background: rgba(255, 255, 255, 0.7);
  cursor: pointer;
  transition: border-color 0.2s ease-in-out, background 0.2s ease-in-out, transform 0.2s ease-in-out;
}

.drop-zone.is-over {
  border-color: #2563eb;
  background: rgba(37, 99, 235, 0.08);
  transform: scale(1.01);
}

.drop-content {
  max-width: 460px;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.drop-content h1 {
  margin: 0;
  font-size: 1.9rem;
  font-weight: 600;
}

.hint {
  margin: 0;
  font-size: 0.95rem;
  color: #4b5563;
}

.pick-button {
  align-self: center;
  padding: 0.65rem 1.25rem;
  border-radius: 0.5rem;
  border: none;
  background: #2563eb;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease-in-out, transform 0.2s ease-in-out;
}

.pick-button:hover,
.pick-button:focus-visible {
  background: #1d4ed8;
  transform: translateY(-1px);
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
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

.header-actions {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.secondary-button {
  background: #e2e8f0;
  color: #1f2933;
  border: none;
  border-radius: 0.5rem;
  padding: 0.65rem 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease-in-out;
}

.secondary-button:hover,
.secondary-button:focus-visible {
  background: #cbd5f5;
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
  gap: 1.25rem;
}

.entry {
  display: flex;
  gap: 1.5rem;
  padding: 1rem;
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

.error-message {
  margin: 0;
  color: #b91c1c;
  font-weight: 600;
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
