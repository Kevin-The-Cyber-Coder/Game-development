<template>
  <div class="game-container">
    <div class="stats">
      <div>Score: {{ score }}</div>
      <div>High Score: {{ highScore }}</div>
    </div>

    <div class="game-board" :style="boardStyle">
      <div
        v-for="(cell, index) in gridCount"
        :key="index"
        class="cell"
        :class="{
          snake: isSnake(index),
          food: foodIndex === index,
          head: snake[0] === index
        }"
      ></div>

      <div v-if="gameOver" class="overlay">
        <h2>GAME OVER</h2>
        <button @click="resetGame">Restart</button>
      </div>
    </div>

    <div class="controls">
      <button @click="togglePause">{{ isPaused ? 'Play' : 'Pause' }}</button>
      <button @click="resetGame">Restart</button>
    </div>

    <p class="hint">Use Arrow Keys to Move</p>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue';

// Game Constants
const GRID_SIZE = 20;
const INITIAL_SPEED = 150;

// Reactive State
const snake = ref([42, 41, 40]); // Indices of snake segments
const foodIndex = ref(-1);
const direction = ref('RIGHT');
const nextDirection = ref('RIGHT');
const score = ref(0);
const highScore = ref(localStorage.getItem('snake-high-score') || 0);
const isPaused = ref(false);
const gameOver = ref(false);
const gridCount = GRID_SIZE * GRID_SIZE;

let gameInterval = null;

// Styles for Responsive Grid
const boardStyle = computed(() => ({
  gridTemplateColumns: `repeat(${GRID_SIZE}, 1fr)`,
  gridTemplateRows: `repeat(${GRID_SIZE}, 1fr)`
}));

const isSnake = (index) => snake.value.includes(index);

// Game Logic
const spawnFood = () => {
  let newIndex;
  do {
    newIndex = Math.floor(Math.random() * gridCount);
  } while (snake.value.includes(newIndex));
  foodIndex.value = newIndex;
};

const moveSnake = () => {
  if (isPaused.value || gameOver.value) return;

  direction.value = nextDirection.value;
  const head = snake.value[0];
  let row = Math.floor(head / GRID_SIZE);
  let col = head % GRID_SIZE;

  if (direction.value === 'UP') row--;
  if (direction.value === 'DOWN') row++;
  if (direction.value === 'LEFT') col--;
  if (direction.value === 'RIGHT') col++;

  // Wall Collision
  if (row < 0 || row >= GRID_SIZE || col < 0 || col >= GRID_SIZE) {
    return endGame();
  }

  const newHead = row * GRID_SIZE + col;

  // Self Collision
  if (snake.value.includes(newHead)) return endGame();

  snake.value.unshift(newHead);

  // Fruit Eating & Growth
  if (newHead === foodIndex.value) {
    score.value++;
    if (score.value > highScore.value) {
      highScore.value = score.value;
      localStorage.setItem('snake-high-score', score.value);
    }
    spawnFood();
  } else {
    snake.value.pop();
  }
};

const endGame = () => {
  gameOver.value = true;
  clearInterval(gameInterval);
};

const togglePause = () => {
  isPaused.value = !isPaused.value;
};

const resetGame = () => {
  snake.value = [42, 41, 40];
  direction.value = 'RIGHT';
  nextDirection.value = 'RIGHT';
  score.value = 0;
  gameOver.value = false;
  isPaused.value = false;
  spawnFood();
  clearInterval(gameInterval);
  gameInterval = setInterval(moveSnake, INITIAL_SPEED);
};

const handleKeydown = (e) => {
  const keys = {
    ArrowUp: 'UP', ArrowDown: 'DOWN', ArrowLeft: 'LEFT', ArrowRight: 'RIGHT'
  };
  const move = keys[e.key];
  if (!move) return;

  // Prevent 180-degree turns
  const opposites = { UP: 'DOWN', DOWN: 'UP', LEFT: 'RIGHT', RIGHT: 'LEFT' };
  if (move !== opposites[direction.value]) {
    nextDirection.value = move;
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
  resetGame();
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
  clearInterval(gameInterval);
});
</script>

<style scoped>
.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: 'Courier New', Courier, monospace;
  padding: 20px;
}

.stats {
  display: flex;
  gap: 20px;
  margin-bottom: 10px;
  font-weight: bold;
}

.game-board {
  position: relative;
  display: grid;
  width: 90vw;
  height: 90vw;
  max-width: 400px;
  max-height: 400px;
  background: #2c3e50;
  border: 4px solid #34495e;
}

.cell {
  border: 0.1px solid rgba(255, 255, 255, 0.05);
}

.snake { background: #2ecc71; border-radius: 2px; }
.snake.head { background: #27ae60; }
.food { background: #e74c3c; border-radius: 50%; }

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: white;
}

.controls {
  margin-top: 20px;
  display: flex;
  gap: 10px;
}

button {
  padding: 10px 20px;
  cursor: pointer;
  background: #3498db;
  border: none;
  color: white;
  border-radius: 4px;
}

.hint { font-size: 0.8rem; color: #7f8c8d; margin-top: 10px; }
</style>

