<template>
  <div>
    <h2>TP DataBinding - Profil User</h2>

    <img :src="image" alt="photo de profil du Dr Mario" />

    <a :href="profilMario.lien">Nom : {{ profilMario.nom }}</a> <br />
    <a :href="profilMario.lien">Âge : {{ profilMario.age }} ans</a> <br />
    <a :href="profilMario.lien">Nombre favori : {{ profilMario.nombreFavori }}</a> <br />
    <a :href="profilMario.lien">Résultat : {{ result() }}</a> <br />
<input
  type="text"
  :value="profilMario.value" 
  id="name"
  name="name"
  required
  minlength="4"
  maxlength="8"
  size="10" />

  </div>
</template>

<script setup>
import { ref } from 'vue'
import image from "../assets/drMario.jpg"

const profilMario = {
  nom: 'Dr Mario',
  age: 45,
  lien: 'https://example.com',
  nombreFavori: 5,
  resultat: 10,
  value: 'Dr.Mario'
}

function result() {
  return profilMario.age + profilMario.resultat
}
</script>

