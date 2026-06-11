<template>
    <div class="card w-full max-w-lg shadow-xl">
        <h1 class="card-title text-base-content">TP : Exercice PROPS </h1>
        <h3>{{ ami.name }}</h3>
            <p>Téléphone: {{ ami.phone }}</p>
            <p>Email: {{ ami.email }}</p>
            <span v-if="ami.premium">⭐ Premium</span>
    </div>

</template>

<script setup lang='js'>
import { defineProps } from 'vue'

// const props = defineProps(['id', 'name', 'phone', 'email', "premium"]);

const props = defineProps({
    ami: {
        type: Object,
    required: true
    },
    id: {
        type: String,
        required: true,
        },
    name: {
        type: String,
        required: true,
    },
    phone: {
        type: String,
        required: true
    },
    email: {
        type: String,
        required: true
    },
    premium: {
        type: Boolean,
        required: true
    }
});
</script>