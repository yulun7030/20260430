<script setup>
import { ref, computed, watch } from 'vue'

// 使用 ref 處理小組資料，並加入唯一 id 以確保動畫與追蹤正確
const groups = ref([
  { id: 1, name: '第一組', score: 0 },
  { id: 2, name: '第二組', score: 0 },
  { id: 3, name: '第三組', score: 0 }
])

// 初始化時讀取 Local Storage 內的資料
const savedData = localStorage.getItem('classroom-scores')
if (savedData) {
  const parsed = JSON.parse(savedData)
  // 相容舊資料，若無 id 則自動補上
  groups.value = parsed.map((g, index) => ({
    id: g.id !== undefined ? g.id : index + 1,
    name: g.name,
    score: g.score
  }))
}

// 深度監聽資料變化，自動存入 Local Storage
watch(groups, (newVal) => {
  localStorage.setItem('classroom-scores', JSON.stringify(newVal))
}, { deep: true })

// 加減分功能 (透過 id 尋找確切小組，不受排序影響)
const updateScore = (id, amount) => {
  const group = groups.value.find(g => g.id === id)
  if (group) {
    group.score += amount
  }
}

// 新增小組
const addGroup = () => {
  const newId = groups.value.length ? Math.max(...groups.value.map(g => g.id)) + 1 : 1
  groups.value.push({ id: newId, name: `第${newId}組`, score: 0 })
}

// 移除小組
const removeGroup = (id) => {
  groups.value = groups.value.filter(g => g.id !== id)
}

// 計算最高分 (用於標示領先者)
const maxScore = computed(() => {
  if (groups.value.length === 0) return 0
  return Math.max(...groups.value.map(g => g.score))
})

// 即時排序的小組列表 (分數高 -> 分數低)
const sortedGroups = computed(() => {
  return [...groups.value].sort((a, b) => b.score - a.score)
})
</script>

<template>
  <div class="card">
    <div class="header">
      <h2>🏆 記分板</h2>
      <button @click="addGroup" class="btn primary-btn">➕ 新增小組</button>
    </div>

    <!-- 使用 TransitionGroup 達成名次調換時的平滑動畫 -->
    <TransitionGroup name="list" tag="div" class="scoreboard">
      <div 
        v-for="(group, index) in sortedGroups" 
        :key="group.id" 
        class="group-card"
        :class="{ 'is-leader': group.score === maxScore && group.score > 0 }"
      >
        <div class="card-top">
          <span v-if="group.score === maxScore && group.score > 0" class="badge leader-badge">👑 領先</span>
          <span v-else class="badge rank-badge">#{{ index + 1 }}</span>
          <button @click="removeGroup(group.id)" class="delete-btn" title="刪除小組">✖</button>
        </div>

        <!-- 自定義小組名稱 (雙向綁定) -->
        <input v-model="group.name" class="group-name" />
        
        <p class="score">{{ group.score }}</p>
        
        <div class="actions">
          <button @click="updateScore(group.id, -1)" class="btn score-btn minus">-1</button>
          <button @click="updateScore(group.id, 1)" class="btn score-btn plus">+1</button>
          <button @click="updateScore(group.id, 5)" class="btn score-btn plus">+5</button>
        </div>
      </div>
    </TransitionGroup>
  </div>
</template>

<style scoped>
.card {
  background-color: #fffaf0; 
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
}

h2 {
  margin: 0;
  color: #5a4b41;
}

.scoreboard {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

.group-card {
  background-color: #fdfbf7; 
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  border: 2px solid transparent;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  transition: all 0.3s ease;
}

/* 領先者高亮樣式 */
.group-card.is-leader {
  border-color: #f4b860;
  box-shadow: 0 4px 15px rgba(244, 184, 96, 0.2);
  background-color: #fffcf5;
}

.card-top {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.badge {
  font-size: 0.8rem;
  padding: 4px 10px;
  border-radius: 12px;
  font-weight: bold;
}

.leader-badge {
  background-color: #f4b860;
  color: #fff;
}

.rank-badge {
  background-color: #ebdabe;
  color: #8c7b70;
}

.delete-btn {
  background: none;
  border: none;
  color: #d4c4b7;
  cursor: pointer;
  font-size: 1rem;
  transition: color 0.2s;
}

.delete-btn:hover {
  color: #d97757;
}

.group-name {
  width: 90%;
  border: none;
  background: transparent;
  text-align: center;
  font-size: 1.2rem;
  font-weight: bold;
  color: #5a4b41;
  font-family: inherit;
  padding: 4px;
  border-bottom: 2px dashed transparent;
  transition: border-bottom 0.2s;
}

.group-name:focus {
  outline: none;
  border-bottom: 2px dashed #ebdabe;
}

.score {
  font-size: 3.5rem;
  font-weight: 900;
  color: #8c7b70;
  margin: 15px 0;
}

.group-card.is-leader .score {
  color: #d97757;
}

.actions {
  display: flex;
  gap: 8px;
  width: 100%;
  justify-content: center;
}

.btn {
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.2s, transform 0.1s;
}

.btn:active {
  transform: scale(0.95);
}

.primary-btn {
  background-color: #c4a993;
  color: white;
  padding: 10px 20px;
}

.primary-btn:hover {
  background-color: #b0957f;
}

.score-btn {
  flex: 1;
  padding: 10px 0;
  font-size: 1rem;
}

.score-btn.minus {
  background-color: #f5e6e6;
  color: #c98a8a;
}

.score-btn.minus:hover {
  background-color: #ebd1d1;
}

.score-btn.plus {
  background-color: #e6f0e6;
  color: #7fa67f;
}

.score-btn.plus:hover {
  background-color: #d1e3d1;
}

/* Vue TransitionGroup 排列動畫 */
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: scale(0.9) translateY(30px);
}

.list-leave-active {
  position: absolute; /* 確保離開的元素不佔據空間，讓其他元素平滑補位 */
}
</style>
