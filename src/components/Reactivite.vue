<template>

<div class="container">
  <h1 class="bg-base-100 border-base-300 text-base-content">TP : Réactivité</h1>

  <button @click="nombreMystere += 1" class="btn btn-error">+1</button>
  <button @click="nombreMystere += 5" class="btn btn-success">+5</button>

  <p> Le nombre : {{ nombreMystere }} </p>
  <p>
    <span v-if="nombreMystere < 7">Essaie Encore !</span>
    <span v-else-if="nombreMystere === 7">{{ nombreMystere }}</span>
    <span v-else>Tu as dépassé le Nb Mystère</span>
  </p>
</div>
</template>

<script setup lang='js'>

import { ref, watch } from 'vue';

const nombreMystere = ref(0);

watch(nombreMystere, (newValue) => {
  if (newValue > 30) {

    setTimeout(() => {
      nombreMystere.value = 0;
    }, 3000); 
  }
});
</script>