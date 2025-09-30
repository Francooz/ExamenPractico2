<template>
  <div id="app">
    <h1> Venta de Charamuscas </h1>
    <div class="container">
      <h2>Sabores Disponibles</h2>
      <ul>
        <li v-for="sabor in sabores" :key="sabor.id">
          {{ sabor.nombre }} - ${{ sabor.precio }}
        </li>
      </ul>
      <div class="total">
        <p>Total de sabores: {{ sabores.length }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      sabores: [
        { id: 1, nombre: 'Fresa', precio: 0.50 },
        { id: 2, nombre: 'Piña', precio: 0.50 },
        { id: 3, nombre: 'Tamarindo', precio: 0.50 },
        { id: 4, nombre: 'Horchata', precio: 0.75 }
      ]
    }
  }
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  text-align: center;
  padding: 20px;
}

h1 {
  color: #42b983;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  background: #f0f0f0;
  padding: 20px;
  border-radius: 10px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  background: white;
  margin: 10px 0;
  padding: 15px;
  border-radius: 5px;
}

.total {
  margin-top: 20px;
  font-weight: bold;
  color: #42b983;
}
</style>