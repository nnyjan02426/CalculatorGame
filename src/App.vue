<script setup>
import { ref } from 'vue';
import Question from './components/Question.vue'

const player_ans = ref(Number);
const correct_ans = ref(Number);
const score = ref(0);

const question_id = ref(1);
const isCorrect = ref();
const showResult = ref(false);
const showScore = ref(false);

function onInput(e) { player_ans.value = e.target.value }
function getResult() {
  isCorrect.value = (player_ans.value == correct_ans.value);
  score.value += (isCorrect.value) * 10;
  player_ans.value = null;
  showResult.value = true
}
function nextQuestion() {
  if(question_id.value == 10) {
    showScore.value = true;
    return;
  }
  question_id.value++;
  showResult.value = false;
}

function newGame() {
  question_id.value = 1;
  score.value = 0;
  showScore.value = false;
}
</script>

<template>
  <h1>Calculator Game</h1>
  <div id="score" v-if="showScore">
    <p>Congratulations! You've finished the game!</p>
    <p>Score: {{ score }} points</p>
    <button @click="newGame">New Game?</button>
  </div>
  <div v-else>
    <p>Question {{ question_id }}: </p>
    <Question :id="question_id" @answer="(ans) => correct_ans = ans"/>

    <div id="answer">
      <input type="number" id="player_ans" v-model="player_ans" placeholder="answer">
      <button v-if="!showResult" @click="getResult">OK</button>
      <button v-else @click="nextQuestion">Next</button>
    </div>

    <div id="result" v-if="showResult">
      <p v-if="isCorrect">Your answer is correct!</p>
      <p v-else>You've answered wrong, the correct result is {{ correct_ans }}</p>
    </div>
    <p v-else>Click on the button to check your answer</p>
  </div>

</template>

<style scoped></style>

