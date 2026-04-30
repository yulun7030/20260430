<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// --- 農場狀態管理 ---

// 工具列定義
const tools = [
  { id: 'plow', icon: '⛏️', name: '翻土' },
  { id: 'water', icon: '🚿', name: '澆水' },
  { id: 'feed', icon: '🥕', name: '餵食' }
]
const activeTool = ref(null) // 裝備中的工具

// 花園農地 (2x2 = 4塊地)
// 狀態: 0=荒草(🌱), 1=翻土(🟫), 2=開花(隨機花朵)
const plots = ref(Array(4).fill(0))
const flowerTypes = ['🌻', '🌷', '🌼', '🌹']
const plotFlowers = ref(Array(4).fill('')) // 記錄每塊地開出的花

// 動物陣列
const animals = ref([
  { id: 'cow', icon: '🐄', isHappy: false, x: 10, y: 10, scaleX: 1 },
  { id: 'pig', icon: '🐖', isHappy: false, x: 40, y: 20, scaleX: 1 },
  { id: 'chicken', icon: '🐓', isHappy: false, x: 70, y: 30, scaleX: 1 }
])

let moveInterval = null // 動物移動的計時器

// 特效狀態
const showConfetti = ref(false)
const confettiPieces = ref([])
let confettiTimer = null

// 系統提示文字
const message = ref('歡迎來到課堂小工具！請點擊右側工具與農場互動 👇')

// --- 互動邏輯 ---

// 1. 選擇工具
const selectTool = (toolId) => {
  activeTool.value = toolId
  if (toolId === 'plow') message.value = '⛏️ 裝備【鋤頭】！點擊花園的雜草來翻土吧。'
  if (toolId === 'water') message.value = '🚿 裝備【澆水壺】！點擊已經翻過的土來種花。'
  if (toolId === 'feed') message.value = '🥕 裝備【飼料】！點擊小動物來餵食牠們。'
}

// --- 動物專屬合成音效 ---
const playAnimalSound = (animalId) => {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext
    if (!AudioContext) return
    const ctx = new AudioContext()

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

    if (animalId === 'cow') {
      // 牛：低沉的「哞～」 (三角波，頻率先升後降)
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = 'triangle'
      osc.frequency.setValueAtTime(120, ctx.currentTime)
      osc.frequency.exponentialRampToValueAtTime(150, ctx.currentTime + 0.4)
      osc.frequency.exponentialRampToValueAtTime(90, ctx.currentTime + 1.2)
      gain.gain.setValueAtTime(0, ctx.currentTime)
      gain.gain.linearRampToValueAtTime(0.5, ctx.currentTime + 0.2)
      gain.gain.linearRampToValueAtTime(0, ctx.currentTime + 1.2)
      osc.connect(gain)
      gain.connect(ctx.destination)
      osc.start(ctx.currentTime)
      osc.stop(ctx.currentTime + 1.2)
    } else if (animalId === 'pig') {
      // 豬：短促的「哼哼」 (鋸齒波，低頻急速下降)
      playOscillator('sawtooth', 150, 80, 0, 0.2, 0.4)
      playOscillator('sawtooth', 150, 80, 0.3, 0.2, 0.4)
    } else if (animalId === 'chicken') {
      // 雞：高亢的「咕咕咕」 (方波，高頻短促)
      playOscillator('square', 600, 500, 0, 0.1, 0.2)
      playOscillator('square', 650, 550, 0.15, 0.1, 0.2)
      playOscillator('square', 500, 400, 0.3, 0.15, 0.2)
    }
  } catch (error) {
    console.error('音效播放失敗', error)
  }
}

// 播放「種出花朵」的魔法音效
const playMagicSound = () => {
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)()
    const playNote = (freq, time, duration = 0.4) => {
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = 'sine' // 使用正弦波製造柔和的魔法音
      osc.frequency.value = freq
      osc.connect(gain)
      gain.connect(ctx.destination)
      gain.gain.setValueAtTime(0, ctx.currentTime + time)
      gain.gain.linearRampToValueAtTime(0.4, ctx.currentTime + time + 0.05)
      gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + time + duration)
      osc.start(ctx.currentTime + time)
      osc.stop(ctx.currentTime + time + duration)
    }
    // 播放上升的琶音
    playNote(523.25, 0)    // C5
    playNote(659.25, 0.1)   // E5
    playNote(783.99, 0.2)   // G5
    playNote(1046.50, 0.3, 0.5) // C6
  } catch (error) { console.error('音效播放失敗', error) }
}

// 產生隨機彩帶資料
const generateConfetti = () => {
  const colors = ['#f4b860', '#d97757', '#a8d5e2', '#f9a8d4', '#bef264', '#ffcf54']
  return Array.from({ length: 60 }).map(() => ({
    left: Math.random() * 100 + '%',
    animationDuration: (Math.random() * 2 + 3) + 's', // 掉落時間 3~5 秒
    animationDelay: Math.random() * 0.5 + 's',
    backgroundColor: colors[Math.floor(Math.random() * colors.length)]
  }))
}

// 2. 點擊農地
const interactPlot = (index) => {
  if (activeTool.value === 'plow') {
    if (plots.value[index] === 0) {
      plots.value[index] = 1
      message.value = '✨ 翻土完成！這塊地可以澆水種花了。'
    } else if (plots.value[index] === 1) {
      message.value = '這塊地已經翻過了喔！換【澆水壺】試試。'
    } else {
      message.value = '花已經盛開了，捨不得鏟掉呢！'
    }
  } else if (activeTool.value === 'water') {
    if (plots.value[index] === 1) {
      plots.value[index] = 2
      // 隨機決定開出什麼花
      plotFlowers.value[index] = flowerTypes[Math.floor(Math.random() * flowerTypes.length)]
      message.value = '🌸 花朵盛開了！真漂亮～'

      // 播放音效與彩帶
      playMagicSound()
      confettiPieces.value = generateConfetti()
      showConfetti.value = true
      if (confettiTimer) clearTimeout(confettiTimer)
      confettiTimer = setTimeout(() => {
        showConfetti.value = false
      }, 4000)
    } else if (plots.value[index] === 0) {
      message.value = '🌱 這裡還是雜草，要先用【鋤頭】翻土喔！'
    } else {
      message.value = '這朵花已經喝飽水了 💧'
    }
  } else {
    message.value = '請先從右側選擇【鋤頭】或【澆水壺】來互動喔！'
  }
}

// 3. 點擊動物
const interactAnimal = (index) => {
  if (activeTool.value === 'feed') {
    if (!animals.value[index].isHappy) {
      animals.value[index].isHappy = true
      message.value = `❤️ ${animals.value[index].icon} 吃得很開心！`
      playAnimalSound(animals.value[index].id) // 播放對應動物音效
      // 2秒後恢復原狀
      setTimeout(() => {
        animals.value[index].isHappy = false
      }, 2000)
    }
  } else {
    message.value = `拿著這個 ${animals.value[index].icon} 不吃喔，請選擇【餵食】！`
  }
}

// 4. 動物隨機移動邏輯
const moveAnimals = () => {
  animals.value.forEach(animal => {
    // 限制在牧場方框內移動，確保不會超出邊界 (x: 0~70%, y: 0~60%)
    const newX = Math.floor(Math.random() * 70)
    const newY = Math.floor(Math.random() * 60)
    
    // 判斷面向 (如果往右走，水平翻轉 emoji)
    if (newX > animal.x) {
      animal.scaleX = -1 // 面向右
    } else if (newX < animal.x) {
      animal.scaleX = 1  // 面向左
    }
    
    animal.x = newX
    animal.y = newY
  })
}

// 組件掛載時啟動移動，卸載時清除計時器
onMounted(() => {
  moveInterval = setInterval(moveAnimals, 3000)
})
onUnmounted(() => {
  if (moveInterval) clearInterval(moveInterval)
})
</script>

<template>
  <div class="card">
    <div class="intro-section">
      <h2>🏠 歡迎來到課堂小工具</h2>
      <p class="subtitle">這是一個專為課堂設計的互動平台，包含：</p>
      <ul class="features-list">
        <li><strong>🎲 抽籤機</strong>：支援名單匯入、不重複抽取與特效。</li>
        <li><strong>🏆 記分板</strong>：小組即時排名與快速加減分。</li>
        <li><strong>⏱️ 計時器</strong>：大畫面倒數與響鈴提示。</li>
        <li><strong>📝 測驗系統</strong>：自訂題目與解救動物小遊戲。</li>
      </ul>
    </div>

    <div class="farm-game">
      <h3 class="farm-title">🌻 奶油農場小遊戲</h3>
      <div class="message-box">{{ message }}</div>
      
      <div class="farm-layout">
        <!-- 左側：斜視角開放農場大世界 -->
        <div class="farm-world" :class="{'cursor-plow': activeTool === 'plow', 'cursor-water': activeTool === 'water', 'cursor-feed': activeTool === 'feed'}">
          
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
          
          <!-- 背景家園建築 -->
          <div class="house">🏡</div>
          
          <!-- 左下角：花園區 (4塊地) -->
          <div class="garden-area">
            <div class="zone-label">🌷 花園</div>
            <div class="garden-grid">
              <div class="plot" v-for="(status, index) in plots" :key="'plot'+index" @click="interactPlot(index)">
                <!-- 內容需反向傾斜以保持直立 -->
                <div class="plot-content">
                  <span v-if="status === 0" class="item weed">🌱</span>
                  <div v-else-if="status === 1" class="item dirt"></div>
                  <Transition name="pop">
                    <span v-if="status === 2" class="item flower">{{ plotFlowers[index] }}</span>
                  </Transition>
                </div>
              </div>
            </div>
          </div>

          <!-- 右下角：牧場區 (方框與動物) -->
          <div class="pasture-area">
            <div class="zone-label">🏡 牧場</div>
            <div class="fence-box">
              <!-- 動物會在方框內移動 -->
              <div 
                class="animal-wrapper" 
                v-for="(animal, index) in animals" 
                :key="animal.id"
                :style="{ left: animal.x + '%', top: animal.y + '%' }"
                @click="interactAnimal(index)"
              >
                <div class="flip-wrapper" :style="{ transform: `scaleX(${animal.scaleX})` }">
                  <div class="animal-icon" :class="{ 'is-happy': animal.isHappy }">{{ animal.icon }}</div>
                </div>
                <!-- 愛心特效 -->
                <Transition name="float-up">
                  <span v-if="animal.isHappy" class="heart">❤️</span>
                </Transition>
              </div>
            </div>
          </div>

        </div>

        <!-- 右側：精緻浮動工具列 -->
        <div class="floating-toolbar">
          <div class="toolbar-title">🛠️ 工具箱</div>
          <button 
            v-for="tool in tools" 
            :key="tool.id"
            class="tool-btn"
            :class="{ 'active': activeTool === tool.id }"
            @click="selectTool(tool.id)"
          >
            <span class="tool-icon">{{ tool.icon }}</span>
            <span class="tool-name">{{ tool.name }}</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  /* 移除死板方塊背景，讓內容直接浮現於草蓆背景上 */
  background: transparent;
  box-shadow: none;
  padding: 10px;
}

/* --- 頂部介紹區 --- */
.intro-section {
  background-color: #fffcf5;
  padding: 40px;
  margin-bottom: 40px;
  /* 融化奶油形狀 */
  border-radius: 3% 2% 4% 2% / 2% 4% 2% 3%;
  box-shadow: 0 10px 25px rgba(140, 123, 112, 0.08);
  position: relative;
}

.intro-section h2 {
  color: #5a4b41;
  margin-top: 0;
  text-align: center;
}

.subtitle {
  color: #8c7b70;
  font-size: 1.1rem;
  text-align: center;
  margin-bottom: 30px;
}

.features-list {
  list-style: none;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 25px;
}

.features-list li {
  flex: 1;
  min-width: 220px;
  /* 自然暖色調：淡淡的漸層底色 */
  background: linear-gradient(135deg, #fffcf5, #fff8e1);
  padding: 25px 20px;
  color: #5a4b41;
  /* 雲朵不規則形狀 1 */
  border-radius: 60% 40% 30% 70% / 60% 30% 70% 40%;
  box-shadow: 4px 8px 20px rgba(244, 184, 96, 0.15);
  border: none;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.features-list li:nth-child(2n) {
  /* 雲朵不規則形狀 2，加入薰衣草紫極淡漸層 */
  border-radius: 40% 60% 70% 30% / 50% 60% 40% 50%;
  background: linear-gradient(135deg, #fdf5e6, #f8f0fc);
}

.features-list li:nth-child(3n) {
  /* 雲朵不規則形狀 3 */
  border-radius: 50% 50% 30% 70% / 40% 60% 40% 60%;
}

.features-list li:nth-child(4n) {
  /* 雲朵不規則形狀 4 */
  border-radius: 70% 30% 50% 50% / 30% 40% 60% 70%;
}

.features-list li:hover {
  transform: translateY(-10px) scale(1.05);
  /* 強調色：薰衣草紫陰影 */
  box-shadow: 4px 15px 25px rgba(179, 157, 219, 0.3);
}

.features-list li strong {
  font-size: 1.2rem;
  margin-bottom: 8px;
  display: block;
  color: #f4b860; /* 向日葵黃強調標題 */
}

/* --- 農場遊戲區 --- */
.farm-game {
  background-color: #fffcf5;
  /* 融化奶油形狀 */
  border-radius: 2% 4% 2% 3% / 4% 2% 3% 2%;
  padding: 35px;
  box-shadow: inset 0 2px 10px rgba(0,0,0,0.02), 0 12px 25px rgba(140, 123, 112, 0.1);
}

.farm-title {
  text-align: center;
  color: #5a4b41;
  margin-top: 0;
}

.message-box {
  text-align: center;
  background-color: #ebdabe;
  color: #5a4b41;
  padding: 10px;
  border-radius: 8px;
  font-weight: bold;
  margin-bottom: 20px;
  min-height: 44px;
}

.farm-layout {
  display: flex;
  gap: 20px;
  align-items: stretch;
}

.farm-world {
  flex: 1;
  position: relative;
  background: linear-gradient(160deg, #a8e063 0%, #56ab2f 100%);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: inset 0 0 20px rgba(0,0,0,0.1), 0 8px 16px rgba(0,0,0,0.05);
  min-height: 450px;
}

/* 自訂游標 */
.cursor-plow { cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" style="font-size: 24px"><text y="24">⛏️</text></svg>') 16 16, auto; }
.cursor-water { cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" style="font-size: 24px"><text y="24">🚿</text></svg>') 16 16, auto; }
.cursor-feed { cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" style="font-size: 24px"><text y="24">🥕</text></svg>') 16 16, auto; }

.house {
  position: absolute;
  top: 8%;
  left: 50%;
  transform: translateX(-50%);
  font-size: 8rem;
  z-index: 1;
  user-select: none;
  filter: drop-shadow(0 10px 5px rgba(0,0,0,0.2));
}

.garden-area {
  position: absolute;
  bottom: 15%;
  left: 8%;
  width: 160px;
  height: 120px;
  z-index: 2;
}

.pasture-area {
  position: absolute;
  bottom: 12%;
  right: 10%;
  width: 220px;
  height: 160px;
  z-index: 2;
}

.fence-box {
  width: 100%;
  height: 100%;
  background-color: rgba(255, 255, 255, 0.4);
  border: 4px dashed #c4a993; /* 奶油木圍欄方框 */
  border-radius: 12px;
  position: relative; /* 最重要的一行：讓動物的範圍被限制在這裡面 */
}

.zone-label {
  position: absolute;
  top: -30px;
  left: 0;
  background-color: rgba(255, 255, 255, 0.7);
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: bold;
  color: #5a4b41;
  pointer-events: none;
}

.garden-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 15px;
  width: 100%;
  height: 100%;
}

.plot {
  background-color: #81c784;
  border-radius: 8px;
  box-shadow: 3px 4px 0 #558b2f;
  transform: skewX(-20deg);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s, filter 0.2s;
}

.plot:hover {
  filter: brightness(1.1);
  transform: skewX(-20deg) translateY(-2px);
  box-shadow: 3px 6px 0 #558b2f;
}

.plot-content {
  transform: skewX(20deg);
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  font-size: 1.8rem;
}

.item.dirt {
  width: 80%;
  height: 70%;
  background-color: #5d4037; /* 肥沃土壤色 */
  border-radius: 6px;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.3);
}

/* 彩帶特效 */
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
  100% { transform: translateY(500px) rotate(360deg); opacity: 0; }
}

.animal-wrapper {
  position: absolute;
  font-size: 3rem;
  cursor: pointer;
  transition: left 2.5s ease-in-out, top 2.5s ease-in-out, transform 0.2s; /* 平滑移動轉場 */
  filter: drop-shadow(0 6px 4px rgba(0,0,0,0.2));
}

.animal-wrapper:hover {
  transform: scale(1.1);
}

.flip-wrapper {
  transition: transform 0.4s ease; /* 轉身時的動畫 */
  display: inline-block;
}

.animal-icon {
  display: inline-block;
}

.is-happy {
  animation: jump 0.5s ease infinite alternate;
}

.heart {
  position: absolute;
  top: -20px;
  right: -10px;
  font-size: 1.5rem;
}

/* --- 右側浮動工具列 --- */
.floating-toolbar {
  width: 100px;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(8px);
  border: 1px solid #ebdabe;
  border-radius: 20px;
  padding: 15px 10px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.08);
  height: fit-content;
}

.toolbar-title {
  text-align: center;
  font-weight: bold;
  color: #5a4b41;
  margin-bottom: 5px;
  font-size: 0.9rem;
}

.tool-btn {
  background: transparent;
  border: 2px solid transparent;
  border-radius: 12px;
  padding: 8px 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  cursor: pointer;
  transition: all 0.2s;
}

.tool-btn:hover {
  background-color: #fffaf0;
  border-color: #ebdabe;
}

.tool-btn.active {
  background-color: #f4b860;
  border-color: #f4b860;
  color: white;
  transform: scale(1.05);
  box-shadow: 0 4px 10px rgba(244,184,96,0.3);
}

.tool-icon { font-size: 1.6rem; }
.tool-name { font-size: 0.8rem; font-weight: bold; color: inherit; }
.tool-btn:not(.active) .tool-name { color: #5a4b41; }

/* --- 動畫 --- */
@keyframes jump {
  0% { transform: translateY(0); }
  100% { transform: translateY(-10px); }
}

.pop-enter-active {
  animation: pop-in 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
@keyframes pop-in {
  0% { transform: scale(0); }
  100% { transform: scale(1); }
}

.float-up-enter-active, .float-up-leave-active {
  transition: all 0.5s ease;
}
.float-up-enter-from { opacity: 0; transform: translateY(10px); }
.float-up-leave-to { opacity: 0; transform: translateY(-20px); }
</style>