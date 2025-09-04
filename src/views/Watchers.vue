<template>
   <div>
     <h2>Volume tracker</h2>
     <p>{{ volume }}</p>
    <div class="">
        <button @click="volume+=2">Increase</button>
        <button @click="volume-=2">decrease</button>
    </div>
   </div>
</template>
<script>
export default{

    data(){
       return {
volume:0
       } 
    },
    watch:{
        volume(newValue,oldValue){
            if(newValue > oldValue && newValue ===16){
                alert('Higher volume may damage your ears')
            }
        }
    }
}</script>