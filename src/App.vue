<script setup>
// import HelloWorld from './components/HelloWorld.vue';
// import Welcome from './components/Welcome.vue';
// import ExerciceTextInterpolation from './views/exercices/ExerciceTextInterpolation.vue';
import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';
import Interpolation from './components/Interpolation.vue';
import Databinding from './components/Databinding.vue';
import Compteur from './components/Compteur.vue';
import EventBinding from './components/EventBinding.vue';
import Reactivite from './components/Reactivite.vue';
import Style from './components/Style.vue';
import DynamicStyle from './components/DynamicStyle.vue';
import WatchList from './components/WatchList.vue';
import VueJs from './components/VueJs.vue';
import LifeCycle from './components/LifeCycle.vue';
import lesAmis from './components/lesAmis.vue';
</script>

<template>
  <div class="min-h-screen flex flex-col bg-base-200 text-base-content">
        <AppHeader />
    <!-- Conteneur principal du contenu, centré et responsive -->
    <main class="flex-1 w-full max-w-7xl mx-auto p-4 md:p-8">
      <!-- Ici on aura la router view -->
      <router-view></router-view>
      <!-- <RouterView></RouterView> -->
          <lesAmis />
    </main>
    <!-- Footer en bas de la page -->
    <AppFooter />
  </div>
</template>
