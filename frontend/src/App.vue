<script setup>
import { RouterView } from 'vue-router'
import Header from './components/Header.vue';
</script>

<template>
 
 <Header />
  
 <main class="">
  <div class="ddd">

    <div class="container">
      <RouterView />
    </div>
  </div>
    
  </main>


</template>

<style scoped>

.container {
  width: 90%;
  justify-self: center;
 
  
}
.ddd{
  background: linear-gradient(to bottom, #5b0050, #a3007d);
  margin: 0rem 1rem;
  border-radius: 2rem;
  padding: 1rem 0rem;
}
</style>
