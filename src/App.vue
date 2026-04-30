<script setup>
import { shallowRef, ref, onMounted, onUnmounted } from 'vue'
import Home from './components/Home.vue'
import RandomPicker from './components/RandomPicker.vue'
import Scoreboard from './components/Scoreboard.vue'
import Timer from './components/Timer.vue'
import Quiz from './components/Quiz.vue'
import DrawingBoard from './components/DrawingBoard.vue'
import TeacherInfo from './components/TeacherInfo.vue'

// 定義側邊欄的選單項目與對應組件
const menuItems = [
  { name: '首頁', icon: '🏡', component: Home },
  { name: '抽籤機', icon: '🎲', component: RandomPicker },
  { name: '記分板', icon: '🏆', component: Scoreboard },
  { name: '計時器', icon: '⏱️', component: Timer },
  { name: '測驗系統', icon: '📝', component: Quiz },
  { name: '無限畫板', icon: '🎨', component: DrawingBoard },
  { name: '老師資訊', icon: '👨‍🏫', component: TeacherInfo },
  { name: '筆記', icon: '📓', url: 'https://hackmd.io/@BJu6D6a-REWa8z5WaS5b0g/S1Jvj-ZC-l' }
]

// 當前選中的組件，預設為首頁
const currentView = shallowRef(menuItems[0])

// 處理選單點擊邏輯
const handleMenuClick = (item) => {
  if (item.url) {
    window.open(item.url, '_blank') // 如果是外部連結，開新分頁
  } else {
    currentView.value = item // 內部組件，切換畫面
  }
}

// --- 滑鼠風吹互動特效 ---
const windX = ref(0)
const windY = ref(0)

const leaves = ref([])
const leafTypes = ['🍂', '🍁', '🍃']

const generateLeaves = () => {
  // 增加葉子數量到 25 片，營造小雨的感覺
  for (let i = 0; i < 25; i++) {
    leaves.value.push({
      id: i,
      type: leafTypes[Math.floor(Math.random() * leafTypes.length)],
      style: {
        left: `${Math.random() * 110 - 5}%`, // 讓葉子能從畫面外飄進來
        // 每個葉子都有隨機的持續時間與延遲
        animation: `fall-spin ${8 + Math.random() * 12}s linear infinite ${Math.random() * 15}s`,
        fontSize: `${1 + Math.random() * 1}rem`
      },
      windMultiplier: 2 + Math.random() * 3 // 風吹效果的強度
    })
  }
}

const handleMouseMove = (e) => {
  // 計算滑鼠與畫面的中心距離，並反向移動以產生「被風吹開」的排斥感
  windX.value = (window.innerWidth / 2 - e.clientX) / 15
  windY.value = (window.innerHeight / 2 - e.clientY) / 15
}

onMounted(() => {
  window.addEventListener('mousemove', handleMouseMove)
  generateLeaves()
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleMouseMove)
})
</script>

<template>
  <div class="app-container">
    <!-- 裝飾小物件：雲朵 -->
    <div class="deco-wrapper" :style="{ transform: `translate(${windX * 0.5}px, ${windY * 0.5}px)` }">
      <div class="floating-deco deco-cloud1">☁️</div>
    </div>
    <div class="deco-wrapper" :style="{ transform: `translate(${windX * 1}px, ${windY * 1}px)` }">
      <div class="floating-deco deco-cloud2">☁️</div>
    </div>
    <!-- 裝飾小物件：葉子雨 -->
    <div v-for="leaf in leaves" :key="leaf.id" class="deco-wrapper" :style="{ transform: `translate(${windX * leaf.windMultiplier}px, ${windY * leaf.windMultiplier}px)` }">
      <div class="floating-deco" :style="leaf.style">{{ leaf.type }}</div>
    </div>

    <!-- 左邊側邊欄 -->
    <aside class="sidebar">
      <h2 class="logo-title">課堂小工具</h2>
      <nav class="menu">
        <div 
          v-for="(item, index) in menuItems" 
          :key="index"
          class="menu-item"
          :class="{ active: currentView.name === item.name && !item.url }"
          @click="handleMenuClick(item)"
        >
          <span class="menu-icon">{{ item.icon }}</span>
          <span class="menu-text">{{ item.name }}</span>
        </div>
      </nav>
    </aside>

    <!-- 右邊主要內容區 -->
    <main class="main-content">
      <!-- 使用 KeepAlive 讓切換畫面時不會遺失當前狀態(例如計時或分數) -->
      <KeepAlive>
        <component :is="currentView.component" />
      </KeepAlive>
    </main>
  </div>
</template>

<style scoped>
/* 延續你的韓系奶油風設計 */
.app-container {
  display: flex;
  min-height: 100vh;
  background-color: #fdfbf7;
  /* 升級版：逼真的亞麻帆布 / 天然草蓆編織紋理 */
  background-image: 
    repeating-linear-gradient(0deg, rgba(140, 123, 112, 0.05) 0px, rgba(140, 123, 112, 0.05) 1px, transparent 1px, transparent 5px),
    repeating-linear-gradient(90deg, rgba(140, 123, 112, 0.05) 0px, rgba(140, 123, 112, 0.05) 1px, transparent 1px, transparent 5px),
    repeating-linear-gradient(45deg, rgba(140, 123, 112, 0.025) 0px, rgba(140, 123, 112, 0.025) 1px, transparent 1px, transparent 7px),
    repeating-linear-gradient(-45deg, rgba(140, 123, 112, 0.025) 0px, rgba(140, 123, 112, 0.025) 1px, transparent 1px, transparent 7px);
  position: relative;
  overflow: hidden;
}

/* 風吹互動容器 */
.deco-wrapper {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  transition: transform 0.3s ease-out; /* 讓跟隨滑鼠的移動更平滑 */
}

/* 浮動小物件動畫 */
.floating-deco {
  position: absolute;
  pointer-events: none;
  opacity: 0.6;
}
.deco-cloud1 { top: 12%; left: 25%; font-size: 4rem; animation: float-h 20s ease-in-out infinite alternate; }
.deco-cloud2 { top: 65%; right: 4%; font-size: 6rem; opacity: 0.3; animation: float-h 25s ease-in-out infinite alternate-reverse; }

@keyframes float-h {
  0% { transform: translate(0, 0); }
  100% { transform: translate(60px, -20px); }
}
@keyframes fall-spin {
  0% { transform: translateY(-10vh) translateX(0) rotate(0deg); opacity: 0; }
  10% { opacity: 0.8; }
  90% { opacity: 0.8; }
  100% { transform: translateY(110vh) translateX(50px) rotate(720deg); opacity: 0; }
}

.sidebar {
  width: 220px;
  background-color: #fffcf5;
  padding: 40px 20px;
  /* 將導覽列邊界改為波浪曲線/不規則有機形狀 */
  border-radius: 0 60px 20px 80px / 0 30px 80px 20px;
  box-shadow: 5px 0 20px rgba(140, 123, 112, 0.08);
  z-index: 10;
  border-right: 3px solid rgba(244, 184, 96, 0.2);
}

.logo-title {
  color: #5a4b41;
  margin-bottom: 30px;
  text-align: center;
}

.menu {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 15px 20px;
  /* 雲朵般的不規則按鈕 */
  border-radius: 40% 60% 70% 30% / 40% 50% 60% 50%;
  cursor: pointer;
  color: #8c7b70;
  font-weight: bold;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.menu-icon {
  font-size: 1.3rem;
}

.menu-item:hover {
  background-color: #f5f0fa; /* 薰衣草紫的極淡底色 */
  color: #7e57c2; /* 薰衣-草深紫 */
  transform: translateX(8px) scale(1.02);
  border-radius: 60% 40% 30% 70% / 50% 60% 40% 50%;
}

.menu-item.active {
  background-color: #f4b860; /* 強調色：向日葵黃 */
  color: #fff;
  box-shadow: 0 6px 15px rgba(244, 184, 96, 0.35);
  border-radius: 50% 50% 40% 60% / 60% 40% 50% 50%;
}

.main-content {
  flex: 1;
  padding: 40px;
  overflow-y: auto;
  z-index: 1;
  position: relative;
}
</style>