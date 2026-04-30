<script setup>
import { ref, computed } from 'vue'

// --- 測驗題目資料庫 (12題 VS Code 相關) ---
const questions = [
  { q: "VS Code 是由哪家公司開發的？", options: ["Google", "Apple", "Microsoft", "Amazon"], a: 2, exp: "VS Code 是由微軟 (Microsoft) 開發並開源的跨平台編輯器。" },
  { q: "開啟「命令提示字元 (Command Palette)」的預設快捷鍵是？", options: ["Ctrl/Cmd + P", "Ctrl/Cmd + Shift + P", "Ctrl/Cmd + B", "Ctrl/Cmd + F"], a: 1, exp: "Ctrl/Cmd + Shift + P 能開啟命令提示字元，可以輸入並執行 VS Code 的各種指令。" },
  { q: "下列哪個語言在 VS Code 中需要額外安裝擴充功能，才能有完整的除錯與執行支援？", options: ["JavaScript", "TypeScript", "HTML", "Python"], a: 3, exp: "VS Code 內建支援網頁前端語言 (JS/TS/HTML)，但 Python 需要額外安裝官方擴充功能以獲得完整支援。" },
  { q: "快速註解單行程式碼的預設快捷鍵是？", options: ["Ctrl/Cmd + /", "Ctrl/Cmd + \\", "Ctrl/Cmd + Z", "Ctrl/Cmd + C"], a: 0, exp: "按 Ctrl/Cmd + / 可以快速切換單行註解，編輯器會根據當前的語言自動使用正確的註解符號。" },
  { q: "隱藏或顯示左側「側邊欄 (Sidebar)」的快捷鍵是？", options: ["Ctrl/Cmd + S", "Ctrl/Cmd + B", "Ctrl/Cmd + E", "Ctrl/Cmd + D"], a: 1, exp: "Ctrl/Cmd + B (Sidebar) 可以快速開關左側的檔案總管或擴充功能面板，讓寫程式的畫面更大。" },
  { q: "要一次選取文件中所有相同的單字進行編輯，選取單字後該按什麼？", options: ["Ctrl/Cmd + D", "Ctrl/Cmd + Shift + L", "Alt + Click", "Ctrl/Cmd + F2"], a: 1, exp: "Ctrl/Cmd + Shift + L 會將游標選取所有的相同單字，適合用來一次重新命名所有變數。" },
  { q: "格式化文件 (Format Document) 讓程式碼變整齊的預設快捷鍵是？", options: ["Shift + Alt/Option + F", "Ctrl/Cmd + K", "Ctrl/Cmd + Format", "Tab + Space"], a: 0, exp: "Shift + Alt/Option + F 是預設的格式化快捷鍵，會呼叫 Prettier 等工具自動幫你排版程式碼。" },
  { q: "VS Code 的擴充功能安裝檔副檔名是什麼？", options: [".exe", ".vsc", ".vsix", ".zip"], a: 2, exp: "VS Code 的離線擴充功能套件副檔名是 .vsix，可以手動匯入安裝檔。" },
  { q: "如何快速關閉當前正在編輯的分頁？", options: ["Ctrl/Cmd + Q", "Ctrl/Cmd + W", "Ctrl/Cmd + X", "Ctrl/Cmd + C"], a: 1, exp: "Ctrl/Cmd + W (Window Close) 是各大編輯器與瀏覽器通用的關閉目前分頁快捷鍵。" },
  { q: "向下複製游標所在行的快捷鍵是？", options: ["Shift + Alt/Option + Down", "Ctrl/Cmd + C", "Ctrl/Cmd + D", "Alt + Down"], a: 0, exp: "Shift + Alt/Option + 下方向鍵可以極快速將目前所在行的程式碼往下複製一行。" },
  { q: "VS Code 是基於哪一個框架開發的，使其能跨平台運行？", options: ["React Native", "Flutter", "Electron", "Vue"], a: 2, exp: "VS Code 基於 Electron 框架開發，使用了 Chromium 和 Node.js 來實現跨平台桌面應用程式。" },
  { q: "在 VS Code 中，搜尋整個專案資料夾內檔案內容的快捷鍵是？", options: ["Ctrl/Cmd + F", "Ctrl/Cmd + Shift + F", "Ctrl/Cmd + P", "Ctrl/Cmd + H"], a: 1, exp: "Ctrl/Cmd + F 是單檔搜尋，加上 Shift 後 (Ctrl/Cmd + Shift + F) 即可在整個專案資料夾中進行全域搜尋。" }
]

// --- 遊戲狀態 ---
const initialZodiacs = ['🐁', '🐂', '🐅', '🐇', '🐉', '🐍', '🐎', '🐏', '🐒', '🐓', '🐕', '🐖']
const currentQIndex = ref(0)
const correctCount = ref(0)
const wrongCount = ref(0)
const jailedAnimals = ref([...initialZodiacs]) // 監獄中的動物
const freedAnimals = ref([]) // 被釋放的動物
const userAnswers = ref([]) // 記錄玩家的每一題選擇

const selectedOption = ref(null) // 玩家選的選項
const isChecking = ref(false) // 正在核對答案 (鎖定按鈕)
const isFinished = ref(false) // 測驗是否結束

// 特效狀態
const showConfetti = ref(false)
const confettiPieces = ref([])
const feedbackType = ref(null) // 'correct' 或 'wrong'

// 目前題目
const currentQuestion = computed(() => questions[currentQIndex.value])

// --- 音效系統 ---
const playCorrectSound = () => {
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)()
    const playNote = (freq, time) => {
      const osc = ctx.createOscillator()
      const gain = ctx.createGain()
      osc.type = 'triangle'
      osc.frequency.value = freq
      osc.connect(gain)
      gain.connect(ctx.destination)
      gain.gain.setValueAtTime(0, ctx.currentTime + time)
      gain.gain.linearRampToValueAtTime(0.3, ctx.currentTime + time + 0.05)
      gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + time + 0.4)
      osc.start(ctx.currentTime + time)
      osc.stop(ctx.currentTime + time + 0.4)
    }
    // 播放歡樂的琶音 (C5 -> E5 -> G5 -> C6)
    playNote(523.25, 0)
    playNote(659.25, 0.1)
    playNote(783.99, 0.2)
    playNote(1046.50, 0.3)
  } catch (error) {}
}

const playWrongSound = () => {
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)()
    const osc = ctx.createOscillator()
    const gain = ctx.createGain()
    osc.type = 'sawtooth' // 使用鋸齒波製造稍微刺耳的失落感
    osc.frequency.setValueAtTime(300, ctx.currentTime)
    osc.frequency.exponentialRampToValueAtTime(80, ctx.currentTime + 0.6) // 音調急速下降
    
    osc.connect(gain)
    gain.connect(ctx.destination)
    gain.gain.setValueAtTime(0, ctx.currentTime)
    gain.gain.linearRampToValueAtTime(0.3, ctx.currentTime + 0.05)
    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.6)
    
    osc.start(ctx.currentTime)
    osc.stop(ctx.currentTime + 0.6)
  } catch (error) {}
}

// --- 彩帶產生器 ---
const generateConfetti = () => {
  const colors = ['#f4b860', '#d97757', '#a8d5e2', '#f9a8d4', '#bef264', '#ffcf54']
  return Array.from({ length: 60 }).map(() => ({
    left: Math.random() * 100 + '%',
    animationDuration: (Math.random() * 2 + 2) + 's',
    animationDelay: Math.random() * 0.5 + 's',
    backgroundColor: colors[Math.floor(Math.random() * colors.length)]
  }))
}

// --- 選擇答案邏輯 ---
const selectAnswer = (index) => {
  if (isChecking.value) return // 防止重複點擊
  
  selectedOption.value = index
  isChecking.value = true
  const isCorrect = index === currentQuestion.value.a
  
  userAnswers.value.push(index) // 紀錄玩家答案
  
  if (isCorrect) {
    feedbackType.value = 'correct'
    correctCount.value++
    playCorrectSound()
    
    // 釋放一隻動物
    if (jailedAnimals.value.length > 0) {
      freedAnimals.value.push(jailedAnimals.value.shift())
    }
    
    // 顯示彩帶
    confettiPieces.value = generateConfetti()
    showConfetti.value = true
  } else {
    feedbackType.value = 'wrong'
    wrongCount.value++
    playWrongSound()
  }
  
  // 等待 1.5 秒後跳下一題
  setTimeout(() => {
    showConfetti.value = false
    feedbackType.value = null
    selectedOption.value = null
    isChecking.value = false
    
    if (currentQIndex.value < questions.length - 1) {
      currentQIndex.value++
    } else {
      isFinished.value = true // 測驗結束
    }
  }, 1500)
}

// --- 重新開始 ---
const restartQuiz = () => {
  currentQIndex.value = 0
  correctCount.value = 0
  wrongCount.value = 0
  jailedAnimals.value = [...initialZodiacs]
  freedAnimals.value = []
  userAnswers.value = [] // 清空玩家答案
  isFinished.value = false
}
</script>

<template>
  <div class="card">
    <h2>📝 測驗系統</h2>
    
    <!-- 頂部：動物監獄與大草原 -->
    <div class="zoo-container">
      <!-- 監獄區 -->
      <div class="prison-area">
        <div class="bars"></div> <!-- 鐵欄杆 -->
        <h4 class="area-title">🔒 監獄 (剩餘: {{ jailedAnimals.length }})</h4>
        <div class="animals">
          <span v-for="(animal, i) in jailedAnimals" :key="'j'+i" class="animal jailed">{{ animal }}</span>
        </div>
      </div>
      
      <!-- 自由區 -->
      <div class="freed-area">
        <h4 class="area-title">🌿 自由大草原 (已解救: {{ freedAnimals.length }})</h4>
        <TransitionGroup name="bounce" tag="div" class="animals">
          <span v-for="(animal, i) in freedAnimals" :key="'f'+i" class="animal freed">{{ animal }}</span>
        </TransitionGroup>
      </div>
    </div>

    <!-- 測驗進行區 (若未結束) -->
    <div class="quiz-container" v-if="!isFinished">
      <div class="question-header">
        <span class="q-number">題目 {{ currentQIndex + 1 }} / 12</span>
      </div>
      
      <h3 class="question-text">{{ currentQuestion.q }}</h3>
      
      <div class="options-grid">
        <button 
          v-for="(option, index) in currentQuestion.options" 
          :key="index"
          class="option-btn"
          :class="{
            'selected': selectedOption === index,
            'correct': isChecking && index === currentQuestion.a,
            'wrong': isChecking && selectedOption === index && selectedOption !== currentQuestion.a,
            'disabled': isChecking
          }"
          @click="selectAnswer(index)"
        >
          {{ option }}
        </button>
      </div>

      <!-- 答題回饋文字 -->
      <div class="feedback-msg" :class="feedbackType" v-if="feedbackType">
        {{ feedbackType === 'correct' ? '🎉 太棒了！答對囉！' : '❌ 哎呀，答錯了...' }}
      </div>
    </div>

    <!-- 測驗結束視窗 -->
    <div class="end-screen" v-if="isFinished">
      <h2>測驗結束！</h2>
      <div class="score-board">
        <div class="stat correct-stat">
          <span class="stat-num">{{ correctCount }}</span>
          <span class="stat-label">答對 (解救)</span>
        </div>
        <div class="stat wrong-stat">
          <span class="stat-num">{{ wrongCount }}</span>
          <span class="stat-label">答錯 (未解救)</span>
        </div>
      </div>
      <p class="end-msg">
        {{ correctCount === 12 ? '太厲害了！你把所有動物都救出來了！👑' : '還有動物被關著，再挑戰一次吧！💪' }}
      </p>

      <!-- 測驗回顧與解析區塊 -->
      <div class="review-section">
        <h3>📖 測驗回顧與解析</h3>
        <div v-for="(q, i) in questions" :key="i" class="review-item" :class="{'correct-item': userAnswers[i] === q.a, 'wrong-item': userAnswers[i] !== q.a}">
          <p class="review-q">{{ i + 1 }}. {{ q.q }}</p>
          <div class="review-answers">
            <span class="user-ans" :class="{'text-correct': userAnswers[i] === q.a, 'text-wrong': userAnswers[i] !== q.a}">
              你的答案：{{ q.options[userAnswers[i]] }}
            </span>
            <span class="correct-ans" v-if="userAnswers[i] !== q.a">
              正確答案：{{ q.options[q.a] }}
            </span>
          </div>
          <p class="review-exp">💡 解析：{{ q.exp }}</p>
        </div>
      </div>

      <button @click="restartQuiz" class="restart-btn">重新挑戰</button>
    </div>

    <!-- 彩帶特效 -->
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
  </div>
</template>

<style scoped>
.card {
  background-color: #fffaf0; 
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  position: relative;
  overflow: hidden;
}

/* --- 動物園區域 --- */
.zoo-container {
  display: flex;
  gap: 15px;
  margin-bottom: 30px;
  height: 120px;
}

.prison-area, .freed-area {
  flex: 1;
  border-radius: 12px;
  padding: 10px;
  position: relative;
  display: flex;
  flex-direction: column;
}

.area-title {
  margin: 0 0 10px 0;
  font-size: 0.9rem;
  text-align: center;
  z-index: 3;
}

.prison-area {
  background-color: #dcd7d2;
  border: 3px solid #8c7b70;
  color: #5a4b41;
  overflow: hidden; /* 確保欄杆不超出框 */
}

/* 監獄鐵欄杆效果 */
.prison-area .bars {
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    to right,
    transparent,
    transparent 30px,
    #6b5e54 30px,
    #6b5e54 38px
  );
  z-index: 2;
  pointer-events: none;
  opacity: 0.7;
}

.freed-area {
  background-color: #eaf3e5;
  border: 3px solid #9dc49d;
  color: #4a684a;
}

.animals {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  justify-content: center;
  z-index: 1; /* 動物在欄杆後面 */
}

.animal {
  font-size: 1.8rem;
}

.animal.jailed {
  opacity: 0.8;
  filter: grayscale(0.5);
}

.animal.freed {
  animation: happy-jump 1s infinite alternate;
}

/* --- 測驗區域 --- */
.quiz-container {
  background-color: #fdfbf7;
  border-radius: 12px;
  padding: 25px;
  box-shadow: inset 0 2px 5px rgba(0,0,0,0.03);
  text-align: center;
}

.q-number {
  background-color: #ebdabe;
  color: #5a4b41;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: bold;
}

.question-text {
  margin: 20px 0 30px 0;
  color: #5a4b41;
  font-size: 1.4rem;
}

.options-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.option-btn {
  background-color: #fff;
  border: 2px solid #ebdabe;
  border-radius: 10px;
  padding: 15px;
  font-size: 1.1rem;
  color: #5a4b41;
  cursor: pointer;
  transition: all 0.2s;
}

.option-btn:hover:not(.disabled) {
  background-color: #f7eedf;
  transform: translateY(-2px);
}

/* 選項狀態樣式 */
.option-btn.disabled { cursor: not-allowed; opacity: 0.8; }
.option-btn.correct { background-color: #d1e3d1 !important; border-color: #7fa67f; color: #3d5e3d; font-weight: bold; }
.option-btn.wrong { background-color: #f5e6e6 !important; border-color: #d97757; color: #a14122; text-decoration: line-through; }

.feedback-msg {
  margin-top: 20px;
  font-size: 1.5rem;
  font-weight: bold;
  animation: pop-in 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.feedback-msg.correct { color: #5ea85e; }
.feedback-msg.wrong { color: #d97757; }

/* --- 結束視窗 --- */
.end-screen {
  text-align: center;
  background-color: #fdfbf7;
  padding: 40px 20px;
  border-radius: 15px;
  border: 2px dashed #ebdabe;
}

.score-board {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin: 20px 0;
}

.stat { display: flex; flex-direction: column; align-items: center; }
.stat-num { font-size: 4rem; font-weight: 900; }
.stat-label { font-size: 1rem; font-weight: bold; }
.correct-stat { color: #7fa67f; }
.wrong-stat { color: #d97757; }

.end-msg { font-size: 1.2rem; color: #8c7b70; margin-bottom: 25px; }

.restart-btn {
  background-color: #c4a993;
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1.2rem;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.2s;
}
.restart-btn:hover { background-color: #b0957f; }

/* --- 回顧與解析區塊 --- */
.review-section {
  text-align: left;
  margin: 30px 0;
  padding: 20px;
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.review-section h3 {
  text-align: center;
  color: #5a4b41;
  margin-bottom: 20px;
}

.review-item {
  padding: 15px;
  margin-bottom: 15px;
  border-radius: 8px;
  border-left: 5px solid #ebdabe;
  background-color: #fdfbf7;
}

.review-item.correct-item { border-left-color: #7fa67f; background-color: #f2f9f2; }
.review-item.wrong-item { border-left-color: #d97757; background-color: #fcf1ef; }

.review-q {
  font-weight: bold;
  font-size: 1.1rem;
  color: #5a4b41;
  margin: 0 0 10px 0;
}

.review-answers {
  display: flex;
  gap: 20px;
  margin-bottom: 8px;
  font-size: 0.95rem;
  font-weight: bold;
}

.text-correct { color: #5ea85e; }
.text-wrong { color: #d97757; }
.correct-ans { color: #5ea85e; }

.review-exp {
  margin: 0;
  color: #8c7b70;
  font-size: 0.9rem;
  line-height: 1.4;
}

/* --- 特效與動畫 --- */
@keyframes pop-in {
  0% { transform: scale(0.5); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

@keyframes happy-jump {
  0% { transform: translateY(0); }
  100% { transform: translateY(-8px); }
}

.bounce-enter-active {
  animation: pop-in 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

/* 彩帶 CSS */
.confetti-container { position: absolute; inset: 0; pointer-events: none; z-index: 10; }
.confetti-piece {
  position: absolute;
  width: 10px; height: 20px; top: -20px;
  border-radius: 2px;
  animation-name: fall;
  animation-timing-function: linear;
}
@keyframes fall {
  0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
  100% { transform: translateY(500px) rotate(360deg); opacity: 0; }
}
</style>