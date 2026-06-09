<template>
    <div class="container mx-auto p-4 md:p-8 bg-base-200 rounded-box shadow-xl">
        <h3 class="text-2xl font-bold text-center mb-6">Dynamic Styling (Style + Class)</h3>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 justify-items-center">
            <div class="col-span-1">
                <div class="card bg-base-100 shadow-xl cursor-pointer transition-all duration-300 transform hover:scale-105"
                    @click="selectionCard(1)" v-bind:style="{backgroundColor: selectCard1===true ? 'red':'aqua' }">
                    <div class="card-body">
                        <h5 class="card-title">Carte 1</h5>
                    </div>
                </div>
            </div>
            <div class="col-span-1">
                <div class="card bg-base-100 shadow-xl cursor-pointer transition-all duration-300 transform hover:scale-105"
                    @click="selectionCard(2)" :style="{backgroundColor: selectCard2 ? 'green':'violet' }">
                    <div class="card-body">
                        <h5 class="card-title">Carte 2</h5>
                    </div>
                </div>
            </div>

    <div class="container mx-auto p-4 md:p-8 bg-base-200 rounded-box shadow-xl">
        <h3 class="text-2xl font-bold text-center mb-6">Dynamic Styling (class)</h3>


            <div class="col-span-1">
                <div class="card shadow-xl cursor-pointer transition-all duration-300 transform hover:scale-105"
                    @click="selectionCard(1)" v-bind:class="{ class1: selectCard1 }">
                    <div class="card-body">
                        <h5 class="card-title">Card title</h5>
                    </div>
                </div>
            </div>
            <div class="col-span-1">
                <div class="card shadow-xl cursor-pointer transition-all duration-300 transform hover:scale-105"
                    @click="selectionCard(2)" v-bind:class="{ class2: selectCard2 }">
                    <div class="card-body">
                        <h5 class="card-title">Card title</h5>
                    </div>
                </div>
            </div>

        </div>
    </div>

        </div>
 
</template>

<script setup lang='js'>
import { ref } from 'vue'

const selectCard1 = ref(false);
const selectCard2 = ref(false);


function selectionCard(uneCard) {
    if (uneCard === 1) {
        selectCard1.value = !selectCard1.value;
    }
    if (uneCard === 2) {
        selectCard2.value = !selectCard2.value;
    }

}

</script>

<style scoped lang="css">
.class1 {
  background-color: mediumslateblue;
  font-style: italic;
}

.class2 {
  background-color: chartreuse;
  font-size: large;
}
</style>