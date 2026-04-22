<!-- MatchThree.vue -->
<template>
  <div class="match-game">
    <div class="score">Score: {{ score }}</div>
    <div class="grid">
      <div v-for="(cell, i) in board" :key="i" class="cell"
           @click="handleSelect(i)" :class="{ selected: selected === i }">
        {{ cell }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
const fruits = ['🍎', '🍌', '🍇', '🍊', '🥝'];
const board = ref([]);
const score = ref(0);
const selected = ref(null);

const initBoard = () => {
  board.value = Array.from({ length: 36 }, () => fruits[Math.floor(Math.random() * fruits.length)]);
};

const handleSelect = (i) => {
  if (selected.value === null) {
    selected.value = i;
  } else {
    // Basic Swap Logic
    const temp = board.value[i];
    board.value[i] = board.value[selected.value];
    board.value[selected.value] = temp;
    checkMatches();
    selected.value = null;
  }
};

const checkMatches = () => {
  // Logic to find 3 in a row
  // This is a simplified placeholder for the matching algorithm
  score.value += 10;
};

onMounted(initBoard);
</script>

<style scoped>
.grid { display: grid; grid-template-columns: repeat(6, 1fr); gap: 5px; width: 300px; margin: 0 auto; }
.cell { width: 45px; height: 45px; border: 1px solid #ccc; display: flex; align-items: center; justify-content: center; font-size: 24px; cursor: pointer; }
.selected { background: #ffff99; }
</style>
