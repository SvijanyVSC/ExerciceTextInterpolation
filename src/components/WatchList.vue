<template>
    <div style="max-width: 600px; margin: 0 auto; padding: 1.5rem;">  
    <h1> WatchList 🎬 (Films à voir) Mode: Composition</h1>

    <input  v-model="nomFilm" type="text" placeholder="Nouvelle tâche..." class="champ-saisie">
     <br>
    <button @click="ajoutTitre" class="btn btn-primary">Ajouter à votre liste</button>
  
   <h2 v-if="mesFilms.length !== 0"> Votre Film est : {{ mesFilms }}</h2>
   <p v-else>Pas encore de film à votre liste ? Veuillez en Ajouter un !</p> 
   </div>  
</template>

<script setup lang="js">
import { ref } from 'vue'

const mesFilms = ref([])
const nomFilm = ref('');

function ajoutTitre() {
    if (nomFilm.value.trim() === '') return  
  mesFilms.value.push(nomFilm.value.trim())
  nomFilm.value = ''
}
</script>

