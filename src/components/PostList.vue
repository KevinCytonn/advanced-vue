<template>
    <div>
        <button @click="getPosts">Load posts</button>
        <div v-for="post in posts"
:key="post.id">
<h2>{{ post.id }} {{ post.title }}</h2>
<p>{{ post.body }}</p>
<hr>
</div>


    </div>
</template>
<script>
import axios from 'axios'
export default {
    data(){
     return {
           posts:[]
     }
    },
    methods:{
getPosts(){
    axios.get('https://jsonplaceholder.typicode.com/posts')
    .then((response)=>{
        this.posts = response.data
        console.log(response.data)
    }).catch((error)=>{
        console.log(error)
    })
}
    }
}
</script>