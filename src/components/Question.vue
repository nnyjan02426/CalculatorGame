<script setup>
import { ref } from 'vue';

const value1 = ref('3');
const value2 = ref('1');
const operators = ['+', '-', '*', '/']
var op_id = 1;
</script>

<template>
  <p>{{ value1 }} {{ operators[op_id] }} {{ value2 }}</p>
</template>
