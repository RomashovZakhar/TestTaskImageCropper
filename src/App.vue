<script setup lang="ts">
import { ref } from 'vue'
import ImageCropper from '@/components/ImageCropper.vue'

const currentCoords = ref<null | Record<string, number>>(null)

function handleCrop(coords: { x: number; y: number; width: number; height: number }) {
  currentCoords.value = coords
  console.log(coords)
}

</script>

<template>
  <ImageCropper @crop="handleCrop" />
  <pre>
    {{ currentCoords }}
  </pre>
</template>

<style scoped></style>
