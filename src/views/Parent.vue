<template>
  <div>
      <h2>Parent component</h2>
  <button @click="showChild= !showChild">Toggle Child</button>
  <Child v-if="showChild"/>
  </div>
</template>
<script>

import Child from '../components/Child.vue'

export default {

    components:{
 Child
},
data(){
return {
    showChild:true
}
},
    beforeCreate(){
        console.log('Parent before create')
    },
    created (){
        console.log('Parent after creation')
    },
    beforeMount(){
        console.log('Parent before mount')
    },
    mounted(){
        console.log('Parent mounted')
    },
    beforeUpdate(){
        console.log('Parent before update')
    },
    updated(){
        console.log('Parent after update')
    },
    beforeUnmount() {
        console.log('Parent before unmount')
    },
    unmounted() {
        console.log('Parent unmounted')
    },
}
</script>