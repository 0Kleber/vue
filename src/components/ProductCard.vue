<script setup>

defineProps({
  nome: String,
  preco: Number,
  imagem: String
})


const emit = defineEmits(['adicionar'])
</script>

<template>
  <div class="card">
    <img :src="imagem" :alt="nome" />
    <h3>{{ nome }}</h3>
    <p>R$ {{ preco.toFixed(2) }}</p>
    <button @click="emit('adicionar')">Adicionar ao Carrinho</button>
  </div>
</template>

<style scoped>
.card {
  background: white;
  border: 1px solid #bbf7d0;
  border-radius: 8px;
  padding: 12px;
  text-align: center;
}

.card img {
  width: 100%;
}

.card p {
  color: #15803d;
  font-weight: bold;
}

.card button {
  width: 100%;
  padding: 10px;
  background: #16a34a;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>