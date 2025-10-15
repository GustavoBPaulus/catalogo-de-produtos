<script setup>
  import ProductCard from './components/ProductCard.vue';
  import { ref } from 'vue';

  //dados de exemplo
  const produtos = ref(
      [{
        id: 1,
        nome: 'Pizza Calabresa',
        descricao: 'Pizza com calabresa, cebola e azeitonas.',
        preco: 29.99,
        imagem: 'https://www.sabornamesa.com.br/media/k2/items/cache/513d7a0ab11e38f7bd117d760146fed3_XL.jpg',
      },
        {
          id: 2,
          nome: 'Pizza 4 queijos',
          descricao: 'Pizza com mussarela, parmesão, provolone e gorgonzola.',
          preco: 34.99,
          imagem: 'https://www.portalumami.com.br/app/uploads/2021/07/Pizza-4-queijos.jpg',
        },

        {
          id: 3,
          nome: 'pizza margherita',
          descricao: 'Pizza com tomate manjericão e azeite.',
          preco: 32.99,
          imagem: 'https://guiadacozinha.com.br/wp-content/uploads/2007/01/Pizza-marguerita-caseira.webp',
        }

      ]);
  const novoProduto = ref(
      {
        nome: '',
        descricao: '',
        preco: 0,
        imagem: '',
      }
  );
function adicionarProduto(){
  produtos.value.push(
      {
      id: produtos.value.length + 1,
      ...novoProduto.value,
      }
  );
  novoProduto.value = {
    nome: '',
    descricao: '',
    preco: 0,
    imagem: '',
  };

}

</script>

<template>
    <main>
      <h1>Catalogo de Produtos</h1>
      <form @submit.prevent="adicionarProduto">
        <div>
          <label for="nome">Nome: </label>
            <input v-model="novoProduto.nome" id="nome" type="text" placeholder="Nome" required/>

        </div>
        <div>
          <label for="descricao">Descrição: </label>
            <input v-model="novoProduto.descricao" id="descricao" type="text" placeholder="Descrição" required/>
        </div>

        <div>
          <label for="preco">Preço: </label>
            <input v-model="novoProduto.preco" id="preco" type="number" placeholder="Preço" required/>
        </div>

        <div>
          <label for="imagem">Imagem URL: </label>
          <input v-model = "novoProduto.imagem" id="imagem" type="text" placeholder="Imagem" required/>
        </div>
        <button type="submit">Adicionar produto</button>
      </form>

      <section class="product-list">
        <product-card v-for="produto in produtos" :key="produto.id" :produto="produto"/>

      </section>

    </main>

</template>

<style scoped>
.product-list{
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}
  form{
    margin-top: 1rem;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }
  form label{
    display: block;
    margin-bottom: .2rem;
  }
  form input{
    /* padrão */
    box-sizing: border-box;
    padding: .5rem;
    width: 100%;
    /* adicional */
    border: 1px solid;
    border-radius: 4px;
    font-size: 1rem;

  }

  button{
    padding: .5rem 1rem;
    border: none;
    border-radius: 5px;
    max-width: 200px;
    background-color: #007bff;
    color: white;
    margin-left: auto;

  }

</style>
