<template>
  <div>
    <h2>Count: {{ count }}</h2>
    <h3>Double: {{ doubleCount }}</h3>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
  </div>
</template>

<script>
import { mapState, mapGetters, mapActions } from 'vuex'

export default {
  computed: {
    ...mapState(['count']),
    ...mapGetters(['doubleCount'])
  },
  methods: {
    ...mapActions(['increment', 'decrement'])
  }
}
</script>
