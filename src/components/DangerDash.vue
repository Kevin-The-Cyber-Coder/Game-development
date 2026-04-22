<!-- DangerDash.vue -->
<template>
  <div class="game-area" @touchstart="jump" @mousedown="jump">
    <div class="score">Distance: {{ distance }}m</div>
    <div class="runner" :class="{ jumping: isJumping }" :style="{ bottom: runnerY + 'px' }">🏃</div>
    <div v-for="(obs, i) in obstacles" :key="i" class="obstacle" :style="{ left: obs.x + 'px' }">🌵</div>
    <div v-if="isDead" class="overlay">
      <h2>CRASHED!</h2>
      <button @click="startGame">Try Again</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
const emit = defineEmits(['game-over']);

const distance = ref(0);
const runnerY = ref(0);
const isJumping = ref(false);
const obstacles = ref([]);
const isDead = ref(false);
let gameLoop;

const startGame = () => {
  distance.value = 0;
  obstacles.value = [{ x: 600 }];
  isDead.value = false;
  runnerY.value = 0;
  gameLoop = setInterval(update, 20);
};

const jump = () => {
  if (isJumping.value || isDead.value) return;
  isJumping.value = true;
  let velocity = 12;
  const gravity = 0.6;

  const jumpInterval = setInterval(() => {
    runnerY.value += velocity;
    velocity -= gravity;
    if (runnerY.value <= 0) {
      runnerY.value = 0;
      isJumping.value = false;
      clearInterval(jumpInterval);
    }
  }, 20);
};

const update = () => {
  distance.value++;
  obstacles.value.forEach(obs => {
    obs.x -= 5;
    // Collision Detection
    if (obs.x > 20 && obs.x < 60 && runnerY.value < 40) {
      clearInterval(gameLoop);
      isDead.value = true;
      emit('game-over', distance.value);
    }
  });

  if (obstacles.value[0].x < -50) {
    obstacles.value.shift();
    obstacles.value.push({ x: 500 + Math.random() * 300 });
  }
};

onMounted(startGame);
onUnmounted(() => clearInterval(gameLoop));
</script>

<style scoped>
.game-area { width: 100%; height: 200px; background: #87CEEB; position: relative; overflow: hidden; border-bottom: 4px solid #555; }
.runner { position: absolute; left: 30px; font-size: 40px; transition: bottom 0.1s linear; }
.obstacle { position: absolute; bottom: 0; font-size: 30px; }
.score { position: absolute; top: 10px; right: 10px; font-weight: bold; }
</style>
