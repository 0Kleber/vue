<script setup>
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import ProductCard from '../components/ProductCard.vue'
import fone from '../imagem/fone.svg'
import mouse from '../imagem/mouse.svg'
import teclado from '../imagem/teclado.svg'
import mochila from '../imagem/mochila.svg'

const router = useRouter()
const usuario = localStorage.getItem('usuario') || 'Usuário'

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

function sair() {
  localStorage.removeItem('usuario')
  router.push('/login')
}
</script>

<template>
  <header>
    <h1>Catálogo de Produtos</h1>
    <p>Bem-vindo, {{ usuario }}!</p>
    <p>Itens no carrinho: {{ carrinho }}</p>
    <button class="btn-sair" @click="sair">Sair</button>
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

<style scoped>
header {
  background: #16a34a;
  color: white;
  padding: 16px;
  text-align: center;
  position: relative;
}

header h1,
header p {
  margin: 4px 0;
}

.btn-sair {
  position: absolute;
  top: 16px;
  right: 16px;
  padding: 8px 16px;
  background: white;
  color: #16a34a;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
}

.btn-sair:hover {
  background: #f0fdf4;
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
