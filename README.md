# 🎵 Pipo

Jogo de navegador que ensina crianças pequenas a ler partitura brincando, um passinho de cada vez.

A criança segue uma trilha de fases guiada pelo Pipo, uma notinha musical que fala as instruções em voz alta. Assim, dá para jogar mesmo antes de saber ler.

## Como jogar

Baixe o projeto e abra o arquivo `index.html` no navegador. Não é preciso instalar nada.

- Toque na fase que está pulsando no mapa para começar.
- Cada fase vale de 1 a 3 estrelas, e ganhar pelo menos uma libera a próxima.
- O botão 👂 repete a instrução.
- Depois de dois erros na mesma rodada, o jogo mostra uma dica.

## Fases

| # | Fase | O que a criança aprende |
|---|------|-------------------------|
| 1 | 🐦 Fino ou grosso? | Sons agudos e graves |
| 2 | 🚀 Sobe ou desce? | Notas que sobem e descem |
| 3 | 🏠 A casinha das notas | As 5 linhas e os 4 espaços da pauta |
| 4 | 🐣 Na linha ou no espaço? | A posição das notas na pauta |
| 5 | 🎈 Dó, Ré, Mi | As três primeiras notas |
| 6 | 🐼 Dó, Ré, Mi sem cor | As mesmas três notas, sem a ajuda das cores |
| 7 | 🐢 Rapidinha ou comprida? | Semínima e mínima |
| 8 a 11 | 🎵 Pão quentinho | Música em partes, inteira e sem cor |
| 12 a 15 | 🎵 Au clair de la lune | Música em partes, inteira e sem cor |
| 16 | ☀️ Chegaram Fá e Sol | Mais duas notas |
| 17 | 🐧 Fá e Sol sem cor | As mesmas duas notas, sem a ajuda das cores |
| 18 | 🌻 Dó, Ré, Mi, Fá e Sol | Misturar as cinco notas já aprendidas |
| 19 | ⚽ Dó, Ré, Mi, Fá e Sol sem cor | As mesmas cinco notas, sem a ajuda das cores |
| 20 a 24 | 🎵 Dó, ré, mi, fá | Música em partes, inteira e sem cor |
| 25 a 30 | 🎵 Mary tinha um carneirinho | Música em partes, inteira e sem cor |
| 31 a 35 | 🎵 O barquinho | Música em partes, inteira e sem cor |
| 36 a 42 | 🎵 Bate o sino | Música em partes, inteira e sem cor |
| 43 a 49 | 🎵 Ode à Alegria | Música em partes, inteira e sem cor |
| 50 | 🌈 Lá, Si e Dó fininho | As três últimas notas |
| 51 | 🦓 Lá, Si e Dó fininho sem cor | As mesmas três notas, sem a ajuda das cores |
| 52 a 59 | 🎵 Cai, cai, balão | Música em partes, inteira e sem cor |
| 60 a 65 | 🎵 Marcha soldado | Música em partes, inteira e sem cor |
| 66 a 70 | 🎵 Brilha, brilha, estrelinha | Música em partes, inteira e sem cor |
| 71 a 76 | 🎵 Meu lanchinho | Música em partes, inteira e sem cor |
| 77 a 81 | 🎵 A ponte de Londres | Música em partes, inteira e sem cor |
| 82 a 90 | 🎵 Toda a criança | Hino em partes, inteiro e sem cor |
| 91 | 🎪 Todas as notas | A escala completa, de Dó a Dó |
| 92 | 🎩 Todas as notas sem cor | Ler todas as notas só pela posição |
| 93 a 98 | 🎵 Peixe vivo | Música em partes, inteira e sem cor |
| 99 a 108 | 🎵 Atirei o pau no gato | Música em partes, inteira e sem cor |
| 109 a 117 | 🎵 Pirulito que bate, bate | Música em partes, inteira e sem cor |
| 118 a 126 | 🎵 Escravos de Jó | Música em partes, inteira e sem cor |
| 127 a 131 | 🎵 Cantai que o Salvador chegou | Música em partes, inteira e sem cor |
| 132 a 136 | 🎵 Cristo me ama | Hino em partes, inteiro e sem cor |
| 137 a 145 | 🎵 Brilha mais e mais | Hino em partes, inteiro e sem cor |
| 146 a 153 | 🎵 Eu sou um cordeirinho | Hino em partes, inteiro e sem cor |
| 154 a 159 | 🎵 Glorificarei | Hino em partes, inteiro e sem cor |
| 160 a 167 | 🎵 Forasteiro sou no mundo | Hino em partes, inteiro e sem cor |
| 168 a 176 | 🎵 Somos joias preciosas | Hino em partes, inteiro e sem cor |
| 177 a 182 | 🎵 Abrigado em Jesus | Hino em partes, inteiro e sem cor |
| 183 a 190 | 🎵 Reunidos nós estamos | Hino em partes, inteiro e sem cor |

Há também o modo **Sinos livres**, em que cada nota tocada aparece na pauta (até 32) e a melodia pode ser ouvida desde o começo.

## Para os pais

Sessões curtas, de 5 a 10 minutos, funcionam melhor. O botão "Para os pais", no mapa, traz outras dicas e permite:

- ligar ou desligar a voz do Pipo;
- liberar todas as fases;
- apagar o progresso.

O progresso fica salvo apenas no navegador usado. Limpar os dados do navegador apaga as estrelas.

## Requisitos

- Um navegador atual, no computador, tablet ou celular.
- Som ligado, porque várias fases dependem de ouvir.
- Para a voz do Pipo, um navegador com leitura em voz alta, de preferência com uma voz em português instalada. Sem ela, um adulto pode ler as falas do balão.
- Internet apenas para carregar as fontes do Google Fonts. Sem conexão, o jogo usa as fontes do aparelho.

## Desenvolvimento

O jogo inteiro está em `index.html`, em HTML, CSS e JavaScript puros, sem etapa de build. Os sons são gerados pela Web Audio API, a voz usa a Web Speech API e a pauta é desenhada em SVG.

Para modificar o jogo, edite o arquivo e recarregue a página. A arquitetura e os cuidados ao alterar o código estão em [CLAUDE.md](CLAUDE.md).
