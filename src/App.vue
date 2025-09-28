<script setup>
import { ref } from 'vue';
import Question from './components/Question.vue'

const player_ans = ref('');
function onInput(e) {
  player_ans.value = e.target.value
}
</script>

<template>
  <h1>Calculator Game</h1>
  <div id="question">
    <Question />
  </div>

  <div id="answer">
    <input type="number" id="player_ans" v-model="player_ans" placeholder="answer">
    <button>OK</button>
    <p>{{ player_ans  }}</p>
  </div>
</template>

<style scoped></style>
