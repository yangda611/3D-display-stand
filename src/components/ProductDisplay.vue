<script setup>
import { ref, shallowRef, onMounted, onUnmounted } from 'vue'

const emit = defineEmits(['pedestalClick'])

const pedestalRef = shallowRef(null)
const isHovered = ref(false)

const currentPedestal = ref({
  name: '3D 产品展示台',
  description: '高端产品展示平台，支持360度旋转展示，适用于珠宝、手表、电子产品等多种商品展示',
  price: '¥1,999',
  features: ['360度自动旋转', 'LED氛围灯光', '金属质感底座', '可调节高度']
})

const handlePointerEnter = () => {
  isHovered.value = true
  document.body.style.cursor = 'pointer'
}

const handlePointerLeave = () => {
  isHovered.value = false
  document.body.style.cursor = 'default'
}

const handleClick = () => {
  emit('pedestalClick', currentPedestal.value)
}

const baseMaterial = {
  color: '#1a1a2e',
  metalness: 0.9,
  roughness: 0.1,
}

const topMaterial = {
  color: '#2a2a4a',
  metalness: 0.8,
  roughness: 0.2,
}

const glowMaterial = {
  color: '#4fc3f7',
  emissive: '#4fc3f7',
  emissiveIntensity: 0.8,
  metalness: 0.5,
  roughness: 0.3,
}

const ringMaterial = {
  color: '#ff9800',
  emissive: '#ff9800',
  emissiveIntensity: 0.5,
  metalness: 0.9,
  roughness: 0.1,
}
</script>

<template>
  <TresGroup
    ref="pedestalRef"
    @pointer-enter="handlePointerEnter"
    @pointer-leave="handlePointerLeave"
    @click="handleClick"
  >
    <TresMesh :position="[0, -0.8, 0]" receive-shadow>
      <TresCylinderGeometry :args="[2, 2.2, 0.2, 64]" />
      <TresMeshStandardMaterial v-bind="baseMaterial" />
    </TresMesh>

    <TresMesh :position="[0, -0.6, 0]">
      <TresCylinderGeometry :args="[0.3, 0.4, 0.4, 32]" />
      <TresMeshStandardMaterial v-bind="topMaterial" />
    </TresMesh>

    <TresMesh :position="[0, -0.35, 0]">
      <TresCylinderGeometry :args="[1.5, 1.5, 0.1, 64]" />
      <TresMeshStandardMaterial v-bind="topMaterial" />
    </TresMesh>

    <TresMesh :position="[0, -0.29, 0]" :rotation="[-Math.PI / 2, 0, 0]">
      <TresCircleGeometry :args="[1.4, 64]" />
      <TresMeshStandardMaterial 
        color="#0a0a1a"
        :metalness="0.9"
        :roughness="0.1"
      />
    </TresMesh>

    <TresMesh :position="[0, -0.28, 0]" :rotation="[-Math.PI / 2, 0, 0]">
      <TresRingGeometry :args="[1.35, 1.45, 64]" />
      <TresMeshStandardMaterial v-bind="glowMaterial" />
    </TresMesh>

    <TresMesh :position="[0, -0.25, 0]">
      <TresTorusGeometry :args="[1.6, 0.03, 16, 100]" />
      <TresMeshStandardMaterial v-bind="ringMaterial" />
    </TresMesh>

    <TresGroup>
      <TresMesh
        v-for="i in 12"
        :key="i"
        :position="[
          Math.cos((i - 1) * (Math.PI * 2 / 12)) * 1.8,
          -0.25,
          Math.sin((i - 1) * (Math.PI * 2 / 12)) * 1.8
        ]"
      >
        <TresSphereGeometry :args="[0.06, 16, 16]" />
        <TresMeshStandardMaterial v-bind="glowMaterial" />
      </TresMesh>
    </TresGroup>

    <TresPointLight
      :position="[0, 0.5, 0]"
      :intensity="isHovered ? 2 : 1"
      color="#4fc3f7"
      :distance="5"
    />

    <TresSpotLight
      :position="[0, 3, 0]"
      :intensity="isHovered ? 3 : 1.5"
      color="#ffffff"
      :angle="Math.PI / 6"
      :penumbra="0.5"
      :cast-shadow="true"
    />
  </TresGroup>
</template>

<style scoped>
</style>
