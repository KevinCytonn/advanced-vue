<template>
  <div id="app">
    <Computed/>
    <watchers/>
    <Parent/>
  </div>
</template>

<script>
import Computed from './Computed.vue';
import Watchers from './Watchers.vue';
import Parent from './Parent.vue';

export default {
  name: 'App',
  components: {
    Computed,
    Watchers,
    Parent
    
  },
  data(){
    return{
      showPopUp:false
    }
  },
 
}
  


</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
