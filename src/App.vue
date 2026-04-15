<template>
  <div class="app-container">
    <!-- 顶部导航 -->
    <header class="app-header">
      <div class="logo">
        <span class="logo-icon">🎨</span>
        <span class="logo-text">3D Showcase</span>
      </div>
      <nav class="nav-links">
        <a href="#" class="nav-link active">产品展示</a>
      </nav>
    </header>
    
    <!-- 主内容区 -->
    <main class="main-content">
      <ProductShowcase />
    </main>
    
    <!-- 底部信息 -->
    <footer class="app-footer">
      <p>© 2024 3D Product Showcase. Built with Vue 3 + TresJS</p>
    </footer>
  </div>
</template>

<script setup>
import ProductShowcase from './components/ProductShowcase.vue'
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  position: relative;
}

/* 顶部导航 */
.app-header {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.4), transparent);
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  font-size: 28px;
}

.logo-text {
  font-size: 20px;
  font-weight: 700;
  background: linear-gradient(135deg, #fff 0%, #4a90d9 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.nav-links {
  display: flex;
  gap: 30px;
}

.nav-link {
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  transition: color 0.3s ease;
  position: relative;
}

.nav-link:hover,
.nav-link.active {
  color: #fff;
}

.nav-link.active::after {
  content: '';
  position: absolute;
  bottom: -6px;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #4a90d9, transparent);
}

/* 主内容区 */
.main-content {
  flex: 1;
  position: relative;
}

/* 底部信息 */
.app-footer {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 100;
  text-align: center;
  padding: 15px;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.4), transparent);
}

.app-footer p {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.4);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .app-header {
    padding: 15px 20px;
  }
  
  .logo-text {
    font-size: 16px;
  }
  
  .nav-links {
    gap: 15px;
  }
  
  .nav-link {
    font-size: 12px;
  }
}
</style>
