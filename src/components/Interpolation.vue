<template>
  <div>
    <h1>EXERCICE TEXT INTERPOLATION</h1>
    <p>Titre : {{ unLivre }}</p>
    <p>Disponible : {{ isOnline }}</p>
    <p>Quantité : {{ unNombre }}</p>
    <p>Du texte : {{ unTableau[0] }}</p>
    <p>Afficher tableau (name): {{ unObjet.name }}</p>
    <p>Afficher tableau ['name'] : {{ unObjet['name'] }}</p>
    <p>Afficher tableau (tel): {{ unObjet.tel }}</p>
    <button @click="fonctionTest">
    {{ count }}
  </button>
  
  <p>Afficher tableau (tel): {{ taskList() }}</p>

 

    

  </div>
</template>

<script setup lang='js'>
import { ref } from 'vue';
const unLivre = ref('Les mémoires de Steven Seagal');
const isOnline = true;
const unNombre = ref(8888);
const unTableau =  ref([{ message: 'Foo' }, { message: 'Bar' }])
const unObjet = ref({
name: 'COOL',
  tel: '060503030'
})

const count = ref(0)
function fonctionTest() {
  count.value++
}

function taskList() {
  if (Math.random()> 0.5) {
    return "Le livre de Boba Fett";
  } else {
    return "Le livre de la jungle";
  }
}
 

</script>

<style scoped lang="css"></style>