<script setup>
import { ref, onUnmounted } from 'vue'

// --- 狀態控制 ---
const showWarning = ref(false)
const showScratch = ref(false)
const isRevealed = ref(false)
const isScratching = ref(false)
const scratchCanvas = ref(null)

// --- 音效系統 ---
let alarmCtx = null
let alarmOsc = null
let alarmInterval = null

// 播放警報聲 (高低頻交替)
const startAlarm = () => {
  try {
    alarmCtx = new (window.AudioContext || window.webkitAudioContext)()
    alarmOsc = alarmCtx.createOscillator()
    alarmOsc.type = 'square' // 使用方波產生刺耳的警報感
    alarmOsc.connect(alarmCtx.destination)
    alarmOsc.start()
    
    let isHigh = true
    alarmInterval = setInterval(() => {
      if (alarmOsc) {
        alarmOsc.frequency.value = isHigh ? 800 : 400
      }
      isHigh = !isHigh
    }, 300)
  } catch (e) {
    console.error('警報音效錯誤', e)
  }
}

const stopAlarm = () => {
  if (alarmOsc) {
    alarmOsc.stop()
    alarmOsc.disconnect()
    alarmOsc = null
  }
  if (alarmCtx) {
    alarmCtx.close()
    alarmCtx = null
  }
  if (alarmInterval) {
    clearInterval(alarmInterval)
    alarmInterval = null
  }
}

// 播放長達 10 秒的恭喜音效 (輕快琶音循環)
const playCongratsSound = () => {
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)()
    const duration = 10 // 10秒鐘
    const notes = [523.25, 659.25, 783.99, 1046.50] // C5, E5, G5, C6
    
    // 連續排定 10 秒的音符 (每 0.2 秒一個音符，共 50 個)
    for(let i = 0; i < duration * 5; i++) {
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = 'sine'
      osc.frequency.value = notes[i % notes.length]
      
      osc.connect(gain)
      gain.connect(ctx.destination)
      
      const startTime = ctx.currentTime + (i * 0.2)
      gain.gain.setValueAtTime(0, startTime)
      gain.gain.linearRampToValueAtTime(0.3, startTime + 0.05)
      gain.gain.exponentialRampToValueAtTime(0.01, startTime + 0.2)
      
      osc.start(startTime)
      osc.stop(startTime + 0.2)
    }
  } catch (e) {
    console.error('恭喜音效錯誤', e)
  }
}

// --- 互動流程 ---

// 點擊了解更多 -> 觸發警報與碎裂
const triggerWarning = () => {
  showWarning.value = true
  startAlarm()
}

// 點擊 SURE -> 關閉警報，進入刮刮卡
const confirmSure = () => {
  stopAlarm()
  showWarning.value = false
  showScratch.value = true
  
  // 延遲等待 DOM 渲染 Canvas
  setTimeout(initScratchCard, 100)
}

// --- 刮刮卡邏輯 ---
const initScratchCard = () => {
  const canvas = scratchCanvas.value
  if (!canvas) return
  const ctx = canvas.getContext('2d', { willReadFrequently: true })
  
  // 填滿銀灰色塗層
  ctx.fillStyle = '#b0b0b0'
  ctx.fillRect(0, 0, canvas.width, canvas.height)
  
  // 加上提示文字
  ctx.font = 'bold 24px Arial'
  ctx.fillStyle = '#666'
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  ctx.fillText('刮開這裡', canvas.width / 2, canvas.height / 2)
}

const startScratch = (e) => {
  if (isRevealed.value) return
  isScratching.value = true
  scratch(e)
}

const stopScratch = () => {
  isScratching.value = false
}

const scratch = (e) => {
  if (!isScratching.value || isRevealed.value) return
  const canvas = scratchCanvas.value
  const ctx = canvas.getContext('2d', { willReadFrequently: true })
  const rect = canvas.getBoundingClientRect()
  
  // 支援滑鼠與觸控
  const clientX = e.touches ? e.touches[0].clientX : e.clientX
  const clientY = e.touches ? e.touches[0].clientY : e.clientY
  const x = clientX - rect.left
  const y = clientY - rect.top
  
  // 使用 destination-out 讓畫過的地方變透明
  ctx.globalCompositeOperation = 'destination-out'
  ctx.beginPath()
  ctx.arc(x, y, 25, 0, Math.PI * 2)
  ctx.fill()
  
  checkRevealed()
}

// 檢查是否刮除足夠面積
let checkTimer = null
const checkRevealed = () => {
  if (checkTimer) return
  checkTimer = setTimeout(() => {
    const canvas = scratchCanvas.value
    if(!canvas) return
    const ctx = canvas.getContext('2d', { willReadFrequently: true })
    const data = ctx.getImageData(0, 0, canvas.width, canvas.height).data
    let transparent = 0
    
    // 每 4 個值為一個像素 (R, G, B, A)，只檢查 Alpha 值
    for (let i = 3; i < data.length; i += 4) {
      if (data[i] === 0) transparent++
    }
    
    // 如果刮除了 40% 以上，就自動全開並播放音效
    if (transparent / (data.length / 4) > 0.4) {
      isRevealed.value = true
      ctx.clearRect(0, 0, canvas.width, canvas.height)
      playCongratsSound()
    }
    checkTimer = null
  }, 150) // 節流檢查頻率，提升效能
}

const closeAll = () => {
  showScratch.value = false
  isRevealed.value = false
}

onUnmounted(() => {
  stopAlarm()
})
</script>

<template>
  <div class="card profile-card">
    <div class="info-section">
      <h2>👨‍🏫 老師資訊</h2>
      <div class="info-box">
        <p><strong>姓名：</strong> 林右輪</p>
        <p><strong>科系：</strong> 教育科技系</p>
        <p><strong>自我介紹：</strong></p>
        <p class="intro-text">我是大二轉學生林右輪 希望這堂課老師不會當我 謝謝大家</p>
      </div>
      <button class="danger-btn" @click="triggerWarning">了解更多</button>
    </div>

    <!-- 1. 警告與崩塌碎裂覆蓋層 -->
    <Teleport defer to="body">
      <div v-if="showWarning" class="warning-overlay">
        <!-- 模擬碎裂掉落的玻璃碎片 -->
        <div class="shards-container">
          <div v-for="i in 30" :key="i" class="shard" :style="{
            left: Math.random() * 100 + '%',
            animationDelay: Math.random() * 2 + 's',
            animationDuration: 1 + Math.random() * 2 + 's'
          }"></div>
        </div>
        
        <div class="warning-content">
          <h1 class="glitch-text">⚠️ SYSTEM COLLAPSE ⚠️<br>你確定？</h1>
          <button class="sure-btn" @click="confirmSure">SURE</button>
        </div>
      </div>
    </Teleport>

    <!-- 2. 刮刮卡彈窗 -->
    <Teleport defer to="body">
      <div v-if="showScratch" class="scratch-overlay">
        <div class="scratch-modal">
          <h3 v-if="!isRevealed">請刮開神秘卡片...</h3>
          <h3 v-else class="congrats-text">🎉 恭喜發現野生老鼠！ 🎉</h3>
          
          <div class="scratch-container">
            <!-- 底層老鼠圖案 -->
            <div class="rat-bg">🐁</div>
            <!-- 表層刮刮卡 -->
            <canvas 
              v-show="!isRevealed"
              ref="scratchCanvas" 
              width="300" 
              height="300"
              @mousedown="startScratch"
              @mousemove="scratch"
              @mouseup="stopScratch"
              @mouseleave="stopScratch"
              @touchstart.prevent="startScratch"
              @touchmove.prevent="scratch"
              @touchend="stopScratch"
            ></canvas>
          </div>
          
          <button v-if="isRevealed" class="close-btn" @click="closeAll">返回</button>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
.card {
  background-color: #fffaf0; 
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}

.profile-card {
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}

.info-box {
  background: #fdfbf7;
  border: 2px solid #ebdabe;
  border-radius: 12px;
  padding: 20px;
  margin: 20px 0;
  text-align: left;
  color: #5a4b41;
  font-size: 1.1rem;
  line-height: 1.8;
}

.intro-text {
  background-color: #fffaf0;
  padding: 15px;
  border-radius: 8px;
  color: #8c7b70;
  font-style: italic;
}

.danger-btn {
  background-color: #e57373;
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1.1rem;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s, background-color 0.2s;
}

.danger-btn:hover {
  background-color: #d32f2f;
  transform: scale(1.05);
}

/* --- 全域特效：移至無作用域以支援 Teleport --- */
</style>

<style>
/* 警告覆蓋層與碎裂動畫 */
.warning-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background-color: rgba(255, 0, 0, 0.7);
  animation: flash-bg 0.4s infinite alternate, intense-shake 0.1s infinite;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

@keyframes flash-bg {
  0% { background-color: rgba(200, 0, 0, 0.5); backdrop-filter: blur(2px) invert(0); }
  100% { background-color: rgba(255, 0, 0, 0.9); backdrop-filter: blur(10px) invert(1); }
}

@keyframes intense-shake {
  0% { transform: translate(10px, 10px) rotate(0deg); }
  25% { transform: translate(-10px, 5px) rotate(-2deg); }
  50% { transform: translate(5px, -10px) rotate(2deg); }
  75% { transform: translate(-15px, -5px) rotate(-1deg); }
  100% { transform: translate(10px, 10px) rotate(1deg); }
}

.shards-container {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

/* 模擬玻璃碎片 */
.shard {
  position: absolute;
  top: -150px;
  width: 0;
  height: 0;
  border-left: 40px solid transparent;
  border-right: 40px solid transparent;
  border-bottom: 100px solid rgba(255, 255, 255, 0.4);
  animation: fall-shard linear infinite;
}

@keyframes fall-shard {
  to { transform: translateY(120vh) rotate(720deg); }
}

.warning-content {
  position: relative;
  z-index: 10;
  text-align: center;
  background: rgba(0, 0, 0, 0.8);
  padding: 50px;
  border-radius: 20px;
  border: 5px solid red;
}

.glitch-text {
  font-size: 4rem;
  color: white;
  text-shadow: 2px 2px 0px red, -2px -2px 0px blue;
  margin-bottom: 40px;
  animation: text-glitch 0.2s infinite;
}

@keyframes text-glitch {
  0% { transform: skewX(10deg); }
  100% { transform: skewX(-10deg); }
}

.sure-btn {
  font-size: 3rem;
  font-weight: 900;
  color: red;
  background: black;
  border: 5px solid red;
  padding: 20px 60px;
  cursor: pointer;
  transition: all 0.1s;
}

.sure-btn:hover {
  background: red;
  color: white;
  transform: scale(1.1);
}

/* 刮刮卡彈窗 */
.scratch-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background-color: rgba(0, 0, 0, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
}

.scratch-modal {
  background: #fffaf0;
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 20px 50px rgba(0,0,0,0.5);
}

.scratch-modal h3 {
  color: #5a4b41;
  margin-top: 0;
  margin-bottom: 20px;
  font-size: 1.5rem;
}

.congrats-text {
  color: #d97757 !important;
  animation: bounce 0.5s infinite alternate;
}

@keyframes bounce {
  to { transform: translateY(-10px); }
}

.scratch-container {
  position: relative;
  width: 300px;
  height: 300px;
  margin: 0 auto;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: inset 0 5px 15px rgba(0,0,0,0.1);
  border: 4px solid #ebdabe;
}

.rat-bg {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 8rem;
  background-color: #fdfbf7;
}

.scratch-container canvas {
  position: absolute;
  inset: 0;
  cursor: crosshair;
  touch-action: none;
}

.close-btn {
  margin-top: 30px;
  background-color: #c4a993;
  color: white;
  border: none;
  padding: 10px 30px;
  font-size: 1.2rem;
  border-radius: 8px;
  cursor: pointer;
}
</style>