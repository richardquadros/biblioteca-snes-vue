<template>
  <div id="aplicativo">
    <h1>Biblioteca de Jogos SNES</h1>
    
    <input 
      type="text" 
      v-model="termoBusca" 
      placeholder="Buscar jogo por nome..."
      class="input-busca"
    >
    
    <div class="controles-filtro">
        <label for="filtro-genero">Gênero:</label>
        <select id="filtro-genero" v-model="generoSelecionado">
            <option v-for="genero in gerarGenerosUnicos()" :key="genero" :value="genero">{{ genero }}</option>
        </select>

        <label for="filtro-ano">Ano:</label>
        <select id="filtro-ano" v-model="anoSelecionado">
            <option v-for="ano in gerarAnosUnicos()" :key="ano" :value="ano">{{ ano }}</option>
        </select>
        
        <label for="ordenacao">Ordenar por:</label>
        <select id="ordenacao" v-model="criterioOrdenacao">
            <option value="titulo">Título (A-Z)</option>
            <option value="ano">Ano (Mais Novo)</option>
        </select>
    </div>
    
    <ListaJogos 
      :jogos="obterJogosExibidos()"
      @jogo-selecionado="mostrarDetalhesJogo"
    />
    
    <div v-if="jogoSelecionado">
      <hr>
      <h2>Detalhes do Jogo Selecionado:</h2>
      <p>
        <strong>{{ jogoSelecionado.titulo }}</strong> 
        ({{ jogoSelecionado.ano }}) - 
        {{ jogoSelecionado.genero }}
      </p>
    </div>
  </div>
</template>

<script>
import ListaJogos from './components/ListaJogos.vue';

export default {
  name: 'App',
  components: {
    ListaJogos,
  },
  data() {
    return {

        termoBusca: '', 
      generoSelecionado: 'Todos',
      anoSelecionado: 'Todos',
      criterioOrdenacao: 'titulo', 
      
      jogoSelecionado: null,

      jogos: [
        { id: 1, titulo: 'Chrono Trigger', ano: 1995 , genero: 'RPG', link: 'https://upload.wikimedia.org/wikipedia/pt/a/a7/Chrono_Trigger.jpg' },
        { id: 2, titulo: 'Super Mario World', ano: 1990, genero: 'Plataforma', link: 'https://m.media-amazon.com/images/I/91lHAWlswwL.jpg' },
        { id: 3, titulo: 'F-Zero', ano: 1990, genero: 'Corrida', link: 'https://upload.wikimedia.org/wikipedia/en/9/9b/SNES_F-Zero_boxart.jpg' },
        { id: 4, titulo: 'The Legend of Zelda: A Link to the Past', ano: 1991, genero: 'Aventura', link: 'https://upload.wikimedia.org/wikipedia/pt/3/31/The_Legenda_of_Zelda_A_Link_to_the_Past_capa.png' },
        { id: 5, titulo: 'Donkey Kong Country', ano: 1994, genero: 'Plataforma', link: 'https://upload.wikimedia.org/wikipedia/pt/8/83/Donkey_Kong_Country_capa.png' },
        { id: 6, titulo: 'Super Metroid', ano: 1994, genero: 'Aventura', link: 'https://cdn.mobygames.com/a9fa9b90-abad-11ed-9b12-02420a00019d.webp' },
        { id: 7, titulo: 'Street Fighter II', ano: 1992, genero: 'Luta', link: 'https://upload.wikimedia.org/wikipedia/pt/0/06/Street_fighter_II_cover_SNES.jpg' },
        { id: 8, titulo: 'Final Fantasy VI', ano: 1994, genero: 'RPG', link: 'https://cdn.mobygames.com/covers/5277717-final-fantasy-vi-super-famicom-front-cover.jpg' },
      ],
      
      
    };
  },
  
  methods: {
    
    obterJogosExibidos() {
      // Cria uma cópia da lista para não modificar o array original
      let lista = [...this.jogos];              //array que recebe apenas os jogos filtrados
      const busca = this.termoBusca.toLowerCase().trim();

      // 1. APLICAÇÃO DA BUSCA POR TÍTULO
      if (busca) {
        lista = lista.filter(jogo =>
          jogo.titulo.toLowerCase().includes(busca)
        );
      }

      // 2. APLICAÇÃO DO FILTRO POR GÊNERO
      if (this.generoSelecionado !== 'Todos') {
        lista = lista.filter(jogo => jogo.genero === this.generoSelecionado);
      }
      
      // 3. APLICAÇÃO DO FILTRO POR ANO
      if (this.anoSelecionado !== 'Todos') {
        const anoFiltro = parseInt(this.anoSelecionado, 10); //radix "10" para interpretar a string ano como um número na base 10 decimal
        lista = lista.filter(jogo => jogo.ano === anoFiltro);
      }

      // 4. APLICAÇÃO DA ORDENAÇÃO
      lista.sort((a, b) => {
        if (this.criterioOrdenacao === 'titulo') {
          return a.titulo.localeCompare(b.titulo); // Alfabética (A-Z)
        } else if (this.criterioOrdenacao === 'ano') {
          return b.ano - a.ano; // Ano (Mais Novo primeiro)
        }
        return 0;
      });

      return lista;
    },
    
    // MÉTODO PARA GERAR A LISTA DE GÊNEROS (usado no v-for do <select>)
    gerarGenerosUnicos() {
      const generos = new Set(this.jogos.map(jogo => jogo.genero));
      return ['Todos', ...Array.from(generos).sort()];
    },
    
    // MÉTODO PARA GERAR A LISTA DE ANOS (usado no v-for do <select>)
    gerarAnosUnicos() {
      const anos = new Set(this.jogos.map(jogo => jogo.ano));
      const sortedAnos = Array.from(anos).sort((a, b) => b - a);
      return ['Todos', ...sortedAnos];
    },

    // Método para lidar com o evento de clique vindo do componente filho
    mostrarDetalhesJogo(dadosJogo) {
      this.jogoSelecionado = dadosJogo;
      alert(`Você clicou em: ${dadosJogo.titulo}!`);
    },
  }
};
</script>

<style>
#aplicativo {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  padding: 20px;
}
.input-busca {
  padding: 8px;
  margin-bottom: 20px;
  width: 100%;
  max-width: 400px;
}
.controles-filtro {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
    margin-bottom: 30px;
    align-items: center;
}
.controles-filtro label {
    font-weight: bold;
    margin-right: 5px;
}
.controles-filtro select {
    padding: 8px;
    border-radius: 4px;
    border: 1px solid #ccc;
}
</style>