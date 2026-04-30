<script setup>
import { ref, computed, onUnmounted } from 'vue'

const timeInSeconds = ref(0) // 當前剩餘秒數
const initialTime = ref(0) // 紀錄初始設定的時間 (用於重設)
const isRunning = ref(false) // 判斷是否正在倒數中
const isFinished = ref(false) // 判斷是否時間到
let timerInterval = null

// New states for chickens and sun vibration
const showFinalChickens = ref(false)
const chickens = ref([])

// 將秒數轉換為 mm:ss 格式
const formattedTime = computed(() => {
  const m = Math.floor(timeInSeconds.value / 60).toString().padStart(2, '0')
  const s = (timeInSeconds.value % 60).toString().padStart(2, '0')
  return `${m}:${s}`
})

// 計算倒數進度 (0 到 1)
const progress = computed(() => {
  if (initialTime.value === 0) return 0
  return 1 - (timeInSeconds.value / initialTime.value)
})

// 生成最後 10 秒的雞群
const generateFinalChickens = () => {
  chickens.value = []
  for (let i = 0; i < 10; i++) {
    chickens.value.push({
      id: i,
      type: '🐔', // 統一是同一種雞
      targetLeft: 10 + Math.random() * 80, // % 隨機停留在畫面上
      targetTop: 55 + Math.random() * 25, // % 聚集在靠近草地
      animationDelay: Math.random() * 0.5, // 秒
      franticSpeed: 0.1 + Math.random() * 0.1, // 秒 (慌亂跳動的速度)
      size: 1.5 + Math.random() * 1 // rem
    })
  }
}

// 設定預設時間
const setPreset = (mins) => {
  pause()
  isFinished.value = false
  timeInSeconds.value = mins * 60
  initialTime.value = mins * 60
  showFinalChickens.value = false
  chickens.value = []
}

// 播放一群雞慌亂的「咯咯」聲
const playCluckSound = () => {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext
    if (!AudioContext) return
    const ctx = new AudioContext()

    const cluck = (time) => {
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = 'square' // 方波模擬稍微沙啞的羽毛與喉音
      osc.frequency.setValueAtTime(400, ctx.currentTime + time)
      osc.frequency.exponentialRampToValueAtTime(100, ctx.currentTime + time + 0.05)
      
      gain.gain.setValueAtTime(0, ctx.currentTime + time)
      gain.gain.linearRampToValueAtTime(0.08, ctx.currentTime + time + 0.01)
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + time + 0.05)
      
      osc.connect(gain)
      gain.connect(ctx.destination)
      osc.start(ctx.currentTime + time)
      osc.stop(ctx.currentTime + time + 0.05)
    }

    // 在 2 秒內隨機發出 30 個咯咯聲，製造群體慌亂感
    for(let i = 0; i < 30; i++) {
      cluck(Math.random() * 2)
    }
  } catch (error) { console.error('播放音效失敗:', error) }
}

// 開始倒數
const start = () => {
  if (timeInSeconds.value <= 0 || isRunning.value) return
  
  isRunning.value = true
  isFinished.value = false
  
  // 如果一開始就 <= 10 秒，馬上出現雞群
  if (timeInSeconds.value <= 10) {
    showFinalChickens.value = true
    if (chickens.value.length === 0) {
      generateFinalChickens()
      playCluckSound()
    }
  }
  
  timerInterval = setInterval(() => {
    if (timeInSeconds.value > 0) {
      timeInSeconds.value--
      if (timeInSeconds.value === 10) {
        showFinalChickens.value = true
        generateFinalChickens()
        playCluckSound()
      }
      if (timeInSeconds.value === 0) {
        timeUp()
      }
    }
  }, 1000)
}

// 暫停
const pause = () => {
  isRunning.value = false
  if (timerInterval) clearInterval(timerInterval)
}

// 重設
const reset = () => {
  pause()
  timeInSeconds.value = initialTime.value
  isFinished.value = false
  showFinalChickens.value = false
  chickens.value = []
}

// 時間到
const timeUp = () => {
  pause()
  isFinished.value = true
  playCrowSound() // 改為雞叫聲
}

// 播放雞啼聲提示
const playCrowSound = () => {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext
    if (!AudioContext) return
    const ctx = new AudioContext()

    const playCrow = (startTime) => {
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = 'sawtooth' // 鋸齒波模擬雞鳴
      osc.frequency.setValueAtTime(600, ctx.currentTime + startTime)
      osc.frequency.exponentialRampToValueAtTime(300, ctx.currentTime + startTime + 0.3)
      
      gain.gain.setValueAtTime(0, ctx.currentTime + startTime)
      gain.gain.linearRampToValueAtTime(0.6, ctx.currentTime + startTime + 0.05)
      gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + startTime + 0.4)
      
      osc.connect(gain)
      gain.connect(ctx.destination)
      osc.start(ctx.currentTime + startTime)
      osc.stop(ctx.currentTime + startTime + 0.4)
    }

    playCrow(0)
    playCrow(0.6)
    playCrow(1.2)
  } catch (error) {
    console.error('播放音效失敗:', error)
  }
}

// 元件銷毀前清除計時器，防止內存洩漏
onUnmounted(() => {
  pause()
})
</script>

<template>
  <div class="card">
    <h2>⏱️ 計時器</h2>
    
    <div class="timer-container">
      <!-- 預設時間按鈕 -->
      <div class="presets">
        <button class="btn preset-btn" @click="setPreset(0.5)">30 秒</button>
        <button class="btn preset-btn" @click="setPreset(3)">3 分鐘</button>
        <button class="btn preset-btn" @click="setPreset(5)">5 分鐘</button>
        <button class="btn preset-btn" @click="setPreset(10)">10 分鐘</button>
      </div>

      <!-- 倒數顯示區 (日落天空) -->
      <div class="sky-window" :class="{ 'sunset-bg': isFinished }">
        <!-- 包裝層負責往下落，避免和震動動畫打架 -->
        <div class="sun-wrapper" :style="{ transform: `translateY(${progress * 220}px)` }">
          <div class="sun" :class="{ 'vibrate': timeInSeconds <= 10 && timeInSeconds > 0 && isRunning }">
            <div class="display-time">{{ formattedTime }}</div>
          </div>
        </div>
        <!-- 底部草地/地平線 -->
        <div class="ground"></div>
      </div>

        <!-- 跑進來的雞群 -->
        <div v-if="showFinalChickens" class="chicken-layer">
          <div 
            v-for="chicken in chickens" 
            :key="chicken.id" 
            class="chicken-item"
            :style="{ 
              left: `${chicken.targetLeft}%`,
              top: `${chicken.targetTop}%`,
              fontSize: `${chicken.size}rem`,
              animation: `chicken-run-in 0.4s ease-out backwards ${chicken.animationDelay}s, chicken-frantic ${chicken.franticSpeed}s ease-in-out infinite alternate ${chicken.animationDelay + 0.4}s`
            }"
          >
            {{ chicken.type }}
          </div>
        </div>
      <!-- 控制按鈕 -->
      <div class="controls">
        <button class="btn primary-btn" v-if="!isRunning" @click="start" :disabled="timeInSeconds <= 0">開始</button>
        <button class="btn pause-btn" v-else @click="pause">暫停</button>
        <button class="btn reset-btn" @click="reset" :disabled="initialTime === 0">重設</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background-color: #fffaf0; 
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}

.timer-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px;
  margin-top: 20px;
}

.presets {
  display: flex;
  gap: 15px;
}

/* 日落天空景觀 */
.sky-window {
  position: relative;
  width: 100%;
  max-width: 450px;
  height: 320px;
  background: linear-gradient(180deg, #a8d5e2 0%, #e0f6ff 100%); /* 白天的藍天 */
  border-radius: 20% 20% 5% 5%; /* 圓潤的天空穹頂 */
  overflow: hidden;
  transition: background 0.5s ease;
  box-shadow: inset 0 5px 15px rgba(0,0,0,0.05), 0 10px 25px rgba(140, 123, 112, 0.1);
}

/* 時間到時的奶油粉色晚霞 */
.sky-window.sunset-bg {
  background: linear-gradient(180deg, #ff9a9e 0%, #fecfef 100%);
}

.sun-wrapper {
  position: absolute;
  top: 30px;
  left: 50%;
  margin-left: -80px;
  width: 160px;
  height: 160px;
  transition: transform 1s linear; /* 平滑落下 */
  z-index: 1;
}

.sun {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  /* 太陽的發光漸層 */
  background: radial-gradient(circle, #fffde4 10%, #ffd54f 60%, #ff8f00 100%);
  box-shadow: 0 0 40px rgba(255, 179, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
}

/* 太陽震動動畫 */
.sun.vibrate {
  animation: sun-vibrate 0.1s infinite alternate;
}

@keyframes sun-vibrate {
  0% { transform: translateX(-4px) translateY(2px); }
  100% { transform: translateX(4px) translateY(-2px); }
}

.display-time {
  font-size: 3.5rem;
  font-weight: 900;
  color: #c44d00;
  text-shadow: 2px 2px 0px rgba(255,255,255,0.4);
  font-variant-numeric: tabular-nums;
}

.ground {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 40px;
  background: #81c784; /* 底部草地擋住落下的太陽 */
  z-index: 2;
}

/* 雞群動畫 */
.chicken-layer {
  position: absolute;
  inset: 0;
  z-index: 3; /* 確保在太陽和地面之上 */
  pointer-events: none;
}

.chicken-item {
  position: absolute;
  filter: drop-shadow(0 2px 2px rgba(0,0,0,0.3));
}

@keyframes chicken-run-in {
  0% { transform: translateX(400px) translateY(-20px) rotate(20deg); opacity: 0; }
  100% { transform: translateX(0) translateY(0) rotate(0); opacity: 1; }
}

@keyframes chicken-frantic {
  0% { transform: translateY(0) rotate(-15deg); }
  100% { transform: translateY(-15px) rotate(15deg); }
}

.controls {
  display: flex;
  gap: 15px;
}

.btn {
  padding: 12px 30px;
  border: none;
  /* 沿用前面設計的不規則雲朵按鈕 */
  border-radius: 40% 60% 70% 30% / 40% 50% 60% 50%;
  cursor: pointer;
  font-weight: bold;
  font-size: 1.1rem;
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.btn:hover:not(:disabled) {
  transform: translateY(-3px) scale(1.05);
}

.btn:active {
  transform: scale(0.95);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.preset-btn {
  background: linear-gradient(135deg, #fdf5e6, #f8f0fc);
  color: #7e57c2;
  color: #8c7b70;
}

.preset-btn:hover {
  background: #f5f0fa;
  color: #7e57c2;
  box-shadow: 0 4px 12px rgba(179, 157, 219, 0.3);
}

.primary-btn { background-color: #c4a993; color: white; }
.primary-btn:hover:not(:disabled) { background-color: #b0957f; }

.pause-btn { background-color: #d97757; color: white; }
.pause-btn:hover { background-color: #c2674a; }

.reset-btn { background-color: #e5e5e5; color: #5a4b41; }
.reset-btn:hover:not(:disabled) { background-color: #d4d4d4; }
</style>