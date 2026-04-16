<script setup>
import { ref, computed } from 'vue'

const isExpanded = ref(true)
const currentProduct = ref({
  name: '3D 产品展示台',
  description: '高端产品展示平台，支持360度旋转展示，适用于珠宝、手表、电子产品等多种商品展示场景',
  price: '¥1,999',
  features: ['360度自动旋转', 'LED氛围灯光', '金属质感底座', '可调节高度'],
  specs: {
    '底座直径': '40 cm',
    '高度范围': '10-15 cm',
    '材质': '铝合金+亚克力',
    '承重': '5 kg'
  }
})

const togglePanel = () => {
  isExpanded.value = !isExpanded.value
}

const formattedPrice = computed(() => currentProduct.value.price)
</script>

<template>
  <div class="info-panel" :class="{ collapsed: !isExpanded }">
    <div class="panel-header" @click="togglePanel">
      <h3>产品信息</h3>
      <span class="toggle-icon">{{ isExpanded ? '▼' : '▶' }}</span>
    </div>
    
    <div class="panel-content" v-show="isExpanded">
      <div class="product-name">
        <h2>{{ currentProduct.name }}</h2>
        <span class="price">{{ formattedPrice }}</span>
      </div>
      
      <p class="description">{{ currentProduct.description }}</p>
      
      <div class="features">
        <h4>核心特性</h4>
        <ul>
          <li v-for="(feature, index) in currentProduct.features" :key="index">
            <span class="feature-icon">✓</span>
            {{ feature }}
          </li>
        </ul>
      </div>
      
      <div class="specs">
        <h4>规格参数</h4>
        <div class="spec-item" v-for="(value, key) in currentProduct.specs" :key="key">
          <span class="spec-label">{{ key }}</span>
          <span class="spec-value">{{ value }}</span>
        </div>
      </div>

      <div class="controls-hint">
        <h4>操作提示</h4>
        <div class="hint-item">
          <span class="hint-icon">🖱️</span>
          <span>左键拖拽旋转视角</span>
        </div>
        <div class="hint-item">
          <span class="hint-icon">🔍</span>
          <span>滚轮缩放视图</span>
        </div>
        <div class="hint-item">
          <span class="hint-icon">✋</span>
          <span>右键拖拽平移</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.info-panel {
  position: absolute;
  top: 80px;
  right: 20px;
  width: 320px;
  max-height: calc(100vh - 140px);
  overflow-y: auto;
  background: rgba(26, 26, 46, 0.95);
  border-radius: 16px;
  border: 1px solid rgba(79, 195, 247, 0.3);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  transition: all 0.3s ease;
  z-index: 10;
}

.info-panel.collapsed {
  width: 200px;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  background: linear-gradient(135deg, rgba(79, 195, 247, 0.2), rgba(255, 152, 0, 0.1));
  cursor: pointer;
  user-select: none;
}

.panel-header h3 {
  margin: 0;
  color: #4fc3f7;
  font-size: 16px;
  font-weight: 600;
}

.toggle-icon {
  color: #4fc3f7;
  font-size: 12px;
  transition: transform 0.3s ease;
}

.panel-content {
  padding: 20px;
}

.product-name {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.product-name h2 {
  margin: 0;
  color: #ffffff;
  font-size: 20px;
  font-weight: 700;
}

.price {
  color: #ff9800;
  font-size: 18px;
  font-weight: 600;
}

.description {
  color: rgba(255, 255, 255, 0.7);
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 20px;
}

.features, .specs, .controls-hint {
  margin-bottom: 20px;
}

.features h4, .specs h4, .controls-hint h4 {
  color: #4fc3f7;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid rgba(79, 195, 247, 0.2);
}

.features ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.features li {
  display: flex;
  align-items: center;
  color: rgba(255, 255, 255, 0.85);
  font-size: 13px;
  padding: 6px 0;
}

.feature-icon {
  color: #4fc3f7;
  margin-right: 10px;
  font-size: 12px;
}

.spec-item {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.spec-label {
  color: rgba(255, 255, 255, 0.6);
  font-size: 13px;
}

.spec-value {
  color: #ffffff;
  font-size: 13px;
  font-weight: 500;
}

.hint-item {
  display: flex;
  align-items: center;
  padding: 6px 0;
  color: rgba(255, 255, 255, 0.7);
  font-size: 12px;
}

.hint-icon {
  margin-right: 10px;
  font-size: 14px;
}

@media (max-width: 768px) {
  .info-panel {
    width: calc(100% - 40px);
    right: 20px;
    left: 20px;
    top: auto;
    bottom: 20px;
    max-height: 40vh;
    overflow-y: auto;
  }
}
</style>
