<script setup>
import { ref, computed } from 'vue';

const rawInput = ref(''); // 使用者輸入的名單
const pool = ref([]); // 目前剩餘的名單池
const currentDisplay = ref('準備抽籤'); // 畫面上跳轉的文字
const isSpinning = ref(false);
const result = ref(null);
const excludeSelected = ref(true); // 是否排除已抽中

// 初始化名單池
const initPool = () => {
  const list = rawInput.value
    .split('\n')
    .map(name => name.trim())
    .filter(name => name !== '');
  
  if (list.length === 0) {
    alert('請輸入名單！');
    return false;
  }
  pool.value = [...list];
  result.value = null;
  currentDisplay.value = '準備抽籤';
  return true;
};

// 開始抽籤
const startDraw = () => {
  // 如果名單池為空，或是重新開始
  if (pool.value.length === 0) {
    if (!initPool()) return;
  }

  if (isSpinning.value) return;

  isSpinning.value = true;
  result.value = null;
  
  let duration = 2000; // 動畫持續時間 (ms)
  let startTime = Date.now();

  const animate = () => {
    const elapsed = Date.now() - startTime;
    
    if (elapsed < duration) {
      // 隨機選一個顯示，製造跳轉效果
      const randomIndex = Math.floor(Math.random() * pool.value.length);
      currentDisplay.value = pool.value[randomIndex];
      requestAnimationFrame(animate);
    } else {
      // 最終結果
      finalizeDraw();
    }
  };

  requestAnimationFrame(animate);
};

const finalizeDraw = () => {
  const finalIndex = Math.floor(Math.random() * pool.value.length);
  const winner = pool.value[finalIndex];
  
  currentDisplay.value = winner;
  result.value = winner;
  isSpinning.value = false;

  // 如果勾選排除，則從池子移除
  if (excludeSelected.value) {
    pool.value.splice(finalIndex, 1);
  }
};

// 重置所有狀態
const reset = () => {
  pool.value = [];
  result.value = null;
  currentDisplay.value = '準備抽籤';
};
</script>

<template>
  <div class="selector-container">
    <h1>🎯 課堂互動隨機抽籤機</h1>

    <div class="layout">
      <!-- 左側：輸入與設定 -->
      <div class="panel settings">
        <h3>1. 匯入名單</h3>
        <textarea 
          v-model="rawInput" 
          placeholder="請輸入名單，每行一個項目...&#10;例如：&#10;王小明&#10;李大華&#10;第一組"
          :disabled="isSpinning"
        ></textarea>
        
        <div class="options">
          <label>
            <input type="checkbox" v-model="excludeSelected"> 排除已抽中項目
          </label>
          <button @click="reset" class="btn-secondary">清空重置</button>
        </div>
        
        <div class="stats" v-if="pool.length > 0">
          剩餘名單數量：{{ pool.length }}
        </div>
      </div>

      <!-- 右側：抽籤顯示區 -->
      <div class="panel display-area">
        <h3>2. 抽籤結果</h3>
        <div class="display-card" :class="{ 'is-spinning': isSpinning, 'has-result': result }">
          {{ currentDisplay }}
        </div>
        
        <button 
          @click="startDraw" 
          :disabled="isSpinning || (pool.length === 0 && !rawInput)"
          class="btn-primary"
        >
          {{ isSpinning ? '挑選中...' : '開始抽籤' }}
        </button>

        <p v-if="pool.length === 0 && rawInput && result" class="empty-msg">
          🎉 名單已全部抽完！
        </p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.selector-container { max-width: 800px; margin: 2rem auto; font-family: sans-serif; text-align: center; }
.layout { display: flex; gap: 2rem; margin-top: 1.5rem; text-align: left; }
.panel { flex: 1; padding: 1.5rem; border: 1px solid #ddd; border-radius: 12px; background: #f9f9f9; }
textarea { width: 100%; height: 200px; padding: 0.5rem; border-radius: 8px; border: 1px solid #ccc; resize: none; margin-bottom: 1rem; box-sizing: border-box; }
.options { display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem; }
.display-area { display: flex; flex-direction: column; align-items: center; justify-content: center; background: #fff; box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
.display-card { 
  width: 100%; height: 150px; display: flex; align-items: center; justify-content: center; 
  font-size: 2.5rem; font-weight: bold; color: #333; border: 4px dashed #ccc; 
  border-radius: 15px; margin-bottom: 1.5rem; transition: all 0.3s;
}
.is-spinning { border-color: #3498db; color: #3498db; transform: scale(1.05); }
.has-result { border-style: solid; border-color: #2ecc71; color: #2ecc71; background: #f0fff4; }
.btn-primary { 
  background: #3498db; color: white; border: none; padding: 1rem 2rem; 
  font-size: 1.2rem; border-radius: 30px; cursor: pointer; transition: background 0.2s;
}
.btn-primary:hover:not(:disabled) { background: #2980b9; }
.btn-primary:disabled { background: #bdc3c7; cursor: not-allowed; }
.btn-secondary { background: none; border: 1px solid #95a5a6; color: #7f8c8d; padding: 0.3rem 0.6rem; border-radius: 4px; cursor: pointer; }
.stats { font-size: 0.9rem; color: #666; }
.empty-msg { margin-top: 1rem; color: #e67e22; font-weight: bold; }

@media (max-width: 600px) { .layout { flex-direction: column; } }
</style>