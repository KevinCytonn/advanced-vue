<template>
    <div>
        <h2>{{ state.firstName }} {{ state.lastName }}</h2>
    </div>
</template>
<script>
import { reactive,toRefs } from 'vue';
export default {
    setup() {
    
   const state= reactive({
        firstName:'Kevin',
        lastName:'Gakio'
    })
    setTimeout(()=>{
        state.firstName ="James"
        state.lastName="Gakio"
    })

    return toRefs(state)
    
}
}
</script>