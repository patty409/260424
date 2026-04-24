<script setup>
import { ref, computed } from 'vue';

const teams = ref([
  { id: 1, name: '第一組', score: 0 },
  { id: 2, name: '第二組', score: 0 },
  { id: 3, name: '第三組', score: 0 }
]);
const newTeamName = ref('');

const addTeam = () => {
  if (!newTeamName.value.trim()) return;
  teams.value.push({
    id: Date.now(),
    name: newTeamName.value.trim(),
    score: 0
  });
  newTeamName.value = '';
};

const removeTeam = (id) => {
  if (confirm('確定要刪除此組別嗎？')) {
    teams.value = teams.value.filter(t => t.id !== id);
  }
};

const updateScore = (id, amount) => {
  const team = teams.value.find(t => t.id === id);
  if (team) team.score += amount;
};

// 根據分數由高到低排序
const sortedTeams = computed(() => {
  return [...teams.value].sort((a, b) => b.score - a.score);
});
</script>

<template>
  <div class="scoreboard-container">
    <h1>🏆 小組競賽記分板</h1>

    <!-- 設定區 -->
    <div class="panel setup-box">
      <input 
        v-model="newTeamName" 
        @keyup.enter="addTeam"
        placeholder="輸入新小組名稱..." 
        type="text"
      />
      <button @click="addTeam" class="btn-add">➕ 新增組別</button>
    </div>

    <!-- 記分板列表 -->
    <div class="board">
      <TransitionGroup name="flip-list" tag="div" class="team-list">
        <div 
          v-for="(team, index) in sortedTeams" 
          :key="team.id" 
          class="team-card"
          :class="{ 'rank-first': index === 0 && team.score > 0 }"
        >
          <div class="rank-badge">{{ index + 1 }}</div>
          <div class="team-info">
            <span class="team-name">{{ team.name }}</span>
          </div>
          <div class="score-display">{{ team.score }} 分</div>
          <div class="action-buttons">
            <button @click="updateScore(team.id, 5)" class="btn-plus">+5</button>
            <button @click="updateScore(team.id, 1)" class="btn-plus">+1</button>
            <button @click="updateScore(team.id, -1)" class="btn-minus">-1</button>
            <button @click="removeTeam(team.id)" class="btn-del">🗑️</button>
          </div>
        </div>
      </TransitionGroup>
    </div>
  </div>
</template>

<style scoped>
.scoreboard-container { max-width: 700px; margin: 2rem auto; text-align: center; }
.panel { background: #fff; padding: 1.5rem; border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); margin-bottom: 2rem; }
.setup-box { display: flex; gap: 10px; }
.setup-box input { flex: 1; padding: 10px; border-radius: 8px; border: 1px solid #ddd; font-size: 1rem; }
.btn-add { background: #2ecc71; color: white; border: none; padding: 10px 20px; border-radius: 8px; cursor: pointer; }

.team-list { display: flex; flex-direction: column; gap: 12px; }
.team-card { 
  display: flex; align-items: center; background: white; padding: 15px 20px; 
  border-radius: 12px; box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  transition: all 0.5s ease;
}
.rank-first { border: 2px solid #f1c40f; background: #fffdf0; transform: scale(1.02); }
.rank-badge { width: 30px; height: 30px; background: #34495e; color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; margin-right: 15px; font-weight: bold; }
.rank-first .rank-badge { background: #f1c40f; color: #333; }

.team-info { flex: 1; text-align: left; }
.team-name { font-size: 1.2rem; font-weight: bold; }
.score-display { font-size: 1.5rem; font-weight: 800; color: #3498db; margin: 0 20px; min-width: 80px; }

.action-buttons { display: flex; gap: 6px; }
.action-buttons button { padding: 6px 12px; border: none; border-radius: 6px; cursor: pointer; font-weight: bold; }
.btn-plus { background: #e8f5e9; color: #2e7d32; }
.btn-plus:hover { background: #c8e6c9; }
.btn-minus { background: #ffebee; color: #c62828; }
.btn-del { background: none; color: #ccc; font-size: 1rem; }
.btn-del:hover { color: #e74c3c; }

/* 動態排序動畫 */
.flip-list-move { transition: transform 0.6s ease; }

@media (max-width: 600px) {
  .team-card { flex-wrap: wrap; justify-content: center; }
  .action-buttons { margin-top: 10px; width: 100%; justify-content: center; }
}
</style>