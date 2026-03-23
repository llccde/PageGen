<script setup>
import { provide, ref, onMounted } from 'vue';
import Manager from './components/Manager.vue';
import Conversion_page from './conversion_page.vue';

provide('isDebug', ref(true));
const render = ref(()=>{
  window?.renderUserView();
});

// 欢迎提示框的显示状态
const showWelcomeModal = ref(true);

// 关闭欢迎提示框
const closeWelcomeModal = () => {
  showWelcomeModal.value = false;
};

// 页面加载时显示欢迎提示框
onMounted(() => {
  // 确保每次页面加载时都显示欢迎提示框
  showWelcomeModal.value = true;
  
  // 添加一个延迟，使提示框在5秒后自动关闭
  setTimeout(() => {
    showWelcomeModal.value = false;
  }, 5000);
});
</script>

<template>
  <div class="h-screen w-screen overflow-hidden">
    <Manager class="h-full w-full"></Manager>
    <!-- <Conversion_page></Conversion_page> -->
    
    <!-- 欢迎提示框 -->
    <transition name="fade">
      <div v-if="showWelcomeModal" class="welcome-modal-overlay">
        <div class="welcome-modal">
          <div class="welcome-modal-content">
            <div class="welcome-icon">
              <svg class="w-12 h-12" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z"/>
              </svg>
            </div>
            <h2 class="welcome-title">欢迎来到智能家居助手</h2>
            <p class="welcome-text">让我们开始使用智能家居控制系统，轻松管理您的家居设备吧！</p>
            
            <!-- 功能亮点展示 -->
            <div class="feature-highlights">
              <div class="feature-item">
                <span class="feature-icon">💡</span>
                <span>灯光控制</span>
              </div>
              <div class="feature-item">
                <span class="feature-icon">❄️</span>
                <span>温度调节</span>
              </div>
              <div class="feature-item">
                <span class="feature-icon">🎮</span>
                <span>智能控制</span>
              </div>
            </div>
            
            <button @click="closeWelcomeModal" class="welcome-button">
              <span>开始使用</span>
              <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
              </svg>
            </button>
          </div>
          <button @click="closeWelcomeModal" class="welcome-close-button">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
          
          <!-- 装饰元素 -->
          <div class="decoration-circle circle-1"></div>
          <div class="decoration-circle circle-2"></div>
          <div class="decoration-circle circle-3"></div>
        </div>
      </div>
    </transition>
  </div>
</template>

<style>
/* 重置默认样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #app {
  height: 100vh;
  width: 100vw;
  margin: 0;
  padding: 0;
  overflow: hidden;
}

/* 欢迎提示框样式 */
.welcome-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(5px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.welcome-modal {
  position: relative;
  width: 90%;
  max-width: 500px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.95), rgba(240, 245, 255, 0.95));
  border-radius: 20px;
  padding: 40px 30px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15), 0 10px 30px rgba(31, 41, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  overflow: hidden;
  animation: modalAppear 0.5s ease-out;
}

.welcome-modal::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.1) 0%, transparent 70%);
  z-index: -1;
}

.welcome-modal-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  position: relative;
  z-index: 10;
}

.welcome-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #4f46e5, #3b82f6);
  color: white;
  border-radius: 20px;
  margin-bottom: 20px;
  box-shadow: 0 10px 20px rgba(59, 130, 246, 0.3);
  animation: pulse 2s infinite;
}

.welcome-title {
  font-size: 24px;
  font-weight: 700;
  color: #1e293b;
  margin-bottom: 15px;
  background: linear-gradient(to right, #4f46e5, #3b82f6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: fadeInUp 0.6s ease-out 0.2s both;
}

.welcome-text {
  font-size: 16px;
  color: #64748b;
  margin-bottom: 25px;
  line-height: 1.6;
  animation: fadeInUp 0.6s ease-out 0.4s both;
}

/* 功能亮点展示 */
.feature-highlights {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 30px;
  width: 100%;
  animation: fadeInUp 0.6s ease-out 0.6s both;
}

.feature-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.5);
  border-radius: 12px;
  width: 90px;
  transition: all 0.3s ease;
}

.feature-item:hover {
  transform: translateY(-5px);
  background: rgba(255, 255, 255, 0.8);
  box-shadow: 0 5px 15px rgba(59, 130, 246, 0.2);
}

.feature-icon {
  font-size: 24px;
  animation: bounce 2s infinite;
}

.welcome-button {
  background: linear-gradient(135deg, #4f46e5, #3b82f6);
  color: white;
  border: none;
  padding: 12px 28px;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(59, 130, 246, 0.3);
  display: flex;
  align-items: center;
  animation: fadeInUp 0.6s ease-out 0.8s both;
}

.welcome-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(59, 130, 246, 0.4);
}

.welcome-button:hover svg {
  transform: translateX(5px);
}

.welcome-button svg {
  transition: transform 0.3s ease;
}

.welcome-button:active {
  transform: translateY(0);
}

.welcome-close-button {
  position: absolute;
  top: 15px;
  right: 15px;
  background: rgba(255, 255, 255, 0.2);
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #64748b;
  cursor: pointer;
  transition: all 0.2s ease;
  z-index: 10;
}

.welcome-close-button:hover {
  background: rgba(255, 255, 255, 0.5);
  color: #1e293b;
  transform: rotate(90deg);
}

/* 装饰元素 */
.decoration-circle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.5;
  z-index: 1;
}

.circle-1 {
  width: 150px;
  height: 150px;
  background: linear-gradient(135deg, #4f46e5, transparent);
  top: -50px;
  right: -50px;
  animation: float 8s ease-in-out infinite;
}

.circle-2 {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #3b82f6, transparent);
  bottom: -30px;
  left: 30px;
  animation: float 6s ease-in-out infinite reverse;
}

.circle-3 {
  width: 70px;
  height: 70px;
  background: linear-gradient(135deg, #6366f1, transparent);
  top: 40px;
  left: -20px;
  animation: float 10s ease-in-out infinite 1s;
}

/* 淡入淡出动画 */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

@keyframes modalAppear {
  0% {
    opacity: 0;
    transform: scale(0.9);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(59, 130, 246, 0.4);
  }
  70% {
    box-shadow: 0 0 0 10px rgba(59, 130, 246, 0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(59, 130, 246, 0);
  }
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

@keyframes float {
  0% {
    transform: translate(0, 0) rotate(0deg);
  }
  50% {
    transform: translate(10px, 10px) rotate(5deg);
  }
  100% {
    transform: translate(0, 0) rotate(0deg);
  }
}

/* 添加闪烁效果 */
.welcome-icon {
  position: relative;
  overflow: hidden;
}

.welcome-icon::after {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(
    to right,
    rgba(255, 255, 255, 0) 0%,
    rgba(255, 255, 255, 0.3) 50%,
    rgba(255, 255, 255, 0) 100%
  );
  transform: rotate(45deg);
  animation: shine 3s infinite;
}

@keyframes shine {
  0% {
    left: -100%;
    top: -100%;
  }
  100% {
    left: 100%;
    top: 100%;
  }
}
</style>


