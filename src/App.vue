<script setup>
import { ref, computed } from 'vue'
import ProductCard from './components/ProductCard.vue'
import fone from './imagem/fone.svg'
import mouse from './imagem/mouse.svg'
import teclado from './imagem/teclado.svg'
import mochila from './imagem/mochila.svg'

const produtos = [
  { id: 1, nome: 'Fone de Ouvido', preco: 299.9, imagem: fone },
  { id: 2, nome: 'Mouse', preco: 89.9, imagem: mouse },
  { id: 3, nome: 'Teclado', preco: 149.9, imagem: teclado },
  { id: 4, nome: 'Mochila', preco: 99.9, imagem: mochila }
]

const busca = ref('')
const carrinho = ref(0)


const produtosFiltrados = computed(() => {
  return produtos.filter((p) =>
    p.nome.toLowerCase().includes(busca.value.toLowerCase())
  )
})

function adicionar() {
  carrinho.value++
}
</script>

<template>
  <header>
    <h1>Catálogo de Produtos</h1>
    <p>Itens no carrinho: {{ carrinho }}</p>
  </header>

  <main>
    <input v-model="busca" type="text" placeholder="Buscar produto..." />

    <div class="lista">
      <ProductCard
        v-for="p in produtosFiltrados"
        :key="p.id"
        :nome="p.nome"
        :preco="p.preco"
        :imagem="p.imagem"
        @adicionar="adicionar"
      />
    </div>
  </main>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f0fdf4;
}

header {
  background: #16a34a;
  color: white;
  padding: 16px;
  text-align: center;
}

header h1,
header p {
  margin: 4px 0;
}

main {
  max-width: 900px;
  margin: 0 auto;
  padding: 16px;
}

main input {
  width: 100%;
  padding: 10px;
  margin-bottom: 16px;
  box-sizing: border-box;
  font-size: 16px;
  border: 2px solid #86efac;
  border-radius: 4px;
}

.lista {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}
</style>