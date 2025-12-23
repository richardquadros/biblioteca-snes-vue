# 🕹️ Biblioteca SNES em Vue.js

Este projeto é uma aplicação web desenvolvida com o framework **Vue.js** que simula uma biblioteca ou catálogo interativo de jogos do Super Nintendo Entertainment System (SNES).

O objetivo principal é demonstrar a proficiência no desenvolvimento de **componentes Vue.js**, **manipulação de eventos** e, especialmente, o **binding de dados** (conexão de dados) a partir de uma fonte de dados local.

---

### 🚀 Funcionalidades Principais

* **Catálogo Interativo:** Listagem de títulos de jogos.
* **Dados Locais:** O catálogo é populado a partir de um **objeto/array JavaScript local**, demonstrando a manipulação e exibição de dados estáticos no Vue.
* **Visualização de Detalhes:** Exibição das informações específicas de um jogo ao interagir com o catálogo, utilizando a **renderização condicional** para alternar as visualizações.
* **Componentização:** Reutilização de elementos de UI através de componentes modulares.

---

### 💻 Destaques Técnicos (JavaScript & Vue)

Este projeto aplica técnicas modernas de JavaScript e os recursos essenciais do Vue.js:

| Técnica | Descrição |
| :--- | :--- |
| **Renderização de Listas (`v-for`)** | Utilização da diretiva `v-for` para iterar eficientemente sobre o array de jogos do SNES e criar os cards do catálogo. |
| **Condicionais (`v-if` / `v-show`)** | Uso de diretivas condicionais (`v-if` ou `v-show`) para gerenciar qual componente ou bloco de informação está visível (e.g., mostrar a lista ou o painel de detalhes do jogo selecionado). |
| **Binding de Eventos (`@click`)** | Implementação de manipuladores de eventos (`@click`) nos componentes da lista para capturar a seleção do usuário e atualizar o estado da aplicação. |
| **Spread Operator (`...`)** | Uso do *Spread Operator* (`...`) na lógica JavaScript para manipular, copiar ou mesclar objetos e arrays de forma imutável (sem modificar o estado original diretamente). |
| **Props (Propriedades)** | Comunicação e fluxo de dados unidirecional entre componentes (do pai para o filho) através da passagem de propriedades (`props`). |
| **Emits (Eventos Customizados)** | Comunicação do filho para o pai, emitindo eventos customizados para alterar o estado central da aplicação. |

---

### ⚙️ Tecnologias Utilizadas

* **Vue.js 3:** Framework principal do frontend.
* **HTML/CSS:** Estrutura e estilização.
* **JavaScript (ES6+):** Lógica de manipulação de estados e dados.
