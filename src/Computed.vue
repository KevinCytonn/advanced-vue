<template>
  <div>
    <input v-model="search" placeholder="Search user..." />
    <ul>
      <li v-for="user in filteredUsers" :key="user">{{ user }}</li>
    </ul>
  </div>
</template>

<script>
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
    }
  }
}
</script>
<style>
ul {
    list-style: none;
}
</style>
