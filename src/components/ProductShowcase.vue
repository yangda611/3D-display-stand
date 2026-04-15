<template>
  <div class="showcase-container">
    <!-- 3D 画布 -->
    <TresCanvas
      v-bind="canvasConfig"
      class="canvas-container"
      clear-color="#1a1a2e"
    >
        
        <!-- 透视相机 -->
        <TresPerspectiveCamera
          :position="[5, 3, 5]"
          :fov="45"
          :near="0.1"
          :far="1000"
          :look-at="[0, 0, 0]"
        />
        
        <!-- 轨道控制器 - 支持旋转、缩放、平移 -->
        <OrbitControls
          ref="orbitControlsRef"
          :enable-damping="true"
          :damping-factor="0.05"
          :enable-zoom="true"
          :enable-rotate="true"
          :enable-pan="true"
          :min-distance="2"
          :max-distance="20"
          :max-polar-angle="Math.PI / 2 - 0.1"
          :auto-rotate="autoRotate"
          :auto-rotate-speed="2"
        />
        
        <!-- 环境光 - 基础照明 -->
        <TresAmbientLight :intensity="0.4" color="#ffffff" />
        
        <!-- 主光源 - 模拟太阳光 -->
        <TresDirectionalLight
          :position="[5, 10, 7]"
          :intensity="1.2"
          color="#ffffff"
          cast-shadow
        />
        
        <!-- 补光 - 增加立体感 -->
        <TresPointLight
          :position="[-5, 5, -5]"
          :intensity="0.6"
          color="#4a90d9"
        />
        
        <!-- 轮廓光 - 突出边缘 -->
        <TresSpotLight
          :position="[0, 8, 0]"
          :target-position="[0, 0, 0]"
          :intensity="0.8"
          color="#ffffff"
          :angle="Math.PI / 6"
          :penumbra="0.3"
        />
        
        <!-- 展示台底座 - 下层大圆柱 -->
        <TresMesh :position="[0, -0.8, 0]" receive-shadow>
          <TresCylinderGeometry :args="[2.5, 2.8, 0.6, 64]" />
          <TresMeshStandardMaterial
            color="#1a1a2e"
            :roughness="0.2"
            :metalness="0.8"
          />
        </TresMesh>

        <!-- 展示台底座 - 中层圆柱 -->
        <TresMesh :position="[0, -0.3, 0]" receive-shadow>
          <TresCylinderGeometry :args="[2.2, 2.5, 0.4, 64]" />
          <TresMeshStandardMaterial
            color="#2a2a4a"
            :roughness="0.3"
            :metalness="0.7"
          />
        </TresMesh>

        <!-- 展示台底座 - 上层平台 -->
        <TresMesh :position="[0, 0.1, 0]" receive-shadow>
          <TresCylinderGeometry :args="[2, 2.2, 0.4, 64]" />
          <TresMeshStandardMaterial
            color="#3a3a5a"
            :roughness="0.25"
            :metalness="0.75"
          />
        </TresMesh>

        <!-- LED 发光环 - 内环 -->
        <TresMesh :position="[0, 0.32, 0]" rotation-x="Math.PI / 2">
          <TresRingGeometry :args="[1.8, 2, 64]" />
          <TresMeshBasicMaterial :color="modelColor" />
        </TresMesh>

        <!-- LED 发光环 - 外环 -->
        <TresMesh :position="[0, 0.32, 0]" rotation-x="Math.PI / 2">
          <TresRingGeometry :args="[2.1, 2.3, 64]" />
          <TresMeshBasicMaterial color="#4a90d9" />
        </TresMesh>

        <!-- 展示支柱 - 左前 -->
        <TresMesh :position="[1.5, 1.5, 1.5]" cast-shadow>
          <TresCylinderGeometry :args="[0.08, 0.08, 3, 16]" />
          <TresMeshStandardMaterial
            color="#silver"
            :roughness="0.1"
            :metalness="0.9"
          />
        </TresMesh>

        <!-- 展示支柱 - 右前 -->
        <TresMesh :position="[-1.5, 1.5, 1.5]" cast-shadow>
          <TresCylinderGeometry :args="[0.08, 0.08, 3, 16]" />
          <TresMeshStandardMaterial
            color="#silver"
            :roughness="0.1"
            :metalness="0.9"
          />
        </TresMesh>

        <!-- 展示支柱 - 左后 -->
        <TresMesh :position="[1.5, 1.5, -1.5]" cast-shadow>
          <TresCylinderGeometry :args="[0.08, 0.08, 3, 16]" />
          <TresMeshStandardMaterial
            color="#silver"
            :roughness="0.1"
            :metalness="0.9"
          />
        </TresMesh>

        <!-- 展示支柱 - 右后 -->
        <TresMesh :position="[-1.5, 1.5, -1.5]" cast-shadow>
          <TresCylinderGeometry :args="[0.08, 0.08, 3, 16]" />
          <TresMeshStandardMaterial
            color="#silver"
            :roughness="0.1"
            :metalness="0.9"
          />
        </TresMesh>

        <!-- 顶部连接环 -->
        <TresMesh :position="[0, 3.1, 0]" cast-shadow>
          <TresTorusGeometry :args="[2.2, 0.1, 16, 64]" />
          <TresMeshStandardMaterial
            color="#4a90d9"
            :roughness="0.2"
            :metalness="0.8"
          />
        </TresMesh>

        <!-- 顶部射灯 - 左前 -->
        <TresMesh :position="[1.2, 2.8, 1.2]" cast-shadow>
          <TresConeGeometry :args="[0.2, 0.4, 16]" />
          <TresMeshStandardMaterial
            color="#333"
            :roughness="0.4"
            :metalness="0.6"
          />
        </TresMesh>

        <!-- 顶部射灯 - 右前 -->
        <TresMesh :position="[-1.2, 2.8, 1.2]" cast-shadow>
          <TresConeGeometry :args="[0.2, 0.4, 16]" />
          <TresMeshStandardMaterial
            color="#333"
            :roughness="0.4"
            :metalness="0.6"
          />
        </TresMesh>

        <!-- 顶部射灯 - 左后 -->
        <TresMesh :position="[1.2, 2.8, -1.2]" cast-shadow>
          <TresConeGeometry :args="[0.2, 0.4, 16]" />
          <TresMeshStandardMaterial
            color="#333"
            :roughness="0.4"
            :metalness="0.6"
          />
        </TresMesh>

        <!-- 顶部射灯 - 右后 -->
        <TresMesh :position="[-1.2, 2.8, -1.2]" cast-shadow>
          <TresConeGeometry :args="[0.2, 0.4, 16]" />
          <TresMeshStandardMaterial
            color="#333"
            :roughness="0.4"
            :metalness="0.6"
          />
        </TresMesh>

        <!-- 示例展示品 - 可点击变色 -->
        <TresMesh
          :position="[0, 1.2, 0]"
          cast-shadow
          receive-shadow
          @click="onModelClick"
          @pointer-enter="onPointerEnter"
          @pointer-leave="onPointerLeave"
        >
          <TresIcosahedronGeometry :args="[0.8, 0]" />
          <TresMeshStandardMaterial
            :color="modelColor"
            :roughness="0.2"
            :metalness="0.6"
            :emissive="emissiveColor"
            :emissive-intensity="0.1"
          />
        </TresMesh>
        
    </TresCanvas>
    
    <!-- 信息面板 -->
    <div class="info-panel">
      <h2 class="product-title">3D 产品展示台</h2>
      <p class="product-subtitle">Interactive Display Stand</p>
      
      <div class="specs-grid">
        <div class="spec-item">
          <span class="spec-label">展示区域</span>
          <span class="spec-value">直径 400mm</span>
        </div>
        <div class="spec-item">
          <span class="spec-label">承重能力</span>
          <span class="spec-value">最大 10kg</span>
        </div>
        <div class="spec-item">
          <span class="spec-label">底座材质</span>
          <span class="spec-value">金属合金</span>
        </div>
        <div class="spec-item">
          <span class="spec-label">灯光系统</span>
          <span class="spec-value">LED 环绕</span>
        </div>
      </div>
      
      <div class="features-list">
        <h3>展示功能</h3>
        <ul>
          <li>360° 全方位展示</li>
          <li>多角度自由查看</li>
          <li>缩放细节观察</li>
          <li>交互式体验</li>
        </ul>
      </div>
      
      <div class="interaction-hints">
        <div class="hint">
          <span class="hint-icon">🖱️</span>
          <span>拖拽旋转</span>
        </div>
        <div class="hint">
          <span class="hint-icon">🔍</span>
          <span>滚轮缩放</span>
        </div>
        <div class="hint">
          <span class="hint-icon">✋</span>
          <span>右键平移</span>
        </div>
      </div>
    </div>
    
    <!-- 控制按钮 -->
    <div class="control-buttons">
      <button 
        class="control-btn"
        :class="{ active: autoRotate }"
        @click="toggleAutoRotate"
      >
        {{ autoRotate ? '⏸️ 暂停' : '▶️ 自动旋转' }}
      </button>
      <button class="control-btn" @click="resetView">
        🔄 重置视角
      </button>
      <button class="control-btn" @click="changeColor">
        🎨 切换颜色
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { TresCanvas } from '@tresjs/core'
import { OrbitControls } from '@tresjs/cientos'

// Canvas 配置
const canvasConfig = {
  shadows: true,
  antialias: true,
  alpha: false,
  windowSize: true,
}

// 响应式状态
const autoRotate = ref(false)
const modelColorIndex = ref(0)
const isHovered = ref(false)

// 颜色配置
const colors = [
  '#9b59b6', // 紫色
  '#e74c3c', // 红色
  '#3498db', // 蓝色
  '#2ecc71', // 绿色
  '#f39c12', // 橙色
  '#1abc9c', // 青色
]

// 计算属性
const modelColor = computed(() => colors[modelColorIndex.value])
const emissiveColor = computed(() => isHovered.value ? modelColor.value : '#000000')

// 方法
const toggleAutoRotate = () => {
  autoRotate.value = !autoRotate.value
}

const resetView = () => {
  // 重置视角的逻辑可以通过 ref 访问 orbit controls
  window.location.reload()
}

const changeColor = () => {
  modelColorIndex.value = (modelColorIndex.value + 1) % colors.length
}

const onModelClick = () => {
  changeColor()
}

const onPointerEnter = () => {
  isHovered.value = true
}

const onPointerLeave = () => {
  isHovered.value = false
}
</script>

<style scoped>
.showcase-container {
  width: 100%;
  height: 100vh;
  position: relative;
  display: flex;
}

.canvas-container {
  flex: 1;
  height: 100%;
}

/* 信息面板样式 */
.info-panel {
  position: absolute;
  right: 30px;
  top: 50%;
  transform: translateY(-50%);
  width: 320px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(20px);
  border-radius: 20px;
  padding: 30px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.3);
}

.product-title {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 8px;
  background: linear-gradient(135deg, #fff 0%, #a8d8ff 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.product-subtitle {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 24px;
  letter-spacing: 1px;
}

.specs-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 24px;
}

.spec-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.spec-label {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.5);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.spec-value {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.9);
  font-weight: 500;
}

.features-list {
  margin-bottom: 24px;
}

.features-list h3 {
  font-size: 14px;
  margin-bottom: 12px;
  color: rgba(255, 255, 255, 0.8);
}

.features-list ul {
  list-style: none;
}

.features-list li {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.7);
  padding: 6px 0;
  padding-left: 20px;
  position: relative;
}

.features-list li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: #4a90d9;
  font-weight: bold;
}

.interaction-hints {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.hint {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.5);
}

.hint-icon {
  font-size: 14px;
}

/* 控制按钮样式 */
.control-buttons {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 12px;
}

.control-btn {
  padding: 12px 24px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 30px;
  color: white;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.control-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.control-btn.active {
  background: rgba(74, 144, 217, 0.4);
  border-color: #4a90d9;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .info-panel {
    right: 15px;
    width: 280px;
    padding: 20px;
  }
  
  .control-buttons {
    flex-wrap: wrap;
    justify-content: center;
    bottom: 15px;
  }
  
  .control-btn {
    padding: 10px 18px;
    font-size: 12px;
  }
}
</style>
