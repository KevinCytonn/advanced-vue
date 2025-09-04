<template>
  <div>
    <input v-model="search" placeholder="Search user..." />
    <ul>
      <li v-for="user in filteredUsers" :key="user">{{ user }}</li>
    </ul>
     <h2>Count: {{ count }}</h2>
  </div>
</template>



<script>
import { mapState } from 'vuex/dist/vuex.common.js';
export default {
  data() {
    return {
      search: '',
      users: ['Kevin', 'John', 'Mary', 'Gakio', 'Sophia','Mike','James','Erick']
    }
  },
  computed: {
    filteredUsers() {
      return this.users.filter(user =>
        user.toLowerCase().includes(this.search.toLowerCase())
      )
    },
    ...mapState(['count'])
   
  },
  
}
</script>
<style>
ul {
    list-style: none;
}
</style>
