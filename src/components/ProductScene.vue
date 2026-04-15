<template>
  <TresCanvas
    class="scene-canvas"
    alpha
    clear-color="#1a1a2e"
    shadows
  >
    <TresPerspectiveCamera :position="[0, 5, 8]" :fov="50" make-default />
    
    <TresOrbitControls
      :enable-damping="true"
      :damping-factor="0.05"
      :min-distance="4"
      :max-distance="20"
      :target="[0, 1, 0]"
    />

    <ambient-light :intensity="0.6" />
    <directional-light
      :position="[5, 10, 5]"
      :intensity="1.5"
      cast-shadow
    />
    <directional-light
      :position="[-5, 5, -5]"
      :intensity="0.8"
      color="#b3d4ff"
    />

    <DisplayStand />
    <ProductModel />

    <TresGridHelper :args="[30, 30, 0x888888, 0x444444]" :position="[0, -0.01, 0]" />
  </TresCanvas>
</template>

<script setup>
import DisplayStand from './DisplayStand.vue'
import ProductModel from './ProductModel.vue'
</script>

<style scoped>
.scene-canvas {
  width: 100%;
  height: 100%;
}
</style>
