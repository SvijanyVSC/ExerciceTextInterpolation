<template>
    <div class="flex flex-col items-center my-8">
        <h1 class="text-3xl font-bold text-primary mb-6 text-center">
            Ϟ🔴 ⚈ ․̫ ⚈ 🔴 Pokémon Aléatoire
        </h1>

        <!-- Pokémon aléatoire -->
        <div v-if="pokemon" class="flex flex-col items-center bg-white shadow-lg rounded-xl p-6 w-64">
            <img :src="pokemon.sprites.front_default" :alt="pokemon.name" class="w-32 h-32" />
            <h2 class="text-xl font-bold capitalize">{{ pokemon.name }}</h2>
            <p class="text-gray-500">N° {{ pokemon.id }}</p>
        </div>

        <button @click="fetchRandom" class="mt-4 px-6 py-2 bg-primary text-white rounded-full font-bold">
            🎲 Nouveau Pokémon
        </button>

        <!-- Météo -->
        <div v-if="meteo" class="mt-8 text-center">
            <p class="text-lg font-bold">🌤 Météo Toulouse</p>
            <p>{{ meteo.current_condition.condition }}</p>
            <p>{{ meteo.current_condition.tmp }}°C</p>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const pokemon = ref(null)
const meteo = ref(null)

const fetchRandom = async () => {
    const id = Math.floor(Math.random() * 898) + 1
    const response = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`)
    pokemon.value = await response.json()
}

onMounted(async () => {
    // Pokémon aléatoire
    await fetchRandom()

    // Météo
    const response = await fetch('https://prevision-meteo.ch/services/json/toulouse')
    meteo.value = await response.json()
})
</script>