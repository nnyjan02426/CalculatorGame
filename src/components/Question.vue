<script setup>
import { ref, computed } from 'vue'

const num1 = ref('3')
const num2 = ref('1')
const op = ['+', '-', '*', '/']
var op_id = 1

function calculate() {
  switch (op_id) {
    case 0:
      return num1.value + num2.value
    case 1:
      return num1.value - num2.value
    case 2:
      return num1.value * num2.value
    default:
      return num1.value / num2.value
  }
}

const emit = defineEmits(['answer']);
emit('answer', calculate());
</script>

<template>
  <p>{{ num1 }} {{ op[op_id] }} {{ num2 }}</p>
</template>
