<template>
  <div class="app-container">
    <header class="header">
      <h1>3D 产品展示台</h1>
      <p>拖拽旋转 · 滚轮缩放 · 右键平移</p>
    </header>
    <ProductScene />
    <InfoPanel />
  </div>
</template>

<script setup>
import ProductScene from './components/ProductScene.vue'
import InfoPanel from './components/InfoPanel.vue'
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100%;
  position: relative;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
}

.header {
  position: absolute;
  top: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
  text-align: center;
  color: white;
}

.header h1 {
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 5px;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}

.header p {
  font-size: 14px;
  opacity: 0.8;
  font-weight: 300;
}
</style>
