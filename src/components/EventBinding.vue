<template>
  <div>
    <p class="mb-2">Afficher le texte :</p>
    <input
      v-on:input="capterInput($event)"
      type="text"
      class="input input-bordered w-full"
      placeholder="Tapez ici"
    />
    <p class="mt-3 text-lg font-semibold">
      Chaîne captée : <span class="text-primary">{{ uneString }}</span>
    </p>
  </div>

  <hr class="my-4" />

  <div class="col-span-1 md:col-span-2">
    <input
      v-on:input="otherCapterInput($event)"
      type="text"
      class="input input-bordered w-full"
      placeholder="Tapez ici"
    />
    <p class="mb-2 mt-3">Capter l'événement de clic :</p>
    <button v-on:click.prevent="confirmer" class="btn btn-outline-primary w-full">
      Confirmer
    </button>
    <p class="mt-3 text-lg font-semibold">
      Chaîne confirmée : <span class="text-primary">{{ deuxStringConfirmee }}</span>
    </p>
  </div>

</template>

<script setup>
import { ref } from 'vue';

const uneString = ref('Hello');
const deuxString = ref('');
const deuxStringConfirmee = ref('');
const keyValue = ref('');

function capterInput(event) {
  uneString.value = event.target.value;
}

function otherCapterInput(event) {
  deuxString.value = event.target.value;
}

function confirmer() {
  deuxStringConfirmee.value = deuxString.value;
}

function getKey(event) {
  keyValue.value = event.key;
}
</script>