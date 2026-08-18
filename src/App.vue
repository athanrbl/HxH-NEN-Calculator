<script>
import CalculatorPage from './components/CalculatorPage.vue'; 

export default {
  name: 'App',
  components: {
    CalculatorPage
  }
}
</script>

<template>
  <img alt="Vue logo" src="./assets/HAlogo.png">
  <CalculatorPage />
</template>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  background-color: #dadcdd;
  margin-top: 60px;
}
</style>
