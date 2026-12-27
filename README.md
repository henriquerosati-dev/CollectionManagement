CollectionManagement 📚🎮🎲

Aplicativo web completo e responsivo para gerenciamento pessoal de coleções (Videogames, Livros, HQs/Quadrinhos, Mangás, Board Games e qualquer outra categoria personalizada), desenvolvido em arquivo único (index.html) com armazenamento local (localStorage) e suporte a backup em JSON.

✨ Funcionalidades Principais

Coleções 100% Editáveis (White-Label):

Já vem com Videogames, Livros, HQs / Quadrinhos, Mangás e Board Games pré-configurados.

Crie, edite e exclua categorias usando um seletor visual de ícones clicável.

Suporte a subgrupos opcionais (ex.: plataformas de videogame como Nintendo 64, PlayStation, Xbox, PC, etc.).

Listas Pré-Cadastradas e Personalizáveis:

Videogames: Lista completa de plataformas clássicas e modernas.

Board Games: Categorias/mecânicas prontas, status exclusivo (Não joguei / Já joguei), tempo médio de partida e filtro de Modo 1 Jogador (Solo).

Livros, HQs e Mangás: Listas de gêneros, editoras/universos e demografias prontas para seleção e edição na aba Configurações & Listas.

Busca Automática de Capa e Ano (Videogames):

Botão Capa e Ano Auto que consulta a Wikipedia para preencher automaticamente capa e ano de lançamento em jogos de videogame.

Botão Google Imagens disponível em todas as coleções para facilitar a busca manual de capas.

Dashboard Interativo:

Indicadores rápidos (total de itens, em andamento, concluídos/jogados, média de notas, emprestados e wishlist).

Gráficos dinâmicos por coleção e status usando Chart.js.

Destaques com as maiores notas (1 a 10).

Sorteio Aleatório ("O que jogar/ler hoje?"):

Filtre por coleção, status e modo solo para decidir rapidamente o próximo item.

Controle de Empréstimos:

Registre para quem e quando um item foi emprestado, com aba dedicada e botão rápido de devolução.

Wishlist Separada:

Lista de desejos independente da coleção oficial, com preço estimado, prioridade, link da loja e botão "Comprei! Mover" para transferir direto para a coleção.

Backup em JSON & Tema Claro/Escuro:

Exporte e importe um arquivo .json para levar seus dados entre computador e celular sem depender de servidores.

Alternância entre modo escuro e modo claro.

🛠️ Tecnologias Utilizadas

HTML5 & JavaScript (Vanilla ES6+)

Tailwind CSS (via CDN)

Lucide Icons (via CDN)

Chart.js (via CDN)

LocalStorage API (persistência local no navegador)

🚀 Como Usar

Online: Acesse via GitHub Pages ((https://henriquerosati-dev.github.io/CollectionManagement/).

Local: Baixe o arquivo index.html e abra diretamente em qualquer navegador moderno.

💾 Sincronização entre Computador e Celular

Como os dados ficam salvos localmente no navegador, basta ir em Configurações & Listas → Backup & Sincronização (JSON) para:

Clicar em Exportar (.json) no computador;

Enviar o arquivo para o celular (Google Drive, WhatsApp, etc.);

Clicar em Importar Backup no celular.
