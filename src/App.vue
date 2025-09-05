<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link> |
      <!-- <router-link to='/watchers'>Watchers</router-link>
       <router-link to='/lifecycle'>lifecycle</router-link>
           <router-link to='/states'>states</router-link> -->
    </nav>
    <router-view/>
  </div>
</template>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}
nav a {
  font-weight: bold;
  color: #2c3e50;
  margin: 0 10px; /* space left and right */
}


nav a.router-link-exact-active {
  color: #42b983;
}
</style>
