<template>
    <h2>Child component</h2>
</template>
<script>
export default {
    beforeCreate(){
        console.log('child before create')
    },
    created (){
        console.log('child after creation')
    },
    beforeMount(){
        console.log('Child before mount')
    },
    mounted(){
        console.log('child mounted')
    },
    beforeUpdate(){
        console.log('child before update')
    },
    updated(){
        console.log('child after update')
    },
    beforeUnmount() {
        console.log('child before unmount')
    },
    unmounted() {
        console.log('child unmounted')
    },
}
</script>