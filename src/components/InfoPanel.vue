<template>
  <div class="info-panel">
    <div class="panel-header">
      <h2>产品信息</h2>
      <div class="status-badge">
        <span class="status-dot"></span>
        实时渲染
      </div>
    </div>

    <div class="product-info">
      <h3>高级几何展示模型</h3>
      <p class="product-desc">
        基于 Three.js 和 TresJS 构建的高性能 3D 产品展示解决方案
      </p>
    </div>

    <div class="specs-list">
      <div class="spec-item">
        <span class="spec-label">渲染引擎</span>
        <span class="spec-value">Three.js + WebGL</span>
      </div>
      <div class="spec-item">
        <span class="spec-label">框架</span>
        <span class="spec-value">Vue 3 + TresJS</span>
      </div>
      <div class="spec-item">
        <span class="spec-label">材质类型</span>
        <span class="spec-value">PBR 物理渲染</span>
      </div>
      <div class="spec-item">
        <span class="spec-label">光照系统</span>
        <span class="spec-value">5 光源混合</span>
      </div>
      <div class="spec-item">
        <span class="spec-label">抗锯齿</span>
        <span class="spec-value">MSAA + FXAA</span>
      </div>
    </div>

    <div class="controls-hint">
      <h4>操作指南</h4>
      <ul>
        <li><span class="key">左键拖拽</span> 旋转视角</li>
        <li><span class="key">滚轮</span> 缩放镜头</li>
        <li><span class="key">右键拖拽</span> 平移视角</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.info-panel {
  position: absolute;
  top: 100px;
  right: 20px;
  width: 280px;
  background: rgba(26, 26, 46, 0.9);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  padding: 20px;
  color: white;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.panel-header h2 {
  font-size: 18px;
  font-weight: 600;
}

.status-badge {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  padding: 4px 10px;
  background: rgba(72, 187, 120, 0.2);
  border-radius: 20px;
  color: #48bb78;
}

.status-dot {
  width: 6px;
  height: 6px;
  background: #48bb78;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.product-info h3 {
  font-size: 16px;
  margin-bottom: 8px;
  color: #0099ff;
}

.product-desc {
  font-size: 13px;
  line-height: 1.5;
  opacity: 0.8;
  margin-bottom: 20px;
}

.specs-list {
  margin-bottom: 20px;
}

.spec-item {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  font-size: 13px;
}

.spec-label {
  opacity: 0.7;
}

.spec-value {
  font-weight: 500;
  color: #ffd700;
}

.controls-hint h4 {
  font-size: 14px;
  margin-bottom: 12px;
  color: #0099ff;
}

.controls-hint ul {
  list-style: none;
}

.controls-hint li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 0;
  font-size: 13px;
  opacity: 0.9;
}

.key {
  padding: 3px 8px;
  background: rgba(0, 153, 255, 0.2);
  border-radius: 4px;
  color: #0099ff;
  font-size: 11px;
  font-weight: 500;
  min-width: 70px;
  text-align: center;
}
</style>
