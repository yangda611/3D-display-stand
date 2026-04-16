<script setup>
import { ref, onMounted } from 'vue'
import { TresCanvas } from '@tresjs/core'
import { OrbitControls, ContactShadows } from '@tresjs/cientos'
import ProductDisplay from './ProductDisplay.vue'
import InfoPanel from './InfoPanel.vue'

const isReady = ref(false)

onMounted(() => {
  setTimeout(() => {
    isReady.value = true
  }, 100)
})

const handleProductClick = (productInfo) => {
  console.log('Product clicked:', productInfo)
}
</script>

<template>
  <div class="scene-container">
    <TresCanvas
      clear-color="#1a1a2e"
      shadows
      :alpha="true"
      :antialias="true"
      :power-preference="'high-performance'"
    >
      <TresPerspectiveCamera
        :position="[4, 3, 4]"
        :look-at="[0, -0.3, 0]"
        :fov="45"
        :near="0.1"
        :far="1000"
      />
      
      <OrbitControls
        :enable-damping="true"
        :damping-factor="0.05"
        :min-distance="3"
        :max-distance="15"
        :max-polar-angle="Math.PI / 2 - 0.1"
        :enable-pan="true"
        :auto-rotate="false"
        :auto-rotate-speed="0.5"
      />

      <TresAmbientLight :intensity="0.4" color="#ffffff" />
      
      <TresDirectionalLight
        :position="[5, 10, 5]"
        :intensity="1.5"
        color="#ffffff"
        :cast-shadow="true"
        :shadow-mapSize-width="2048"
        :shadow-mapSize-height="2048"
        :shadow-camera-far="50"
        :shadow-camera-left="-10"
        :shadow-camera-right="10"
        :shadow-camera-top="10"
        :shadow-camera-bottom="-10"
      />
      
      <TresDirectionalLight
        :position="[-5, 5, -5]"
        :intensity="0.8"
        color="#4fc3f7"
      />
      
      <TresPointLight
        :position="[0, 3, 0]"
        :intensity="0.5"
        color="#ff9800"
        :distance="10"
      />

      <ProductDisplay @pedestal-click="handleProductClick" />

      <ContactShadows
        :position="[0, -0.9, 0]"
        :opacity="0.6"
        :blur="2"
        :scale="10"
        :far="5"
      />
    </TresCanvas>

    <InfoPanel />
    
    <div class="loading-overlay" v-if="!isReady">
      <div class="loading-spinner"></div>
      <p>加载中...</p>
    </div>
  </div>
</template>

<style scoped>
.scene-container {
  width: 100%;
  height: 100%;
  position: relative;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: rgba(26, 26, 46, 0.9);
  z-index: 100;
  color: #fff;
}

.loading-spinner {
  width: 50px;
  height: 50px;
  border: 3px solid rgba(255, 255, 255, 0.3);
  border-top-color: #4fc3f7;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 16px;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
