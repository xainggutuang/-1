<template>
  <div id="app">
    <MovieWorld />
  </div>
</template>

<script>
import MovieWorld from './components/MovieWorld.vue'

export default {
  components: {
    MovieWorld
  }
}
</script>

<style scoped>
#app {
  @apply min-h-screen bg-primary text-white;
}
</style>