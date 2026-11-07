# Catálogo de Produtos com Carrinho

## Objetivo

Aplicação em Vue.js 3 que exibe produtos, permite buscar pelo nome e atualiza o contador do carrinho sem recarregar a página.

## Tecnologias

- Vue.js 3
- Vite
- HTML e CSS
- JavaScript

## Funcionalidades

- Card de produto (`ProductCard.vue`) que recebe nome, preço e imagem por props
- Botão "Adicionar ao Carrinho" que emite um evento para o componente pai
- Contador de itens do carrinho atualizado na hora
- Campo de busca com `v-model` e lista filtrada com `computed`
- Layout responsivo com CSS Grid
