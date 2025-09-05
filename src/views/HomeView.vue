<template>
  <div class="home">
   <PostList/>
   <CreatePost/>
   <DemoOne/>
  </div>
</template>

<script>
// @ is an alias to /src
// import Computed from './Computed.vue';
import PostList from '../components/PostList.vue';
import CreatePost from '../components/CreatePost.vue';
import DemoOne from '../components/DemoOne.vue';

export default {
  name: 'HomeView',
  components: {
   
   PostList,
   CreatePost,
   DemoOne

  }
}
</script>
