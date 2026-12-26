# 🎵 Pipo e as Notas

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
| 7 | ☀️ Chegaram Fá e Sol | Mais duas notas |
| 8 | 🐧 Fá e Sol sem cor | As mesmas duas notas, sem a ajuda das cores |
| 9 | 🌻 Dó, Ré, Mi, Fá e Sol | Misturar as cinco notas já aprendidas |
| 10 | ⚽ Dó, Ré, Mi, Fá e Sol sem cor | As mesmas cinco notas, sem a ajuda das cores |
| 11 | 🌈 Lá, Si e Dó fininho | As três últimas notas |
| 12 | 🦓 Lá, Si e Dó fininho sem cor | As mesmas três notas, sem a ajuda das cores |
| 13 | 🎪 Todas as notas | A escala completa, de Dó a Dó |
| 14 | 🎩 Todas as notas sem cor | Ler todas as notas só pela posição |
| 15 | 🐢 Rapidinha ou comprida? | Semínima e mínima |
| 16 | ⭐ Brilha, brilha, estrelinha | Tocar uma música lendo a partitura |
| 17 | 🌙 Brilha, brilha, estrelinha sem cor | A mesma música, sem a ajuda das cores |
| 18 | 🎻 Ode à Alegria | Tocar uma música lendo a partitura |
| 19 | 🎼 Ode à Alegria sem cor | A mesma música, sem a ajuda das cores |

Há também o modo **Sinos livres**, em que cada nota tocada aparece na pauta.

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
