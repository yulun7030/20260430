<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const canvasRef = ref(null)
const boardContainer = ref(null)
let ctx = null
const isDrawing = ref(false)

// 畫筆顏色定義
const colors = [
  { id: 'black', hex: '#5a4b41', name: '墨黑' },
  { id: 'red', hex: '#d97757', name: '磚紅' },
  { id: 'yellow', hex: '#f4b860', name: '暖橘' },
  { id: 'green', hex: '#81c784', name: '草綠' },
  { id: 'blue', hex: '#a8d5e2', name: '天藍' },
  { id: 'eraser', hex: '#ffffff', name: '橡皮擦', icon: '🧽' }
]

const activeColor = ref(colors[0].hex)
const lineWidth = ref(4)

// 初始化畫布尺寸與設定
const initCanvas = () => {
  const canvas = canvasRef.value
  const container = boardContainer.value
  if (!canvas || !container) return

  // 設定畫布尺寸符合容器大小
  canvas.width = container.clientWidth
  canvas.height = container.clientHeight

  ctx = canvas.getContext('2d')
  ctx.lineCap = 'round'
  ctx.lineJoin = 'round'
  
  // 預設填滿白色背景
  ctx.fillStyle = '#ffffff'
  ctx.fillRect(0, 0, canvas.width, canvas.height)
}

onMounted(() => {
  initCanvas()
  // 當視窗縮放時重新調整尺寸
  window.addEventListener('resize', initCanvas)
})

onUnmounted(() => {
  window.removeEventListener('resize', initCanvas)
})

// 取得滑鼠或觸控的座標
const getPos = (e) => {
  const rect = canvasRef.value.getBoundingClientRect()
  const clientX = e.touches ? e.touches[0].clientX : e.clientX
  const clientY = e.touches ? e.touches[0].clientY : e.clientY
  return {
    x: clientX - rect.left,
    y: clientY - rect.top
  }
}

// 開始畫畫
const startDraw = (e) => {
  isDrawing.value = true
  const { x, y } = getPos(e)
  ctx.beginPath()
  ctx.moveTo(x, y)
  // 如果是橡皮擦，筆刷加粗
  ctx.lineWidth = activeColor.value === '#ffffff' ? 25 : lineWidth.value
  ctx.strokeStyle = activeColor.value
}

// 畫畫過程
const draw = (e) => {
  if (!isDrawing.value) return
  e.preventDefault() // 防止在觸控裝置上拖曳時畫面跟著捲動
  const { x, y } = getPos(e)
  ctx.lineTo(x, y)
  ctx.stroke()
}

// 結束畫畫
const stopDraw = () => {
  if (!isDrawing.value) return
  isDrawing.value = false
  ctx.closePath()
}

// 清空畫板
const clearBoard = () => {
  if (confirm('確定要清空畫板嗎？')) {
    ctx.fillStyle = '#ffffff'
    ctx.fillRect(0, 0, canvasRef.value.width, canvasRef.value.height)
  }
}
</script>

<template>
  <div class="card board-layout">
    <!-- 左側：繪圖區 -->
    <div class="canvas-container" ref="boardContainer">
      <canvas 
        ref="canvasRef"
        @mousedown="startDraw"
        @mousemove="draw"
        @mouseup="stopDraw"
        @mouseleave="stopDraw"
        @touchstart="startDraw"
        @touchmove="draw"
        @touchend="stopDraw"
        @touchcancel="stopDraw"
      ></canvas>
    </div>

    <!-- 右側：工具列 -->
    <div class="toolbar">
      <h3 class="toolbar-title">🎨 畫筆</h3>
      <div class="color-picker">
        <button 
          v-for="color in colors" 
          :key="color.id"
          class="color-btn"
          :class="{ active: activeColor === color.hex }"
          :style="{ backgroundColor: color.hex }"
          @click="activeColor = color.hex"
          :title="color.name"
        >
          <span v-if="color.icon">{{ color.icon }}</span>
        </button>
      </div>
      
      <button class="clear-btn" @click="clearBoard">🗑️ 清空畫板</button>
    </div>
  </div>
</template>

<style scoped>
.card {
  background-color: #fffaf0; 
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}

.board-layout {
  display: flex;
  gap: 20px;
  height: calc(100vh - 120px); /* 讓畫板自適應視窗高度 */
}

.canvas-container {
  flex: 1;
  background-color: #fff;
  border-radius: 12px;
  border: 2px dashed #ebdabe;
  overflow: hidden;
  cursor: crosshair;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  touch-action: none; /* 防止在手機平板上觸發瀏覽器的預設手勢 */
}

.toolbar {
  width: 80px;
  background-color: #fdfbf7;
  border-radius: 12px;
  padding: 15px 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.02);
}

.toolbar-title {
  margin: 0;
  font-size: 1rem;
  color: #5a4b41;
  text-align: center;
}

.color-picker {
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 100%;
}

.color-btn {
  width: 100%;
  aspect-ratio: 1;
  border-radius: 50%;
  border: 3px solid transparent;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
}

.color-btn:not([style*="background-color: #ffffff"]) {
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

/* 橡皮擦的特殊外框 */
.color-btn[style*="background-color: #ffffff"] {
  border-color: #ebdabe;
  background-color: #fffaf0 !important;
}

.color-btn.active {
  transform: scale(1.15);
  border-color: #5a4b41;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.clear-btn {
  margin-top: auto;
  background-color: #e5e5e5;
  color: #5a4b41;
  border: none;
  border-radius: 8px;
  padding: 10px 5px;
  font-size: 0.9rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
}

.clear-btn:hover {
  background-color: #d4d4d4;
}
</style>