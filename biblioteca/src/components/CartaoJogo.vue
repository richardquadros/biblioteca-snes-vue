<template>
  <div class="cartao-jogo" @click="emitirClique">
    <img 
      :src="jogo.link" 
      :alt="jogo.titulo" 
      class="imagem-jogo"
    >
    <div class="conteudo-cartao">
      <p class="titulo"><strong>{{ jogo.titulo }}</strong></p>
      <p class="ano">Ano: {{ jogo.ano }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CartaoJogo',
  props: {
    // A prop 'jogo' é um objeto (item individual da lista)
    jogo: {
      type: Object,
      required: true,
    },
  },
  methods: {
    emitirClique() {
      // $emit: Emite um evento 'cartao-clicado' para o componente pai (ListaJogos), 
      // passando o objeto 'jogo' como argumento.
      this.$emit('cartao-clicado', this.jogo);
    }
  },
  // Define o evento que o componente pode emitir
  emits: ['cartao-clicado'], // Nome do evento 
};
</script>

<style scoped>
.cartao-jogo {
  width: 200px;
  border: 1px solid #3b4cca;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;
}
.cartao-jogo:hover {
  transform: translateY(-5px);
  box-shadow: 2px 5px 10px rgba(0, 0, 0, 0.2);
}
.imagem-jogo {
  width: 100%;
  height: auto;
  display: block;
}
.conteudo-cartao {
  padding: 10px;
  text-align: center;
}
.titulo {
  margin: 0;
  font-size: 1.1em;
  color: #cc0000;
}
.ano {
  font-size: 0.9em;
  color: #666;
  margin-top: 5px;
}
</style>