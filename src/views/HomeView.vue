<template>
  <div class="home">
   <Computed/>
  </div>
</template>

<script>
// @ is an alias to /src
import Computed from './Computed.vue';

export default {
  name: 'HomeView',
  components: {
   Computed
  }
}
</script>
