<template>
    <form @submit.prevent="createPost">
        <div class="">
            <label for="userId">Post User Id</label>
            <input type="text" id="userId" v-model="formData.userId">
        </div>
        <div class="">
            <label for="title">Title</label>
            <input type="text" id="title" v-model="formData.title">
        </div>
        <div class="">
            <label for="body">body</label>
            <input type="text" id="body" v-model="formData.body">
        </div>
        <button>Create Post</button>
    </form>
</template>
<script>
import axios from 'axios';

export default {

    data(){
        return{
            formData:{
                userId:'',
                title:'',
                body:''
            }
        }
    },
    methods:{
        createPost (){
            axios.post('https://jsonplaceholder.typicode.com/posts',this.formData)
            .then((response)=>{
                console.log(response)
            }).catch((err)=>{
                console.log(err)
            })
  
        }
    }
}
</script>