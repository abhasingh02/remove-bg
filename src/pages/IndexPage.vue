<template>
  <q-header class="bg-primary text-white q-py-xs">
    <q-toolbar>
      <q-btn flat round dense icon="blur_on" class="q-mr-sm" />

      <q-toolbar-title class="text-center">
        <div class="ghost-brand">
          <span class="ghost-text">Remove</span>
          <span class="bg-text">BG</span>
        </div>
      </q-toolbar-title>

      <q-btn flat round dense icon="info_outline" @click="showAbout = true" />
    </q-toolbar>
  </q-header>

  <q-page class="flex flex-center column q-pa-md">
    <q-card style="width: 100%; max-width: 500px">
      <q-card-section v-if="loading" class="q-pb-none">
        <q-linear-progress :value="progress" color="primary" stripe animated size="10px" />
        <div class="text-caption text-center q-mt-xs">
          {{ Math.round(progress * 100) }}% - Processing...
        </div>
      </q-card-section>

      <q-expansion-item
        icon="settings"
        label="Processing Settings"
        caption="Adjust quality and speed"
        header-class="text-primary"
      >
        <q-card-section class="q-gutter-sm">
          <div class="text-caption text-grey-7">
            Model Quality (Small is faster, Medium is better)
          </div>
          <q-btn-toggle
            v-model="config.model"
            spread
            no-caps
            toggle-color="primary"
            color="white"
            text-color="black"
            :options="[
              { label: 'Fast (Small)', value: 'small' },
              { label: 'High Quality', value: 'medium' },
            ]"
          />

          <q-select
            v-model="config.output.format"
            :options="['image/png', 'image/webp']"
            label="Output Format"
            outlined
            dense
            class="q-mt-sm"
          />

          <div class="q-mt-sm">
            <div class="text-caption text-grey-7">
              Compression Quality: {{ Math.round(config.output.quality * 100) }}%
            </div>
            <q-slider v-model="config.output.quality" :min="0.1" :max="1" :step="0.1" label />
          </div>
        </q-card-section>
      </q-expansion-item>

      <q-separator />

      <q-card-section>
        <q-file v-model="imageFile" label="Pick Image" outlined accept="image/*">
          <template v-slot:prepend>
            <q-icon name="image" />
          </template>
        </q-file>

        <q-btn
          label="Remove Background"
          color="primary"
          class="full-width q-mt-md"
          :loading="loading"
          :disable="!imageFile"
          @click="handleRemoveBackground"
        />
      </q-card-section>

      <q-separator v-if="resultUrl" />

      <q-card-section v-if="resultUrl" class="text-center">
        <div class="text-subtitle2 q-mb-sm">Result:</div>
        <div class="result-container q-pa-sm">
          <img :src="resultUrl" class="result-image" />
        </div>

        <div class="row q-gutter-sm justify-center q-mt-md">
          <q-btn icon="download" label="Download" color="secondary" @click="downloadImage" />
          <q-btn flat label="Clear" color="grey" @click="resultUrl = null" />
        </div>
      </q-card-section>
    </q-card>
  </q-page>

  <q-dialog v-model="showAbout">
    <q-card>
      <q-card-section class="row items-center q-pb-none">
        <div class="text-h6 text-primary">About GhostBG</div>
        <q-space />
        <q-btn icon="close" flat round dense v-close-popup />
      </q-card-section>

      <q-card-section>
        <p>
          <b>GhostBG</b> uses local Machine Learning (WASM) to remove backgrounds directly on your
          device.
        </p>
        <ul>
          <li>No images are uploaded to a server.</li>
          <li>100% Private & Secure.</li>
          <li>Works best on high-contrast photos.</li>
        </ul>
      </q-card-section>
    </q-card>
  </q-dialog>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useQuasar } from 'quasar'
import { removeBackground } from '@imgly/background-removal'

const $q = useQuasar()

// State
const imageFile = ref(null)
const resultUrl = ref(null)
const loading = ref(false)
const progress = ref(0)
const showAbout = ref(false)

// Settings
const config = reactive({
  model: 'medium',
  output: {
    format: 'image/png',
    quality: 0.8,
  },
})

const handleRemoveBackground = async () => {
  if (!imageFile.value) return

  loading.value = true
  progress.value = 0

  try {
    const blob = await removeBackground(imageFile.value, {
      model: config.model,
      output: {
        format: config.output.format,
        quality: config.output.quality,
      },
      onProgress: (fraction) => {
        progress.value = fraction
      },
    })

    if (resultUrl.value) URL.revokeObjectURL(resultUrl.value)
    resultUrl.value = URL.createObjectURL(blob)

    $q.notify({ type: 'positive', message: 'Success!', position: 'top' })
  } catch (error) {
    console.error('Error details:', error)
    $q.notify({
      type: 'negative',
      message: 'Processing failed. Try High Quality model.',
      position: 'top',
    })
  } finally {
    loading.value = false
  }
}

const downloadImage = () => {
  const link = document.createElement('a')
  link.href = resultUrl.value
  link.download = 'removed-bg.png'
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}
</script>

<style lang="scss" scoped>
.result-container {
  /* Checkerboard background for transparency visibility */
  background-image:
    linear-gradient(45deg, #eee 25%, transparent 25%),
    linear-gradient(-45deg, #eee 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, #eee 75%),
    linear-gradient(-45deg, transparent 75%, #eee 75%);
  background-size: 20px 20px;
  background-position:
    0 0,
    0 10px,
    10px -10px,
    -10px 0px;
  border: 1px solid #ddd;
  border-radius: 8px;
  overflow: hidden;
}

.result-image {
  max-width: 100%;
  max-height: 400px;
  display: block;
  margin: 0 auto;
}
.ghost-brand {
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Montserrat', sans-serif; // If you have it, otherwise standard
  font-weight: 800;
  letter-spacing: 2px;
  font-size: 1.4rem;
}

.ghost-text {
  color: white;
  position: relative;
  /* Adds a slight 'spectral' glow */
  text-shadow: 0 0 8px rgba(255, 255, 255, 0.4);
}

.bg-text {
  margin-left: 4px;
  /* The "Background" part is transparent with an outline */
  color: transparent;
  -webkit-text-stroke: 1.5px rgba(255, 255, 255, 0.8);
  font-style: italic;
  font-weight: 900;
}
</style>
