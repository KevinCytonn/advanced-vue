<template>
    <div>
        {{ name }}
    </div>
</template>
<script>
import {ref} from 'vue'
export default {
setup() {
    const name=ref("kevin")





    setTimeout(()=>{
   name.value = 'kevin Mkuu'
    },2000)
    
    return {
        name
    }
    
}

}

</script>