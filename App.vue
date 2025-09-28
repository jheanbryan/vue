<script setup>
import axios from 'axios'
import { ref, reactive } from 'vue'

const nome = ref("")
const preco = ref("")

const state = reactive({
  produtos: [],
  msgErroAPI: ""
})

function carregarDadosAPI() {
  axios.get('http://localhost:3000/produtos')
    .then((resposta) => {
      state.msgErroAPI = ""
      state.produtos = resposta.data
    })
    .catch((erro) => {
      state.msgErroAPI = "Erro ao listar produtos da API!"
      console.log(erro)
    })
}

function adicionarNaApi() {
  const novoProduto = {
    nome: nome.value,
    preco: Number(preco.value)
  }

  axios.post('http://localhost:3000/produto', novoProduto)
    .then((resposta) => {
      state.msgErroAPI = ""
      state.produtos.push(resposta.data) 
      nome.value = ""
      preco.value = '';
    })
    .catch((erro) => {
      state.msgErroAPI = "Erro ao adicionar produto na API!"
      console.log(erro)
    })
}
</script>

<template>
  <div>
    <input v-model="nome" placeholder="Digite o nome do produto" />
    <input v-model="preco" placeholder="Digite o preço do produto" type="number" />

    <button @click="adicionarNaApi">
      Adicionar Produto
    </button>


    <button @click="carregarDadosAPI">
      Carregar Dados da API
    </button>
  </div>

  <ul v-if="state.produtos.length > 0">
    <li v-for="produto in state.produtos" :key="produto.id">
      {{ produto.nome }} - R$ {{ produto.preco }}
    </li>
  </ul>

  <p>{{ state.msgErroAPI }}</p>
</template>

<style scoped>
div {
  display: flex;
  flex-direction: column;
  max-width: 200px;
  justify-content: center;
  width: 100%;
  margin: auto;
}

h1 {
  color: red;
}
</style>
