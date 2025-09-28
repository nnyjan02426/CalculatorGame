<script setup>
import { ref } from 'vue';
import Question from './components/Question.vue'

const player_ans = ref('');
const correct_ans = ref('');
const result = ref();

function onInput(e) { player_ans.value = e.target.value }
function submitAns() {
  result.value = (player_ans.value == correct_ans.value);
  player_ans.value = ''
}
</script>

<template>
  <h1>Calculator Game</h1>
  <div id="question">
    <Question @answer="(ans) => correct_ans = ans"/>
    <!-- <Question /> -->
  </div>

  <div id="answer">
    <input type="number" id="player_ans" v-model="player_ans" placeholder="answer">
    <button @click="submitAns">OK</button>
    <p>{{ correct_ans }}</p>
    <p>{{ result }}</p>
  </div>
</template>

<style scoped></style>
