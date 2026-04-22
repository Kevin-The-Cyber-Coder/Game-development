<template>
  <div class="game-hub">
    <header v-if="!activeGame">
      <h1>VUE ARCADE 2026</h1>
      <p>Global High Score: {{ globalHighScore }}</p>
    </header>

    <!-- Game Selection Menu -->
    <div v-if="!activeGame" class="menu">
      <div v-for="game in games" :key="game.id" class="game-card" @click="activeGame = game.id">
        <div class="icon">{{ game.icon }}</div>
        <h2>{{ game.title }}</h2>
        <button>Play Now</button>
      </div>
    </div>

    <!-- Active Game Container -->
    <div v-else class="game-view">
      <button class="back-btn" @click="activeGame = null">← Back to Menu</button>

      <SnakeGame v-if="activeGame === 'snake'" @game-over="updateGlobalScore" />
      <DangerDash v-if="activeGame === 'dash'" @game-over="updateGlobalScore" />
      <MatchThree v-if="activeGame === 'match'" @game-over="updateGlobalScore" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import SnakeGame from './components/SnakeGame.vue';
import DangerDash from './components/DangerDash.vue';
import MatchThree from './components/MatchThree.vue';

const activeGame = ref(null);
const globalHighScore = ref(localStorage.getItem('global-high-score') || 0);

const games = [
  { id: 'snake', title: 'Retro Snake', icon: '🐍' },
  { id: 'dash', title: 'Danger Dash', icon: '🏃' },
  { id: 'match', title: 'Fruit Match', icon: '🍎' }
];

const updateGlobalScore = (score) => {
  if (score > globalHighScore.value) {
    globalHighScore.value = score;
    localStorage.setItem('global-high-score', score);
  }
};
</script>

<style>
.game-hub { max-width: 800px; margin: 0 auto; text-align: center; font-family: sans-serif; }
.menu { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; padding: 20px; }
.game-card { border: 2px solid #333; padding: 20px; border-radius: 12px; cursor: pointer; transition: transform 0.2s; }
.game-card:hover { transform: scale(1.05); background: #f0f0f0; }
.icon { font-size: 3rem; }
.back-btn { margin: 10px; padding: 8px 16px; cursor: pointer; }
</style>
