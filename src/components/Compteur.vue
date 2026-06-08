<template>
    
    <div>
<button @click="count++" class="btn btn-success"> + </button>
  <p>Compteur : {{ count }}</p>

        
<button @click="count--" class="btn btn-error"> - </button>
    </div>

</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>