<template>
  <div style="max-width: 600px; margin: 0 auto; padding: 1.5rem;">


    <p v-if="showTitre1" :class="['titre1', classDynamique]">
      Hello World (class dynamique)
    </p>

 
    <input v-model="input1" type="text" placeholder="Tapez hello ou world..." />


    <p :style="{ backgroundColor: input2 }" class="titre2">
      Hello World (couleur dynamique)
    </p>


    <input v-model="input2" type="text" placeholder="Tapez une couleur (red, aqua...)" />


    <button @click="showTitre1 = !showTitre1">
      {{ showTitre1 ? 'Masquer' : 'Afficher' }} 1er Titre
    </button>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const input1 = ref('')
const input2 = ref('')
const showTitre1 = ref(true)

const classDynamique = computed(() => {
  if (input1.value === 'hello') return 'maClasseHello'
  if (input1.value === 'world') return 'maClasseWorld'
  return ''
})
</script>

<style scoped>
.titre1 { padding: 10px; }
.titre2 { padding: 10px; }

.maClasseHello {
  background-color: steelblue;
  color: white;
  font-weight: bold;
  font-style: italic;
}
.maClasseWorld {
  background-color: mediumpurple;
  color: white;
  font-weight: bold;
  text-transform: uppercase;
}
</style>