<script setup>
import Scene3D from './components/Scene3D.vue'
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <div class="logo">
        <span class="logo-icon">◇</span>
        <span class="logo-text">3D 产品展示台</span>
      </div>
    </header>
    
    <main class="main-content">
      <Scene3D />
    </main>
    
    <footer class="app-footer">
      <p>© 2024 3D Display Stand - Powered by TresJS & Vue 3</p>
    </footer>
  </div>
</template>

<style scoped>
.app-container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
}

.app-header {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 60px;
  display: flex;
  align-items: center;
  padding: 0 30px;
  background: linear-gradient(180deg, rgba(26, 26, 46, 0.95) 0%, rgba(26, 26, 46, 0) 100%);
  z-index: 20;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  font-size: 28px;
  color: #4fc3f7;
  text-shadow: 0 0 20px rgba(79, 195, 247, 0.5);
}

.logo-text {
  font-size: 20px;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: 1px;
}

.main-content {
  flex: 1;
  position: relative;
}

.app-footer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 40px;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(0deg, rgba(26, 26, 46, 0.9) 0%, rgba(26, 26, 46, 0) 100%);
  z-index: 20;
}

.app-footer p {
  color: rgba(255, 255, 255, 0.5);
  font-size: 12px;
  margin: 0;
}

@media (max-width: 768px) {
  .app-header {
    padding: 0 15px;
  }
  
  .logo-text {
    font-size: 16px;
  }
}
</style>
