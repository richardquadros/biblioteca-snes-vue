<template>
  <div class="lista-jogos">
    <h3>Jogos Encontrados ({{ jogos.length }})</h3>
    
    <div class="container-cartoes">
      <CartaoJogo 
        v-for="jogo in jogos" 
        :key="jogo.id" 
        :jogo="jogo" 
        
        @cartao-clicado="$emit('jogo-selecionado', jogo)"
      />
    </div>
  </div>
</template>

<script>
// Importa o componente neto
import CartaoJogo from './CartaoJogo.vue';

export default {
  name: 'ListaJogos',
  components: {
    CartaoJogo,
  },
  props: {
    // A lista de jogos é a prop (propriedade) recebida do App.vue
    jogos: {
      type: Array,
      required: true,
    },
  },
  
  // Define o evento que este componente pode emitir
  emits: ['jogo-selecionado'], // Nome do evento 
};
</script>

<style scoped>
.lista-jogos {
  border: 1px solid #ccc;
  padding: 15px;
  border-radius: 5px;
}
.container-cartoes {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
}
</style>