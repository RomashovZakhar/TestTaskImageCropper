<script setup lang="ts">
import { ref } from 'vue'

const imageSrc = ref<string>('')

function onFileChange(event: Event) {
  const file = (event.target as HTMLInputElement).files![0]
  if (!file) return
  imageSrc.value = URL.createObjectURL(file)
}

const container = ref<HTMLDivElement | null>(null)

const cropX = ref(0)
const cropY = ref(0)
const cropW = ref(0)
const cropH = ref(0)
const isSelecting = ref(false)

function getRelativeCoords(event: MouseEvent) {
  const rect = container.value!.getBoundingClientRect()
  const x = Math.max(0, Math.min(event.clientX - rect.left, rect.width))
  const y = Math.max(0, Math.min(event.clientY - rect.top, rect.height))
  return { x, y }
}

function onMouseDown(event: MouseEvent) {
  const { x, y } = getRelativeCoords(event)
  cropX.value = x
  cropY.value = y
  cropW.value = 0
  cropH.value = 0
  isSelecting.value = true
}

function onMouseMove(event: MouseEvent) {
  if (!isSelecting.value) return
  const { x, y } = getRelativeCoords(event)
  cropW.value = x - cropX.value
  cropH.value = y - cropY.value
}

async function onMouseUp() {
  isSelecting.value = false
}

const emit = defineEmits<{
  (
    e: 'crop',
    coords: {
      x: number
      y: number
      width: number
      height: number
    },
  ): void
}>()

const imageEl = ref<HTMLImageElement | null>(null)

function onSave() {
  if (!imageEl.value) return
  const rect = container.value!.getBoundingClientRect()
  const scaleX = imageEl.value.naturalWidth / rect.width
  const scaleY = imageEl.value.naturalHeight / rect.height

  emit('crop', {
    x: cropX.value * scaleX,
    y: cropY.value * scaleY,
    width: cropW.value * scaleX,
    height: cropH.value * scaleY,
  })
}
</script>

<template>
  <input type="file" accept="image/*" @change="onFileChange" />
  <div
    class="container-wrapper"
    @mousedown="onMouseDown"
    @mousemove="onMouseMove"
    @mouseup="onMouseUp"
  >
    <div class="container" ref="container">
      <div
        class="crop-selection"
        v-if="cropW > 0 && cropH > 0"
        :style="{
          left: `${cropX}px`,
          top: `${cropY}px`,
          width: `${cropW}px`,
          height: `${cropH}px`,
        }"
      />
      <img v-if="imageSrc" class="image" :src="imageSrc" alt="" ref="imageEl" />
    </div>
  </div>
  <button @click="onSave" :disabled="!cropH || !cropW">Сохранить</button>
</template>

<style scoped>
.container-wrapper {
  padding: 20px;
  border: 1px solid #ccc;
}

.container {
  position: relative;
  max-width: 800px;
  max-height: 600px;
}

.crop-selection {
  position: absolute;
  border: 2px solid red;
  background-color: rgba(255, 0, 0, 0.2);
  box-sizing: border-box;
}

.image {
  max-width: 100%;
  max-height: 100%;
  display: block;
  user-select: none;
}
</style>
