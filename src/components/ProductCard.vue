<script setup>
  const props = defineProps({
    produto:{
      type: Object,
      required: true,
    },
  });
</script>

<template>
  <div class="product-card">
    <img :src="produto.imagem" :alt="produto.descricao" width="100%" height="180px">
    <h3>{{ produto.nome }}</h3>
    <p>{{ produto.descricao }}</p>
    <span>R${{produto.preco}}</span>
  </div>
</template>
<style scoped>
    .product-card {
      border: solid 1px white;
      padding: 1rem;
      border-radius: 8px;
      text-align: center;
    }

    .product-card h3{
      color: white;
      font-weight: 600;
    }

    .product-card span{
      color: green;
    }


</style>