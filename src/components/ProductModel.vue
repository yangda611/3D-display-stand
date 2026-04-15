<template>
  <group>
    <TresMesh
      ref="productRef"
      :position="[0, 2.2, 0]"
      cast-shadow
      receive-shadow
    >
      <TresTorusKnotGeometry :args="[0.5, 0.15, 100, 32]" />
      <TresMeshStandardMaterial
        color="#ff4444"
        :metalness="0.8"
        :roughness="0.2"
      />
    </TresMesh>

    <TresMesh :position="[0, 2.2, 0]" cast-shadow>
      <TresTorusKnotGeometry :args="[0.55, 0.02, 100, 32]" />
      <TresMeshStandardMaterial
        color="#ffdd00"
        :metalness="1"
        :roughness="0.1"
      />
    </TresMesh>
  </group>
</template>

<script setup>
import { ref } from 'vue'

const productRef = ref(null)
</script>
