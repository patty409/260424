<script setup>
import { ref } from 'vue';
import RandomSelector from './components/RandomSelector.vue'
import Scoreboard from './components/Scoreboard.vue'

const currentTool = ref('selector');
</script>

<template>
  <div class="app-container">
    <nav class="tool-nav">
      <button 
        :class="{ active: currentTool === 'selector' }" 
        @click="currentTool = 'selector'"
      >
        🎲 隨機抽籤機
      </button>
      <button 
        :class="{ active: currentTool === 'scoreboard' }" 
        @click="currentTool = 'scoreboard'"
      >
        🏆 競賽記分板
      </button>
    </nav>

    <main class="content">
      <RandomSelector v-if="currentTool === 'selector'" />
      <Scoreboard v-if="currentTool === 'scoreboard'" />
    </main>
  </div>
</template>

<style>
body { background-color: #f0f2f5; margin: 0; }
.app-container { font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif; }
.tool-nav { display: flex; justify-content: center; gap: 10px; padding: 20px; background: #fff; box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
.tool-nav button { 
  padding: 10px 20px; font-size: 1rem; border: none; background: #eee; 
  border-radius: 8px; cursor: pointer; transition: all 0.3s;
}
.tool-nav button.active { background: #3498db; color: white; }
.tool-nav button:hover:not(.active) { background: #e0e0e0; }

.content { padding: 0 20px; }
</style>
