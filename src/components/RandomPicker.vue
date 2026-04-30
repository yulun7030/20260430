<script setup>
import { ref, onMounted, nextTick } from 'vue'

// 狀態變數
const zodiacs = [
  { name: '1', icon: '🐁' }, { name: '2', icon: '🐂' }, { name: '3', icon: '🐅' }, 
  { name: '4', icon: '🐇' }, { name: '5', icon: '🐉' }, { name: '6', icon: '🐍' }, 
  { name: '7', icon: '🐎' }, { name: '8', icon: '🐏' }, { name: '9', icon: '🐒' }, 
  { name: '10', icon: '🐓' }, { name: '11', icon: '🐕' }, { name: '12', icon: '🐖' }
]
const pool = ref([...zodiacs]) // 實際要點名的池子
const results = ref([]) // 抽中結果
const isDrawing = ref(false)
const winnerAnimal = ref(null) // 抽中的動物

// DOM 元素相關
const animalRefs = ref([])
const handStyle = ref({ opacity: 0 })
const highlightedIndex = ref(null)

let rollCallInterval = null
let audioCtx = null // 建立共用 AudioContext，避免短時間大量播放導致資源耗盡
let hideHandTimeout = null // 記錄隱藏手指的計時器

// 特效狀態
const showConfetti = ref(false)
const confettiPieces = ref([])
let confettiTimer = null

const getAudioCtx = () => {
  if (!audioCtx) {
    const AudioContext = window.AudioContext || window.webkitAudioContext
    if (AudioContext) audioCtx = new AudioContext()
  }
  return audioCtx
}

// 載入/更新名單
const loadList = () => {
  pool.value = [...zodiacs]
  results.value = []
  winnerAnimal.value = null
  highlightedIndex.value = null
}

// 初始化載入
onMounted(() => {
  loadList()
})

// 動物專屬合成音效
const playAnimalSound = (animalIcon) => {
  try {
    const ctx = getAudioCtx()
    if (!ctx) return
    const playOscillator = (type, startFreq, endFreq, startTime, duration, maxVolume = 0.5) => {
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = type
      osc.frequency.setValueAtTime(startFreq, ctx.currentTime + startTime)
      if (endFreq) {
        osc.frequency.exponentialRampToValueAtTime(endFreq, ctx.currentTime + startTime + duration)
      }
      gain.gain.setValueAtTime(0, ctx.currentTime + startTime)
      gain.gain.linearRampToValueAtTime(maxVolume, ctx.currentTime + startTime + duration * 0.2)
      gain.gain.linearRampToValueAtTime(0, ctx.currentTime + startTime + duration)

      osc.connect(gain)
      gain.connect(ctx.destination)
      osc.start(ctx.currentTime + startTime)
      osc.stop(ctx.currentTime + startTime + duration)
    }

    const sounds = {
      '🐁': () => playOscillator('square', 1200, 1500, 0, 0.1, 0.2),
      '🐂': () => playOscillator('triangle', 120, 90, 0, 1.2, 0.5),
      '🐅': () => playOscillator('sawtooth', 200, 100, 0, 0.8, 0.4),
      '🐇': () => playOscillator('sine', 800, 1200, 0, 0.15, 0.3),
      '🐉': () => playOscillator('sawtooth', 100, 50, 0, 1.5, 0.6),
      '🐍': () => playOscillator('sine', 2000, 1500, 0, 0.7, 0.2), // Hissing sound
      '🐎': () => playOscillator('sawtooth', 400, 800, 0, 0.6, 0.5),
      '🐏': () => playOscillator('square', 300, 250, 0, 0.4, 0.4),
      '🐒': () => playOscillator('square', 900, 1100, 0, 0.1, 0.3),
      '🐓': () => playOscillator('square', 600, 500, 0, 0.1, 0.2),
      '🐕': () => playOscillator('sawtooth', 400, 300, 0, 0.2, 0.4),
      '🐖': () => playOscillator('sawtooth', 150, 80, 0, 0.2, 0.4),
    }
    if (sounds[animalIcon]) {
      sounds[animalIcon]() // 修復語法錯誤，正確執行音效函式
    }
  } catch (error) { console.error('音效播放失敗', error) }
}

// 點名時的短促「滴答」聲
const playTickSound = () => {
  try {
    const ctx = getAudioCtx()
    if (!ctx) return
    const osc = ctx.createOscillator()
    const gain = ctx.createGain()
    
    osc.type = 'sine'
    osc.frequency.setValueAtTime(600, ctx.currentTime)
    osc.frequency.exponentialRampToValueAtTime(100, ctx.currentTime + 0.05)
    
    gain.gain.setValueAtTime(0, ctx.currentTime)
    gain.gain.linearRampToValueAtTime(0.1, ctx.currentTime + 0.01)
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.05)
    
    osc.connect(gain)
    gain.connect(ctx.destination)
    osc.start(ctx.currentTime)
    osc.stop(ctx.currentTime + 0.05)
  } catch (error) { console.error('播放滴答聲失敗', error) }
}

// 產生隨機彩帶資料
const generateConfetti = () => {
  const colors = ['#f4b860', '#d97757', '#a8d5e2', '#f9a8d4', '#bef264', '#ffcf54']
  return Array.from({ length: 80 }).map(() => ({ // 增加彩帶數量
    left: Math.random() * 100 + '%',
    animationDuration: (Math.random() * 2 + 3) + 's', // 掉落時間 3~5 秒
    animationDelay: Math.random() * 0.5 + 's',
    backgroundColor: colors[Math.floor(Math.random() * colors.length)]
  }))
}

// 開始點點名
const startRollCall = async () => {
  if (pool.value.length === 0) {
    alert('所有動物都點過名囉！')
    return
  }
  if (isDrawing.value) return
  
  isDrawing.value = true
  winnerAnimal.value = null
  highlightedIndex.value = null

  // 如果上一次的「隱藏手指」計時器還在跑，就先清除它，避免干擾這次的點名
  if (hideHandTimeout) {
    clearTimeout(hideHandTimeout)
    hideHandTimeout = null
  }
  // 清除上一次的彩帶計時器
  if (confettiTimer) clearTimeout(confettiTimer)
  showConfetti.value = false

  await nextTick() // 等待 DOM 更新

  const duration = 3000 // 點名持續時間
  const interval = 150  // 手指移動速度

  handStyle.value.opacity = 1

  rollCallInterval = setInterval(() => {
    const randomPoolIndex = Math.floor(Math.random() * pool.value.length)
    const animalName = pool.value[randomPoolIndex].name
    const originalIndex = zodiacs.findIndex(z => z.name === animalName)
    
    highlightedIndex.value = originalIndex
    
    const targetEl = animalRefs.value[originalIndex]
    if (targetEl) {
      handStyle.value.left = `${targetEl.offsetLeft + targetEl.offsetWidth / 2 - 15}px`
      handStyle.value.top = `${targetEl.offsetTop - 40}px`
    }
    
    playTickSound() // 播放輪轉時的滴答聲
  }, interval)

  setTimeout(() => {
    clearInterval(rollCallInterval)

    const finalPoolIndex = Math.floor(Math.random() * pool.value.length)
    const winner = pool.value[finalPoolIndex]
    const finalOriginalIndex = zodiacs.findIndex(z => z.name === winner.name)

    highlightedIndex.value = finalOriginalIndex
    winnerAnimal.value = winner

    // 將老師的手精準移動到最終抽中的動物身上
    const targetEl = animalRefs.value[finalOriginalIndex]
    if (targetEl) {
      handStyle.value.left = `${targetEl.offsetLeft + targetEl.offsetWidth / 2 - 15}px`
      handStyle.value.top = `${targetEl.offsetTop - 40}px`
    }
    
    results.value.unshift(winner.name)
    pool.value.splice(finalPoolIndex, 1) // 從池中移除

    playAnimalSound(winner.icon)

    // 觸發彩帶特效
    confettiPieces.value = generateConfetti()
    showConfetti.value = true
    confettiTimer = setTimeout(() => {
      showConfetti.value = false
    }, 4000) // 彩帶持續 4 秒
    
    isDrawing.value = false
    
    // 隱藏手指
    hideHandTimeout = setTimeout(() => {
      handStyle.value.opacity = 0
      highlightedIndex.value = null
    }, 2000)

  }, duration)
}
</script>

<template>
  <div class="card">
    <h2>🐾 動物點點名</h2>

    <!-- 彩帶特效容器 -->
    <div v-if="showConfetti" class="confetti-container">
      <div 
        v-for="(piece, index) in confettiPieces" 
        :key="index"
        class="confetti-piece"
        :style="{
          left: piece.left,
          backgroundColor: piece.backgroundColor,
          animationDuration: piece.animationDuration,
          animationDelay: piece.animationDelay
        }"
      ></div>
    </div>
    
    <div class="picker-container">
      <div class="draw-area">
        <div class="animal-grid-container">
          <div 
            v-for="(animal, index) in zodiacs" 
            :key="animal.name"
            :ref="el => { if (el) animalRefs[index] = el }"
            class="animal-item"
            :class="{ 
              'winner': winnerAnimal && winnerAnimal.name === animal.name,
              'highlight': highlightedIndex === index
            }"
          >
            <div class="animal-icon">{{ animal.icon }}</div>
            <div class="animal-name">{{ animal.name }}</div>
          </div>
          <!-- 老師的手 -->
          <div class="pointing-hand" :style="handStyle">👆</div>
        </div>

        <button @click="startRollCall" :disabled="isDrawing" class="btn primary-btn">
          {{ isDrawing ? '點名中...' : '開始點點名' }}
        </button>

        <!-- 結果列表 -->
        <div class="results" v-if="results.length > 0">
          <p class="section-title">🏆 點名紀錄</p>
          <ul class="result-list">
            <li v-for="(name, index) in results" :key="index">{{ name }}</li>
          </ul>
        </div>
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
  position: relative; /* 為了讓彩帶定位 */
  overflow: hidden; /* 確保彩帶不會飄出框外 */
}

.picker-container {
  justify-content: center;
  margin-top: 20px;
}

.section-title {
  font-weight: bold;
  color: #5a4b41;
  margin-bottom: 10px;
}

.draw-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.animal-grid-container {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  background-color: #fdfbf7;
  padding: 20px;
  border-radius: 20px;
  border: 2px dashed #ebdabe;
  position: relative;
  width: 100%;
  max-width: 600px;
}

.animal-item {
  background-color: #fff;
  border-radius: 15px;
  padding: 15px 10px;
  text-align: center;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.animal-icon {
  font-size: 2.5rem;
  transition: transform 0.3s ease;
}

.animal-name {
  font-weight: bold;
  color: #8c7b70;
  margin-top: 5px;
}

.animal-item.highlight {
  background-color: #fef3c7;
  transform: scale(1.05);
}

.animal-item.winner {
  background-color: #ebdabe;
  color: white;
  transform: scale(1.1);
  animation: winner-jump 0.5s ease-in-out;
}

.animal-item.winner .animal-icon {
  transform: scale(1.5);
}

.animal-item.winner .animal-name {
  color: white;
}

@keyframes winner-jump {
  0% { transform: scale(1.1) translateY(0); }
  50% { transform: scale(1.2) translateY(-20px); }
  100% { transform: scale(1.1) translateY(0); }
}

.pointing-hand {
  position: absolute;
  font-size: 2.5rem;
  transition: all 0.15s ease-out;
  pointer-events: none;
  opacity: 0;
  filter: drop-shadow(2px 2px 3px rgba(0,0,0,0.3));
}

.primary-btn {
  background-color: #c4a993;
  color: white;
  font-size: 1.2rem;
  padding: 12px 40px;
}

.primary-btn:hover:not(:disabled) {
  background-color: #b0957f;
}

.results {
  width: 100%;
  max-width: 600px;
  background-color: #fdfbf7;
  padding: 15px;
  border-radius: 8px;
  border: 1px dashed #ebdabe;
}

.result-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.result-list li {
  background-color: #fff;
  padding: 6px 12px;
  border-radius: 15px;
  font-size: 0.9rem;
  color: gray;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  background-color: #e5e5e5;
  color: #5a4b41;
  transition: background-color 0.2s;
}

.btn:hover:not(:disabled) {
  background-color: #d4d4d4;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.confetti-container {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 10;
}

.confetti-piece {
  position: absolute;
  width: 10px;
  height: 20px;
  top: -20px;
  border-radius: 2px;
  animation-name: fall;
  animation-timing-function: linear;
}

@keyframes fall {
  0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
  100% { transform: translateY(120vh) rotate(720deg); opacity: 0; }
}

</style>