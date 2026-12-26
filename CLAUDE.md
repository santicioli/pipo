# CLAUDE.md

Este arquivo orienta o Claude Code (claude.ai/code) ao trabalhar com o código deste repositório.

## Idioma

Comunique-se com o usuário em português do Brasil. Textos da interface, falas do Pipo, comentários no código e documentação também são em português do Brasil.

## Projeto

"Pipo e as Notas" é um jogo de navegador que ensina crianças pequenas a ler partitura. O app inteiro está em `index.html`: CSS, marcação e uma única IIFE em JavaScript puro, sem dependências além do Google Fonts (Baloo 2, e Noto Music para o desenho da clave de sol).

Não há ferramentas de build, lint ou testes. Para rodar, abra `index.html` no navegador (`start index.html`). As mudanças são verificadas jogando; para ir direto a qualquer fase, use "Para os pais" → "Liberar todas as fases".

Os jogadores podem ainda não saber ler, por isso as instruções são faladas além de escritas.

## Arquitetura

**Telas.** `#start`, `#map`, `#game` e `#free` são seções `.screen` irmãs; `show(id)` alterna entre elas e cancela temporizadores e falas pendentes. A tela de vitória e o diálogo dos pais ficam por cima.

**Fases são dados mais dois handlers por tipo.** `LEVELS` define a trilha, em ordem. O `type` de cada entrada precisa ter uma chave correspondente em ambos:
- `INTROS[type](L)`: retorna os passos do tutorial `{text, stage, sound}`, executados por `runIntro`.
- `ROUNDS[type](L)`: desenha uma rodada em `#stage` (pergunta) e `#answers` (resposta).

Nas fases `notes`, `noteQueue(L)` sorteia a ordem das perguntas a cada partida e garante que todas as notas apareçam.

Cada música fica em `MELODIES` como partes curtas (`parts`, de 2 compassos) e a sequência que monta a música inteira (`order`). `songLevels()` gera as fases `song`: uma por parte (`id` terminado em `-p1`, `-p2`…), depois a inteira colorida e a inteira sem cor (`plain:true`, com `id` terminado em `-semcor`), em que cada nota ganha a cor depois de tocada.

Uma nova fase `notes` só precisa de uma entrada em `LEVELS`, e uma música nova, de uma entrada em `MELODIES` e uma chamada a `songLevels()`; uma mecânica nova precisa dos dois handlers. Uma fase é liberada quando a anterior tem pelo menos uma estrela, e continua aberta se ela mesma já tiver estrelas (assim, inserir fases no meio da trilha não tranca o que o jogador já venceu).

**Ciclo da rodada.** `startLevel` → `runIntro` → `nextRound` → `ROUNDS[type]` → `right()` / `wrong()` → … → `finish()`. O estado da fase atual fica na variável `G`, compartilhada por toda a IIFE. `right()` ativa `G.busy` (os handlers de entrada precisam verificá-lo) e avança a rodada; `wrong()` conta os erros e faz a resposta certa balançar após dois erros na rodada (`G.rErr`). As estrelas vêm dos erros divididos pelo número de rodadas (ou pelo tamanho da melodia, nas músicas). `ask(pergunta, som)` fala a pergunta, depois toca o som, e registra `G.repeat` para o botão 👂. Fases de música são uma única rodada que controla a própria barra de progresso e chama `finish()` diretamente.

**Cancelamento de temporizadores (`epoch`).** `tick()` incrementa `epoch`, o que invalida todos os callbacks pendentes de `later()` e `sayThen()`. Use `later()` em vez de `setTimeout` para tudo que estiver ligado à tela ou rodada atual; caso contrário, o callback pode disparar depois que o jogador já saiu dali.

**Áudio e voz.** Os sons são sintetizados com Web Audio; não há arquivos de áudio. Notas musicais usam `ring` (timbre de sino; `dur` é quando ele é abafado) e avisos como acerto, erro e estrelas usam `tone`. Chame `ac()` nos handlers de gestos do usuário para que o AudioContext possa iniciar. A fala usa `speechSynthesis` com uma voz em português (masculina quando o aparelho tem uma; senão, a disponível com o tom mais grave); `sayThen` tem um tempo limite de segurança, então o jogo continua mesmo com a voz desligada ou indisponível.

**Desenho da pauta.** Tudo é SVG em strings, montado por `staff()` / `noteSVG()`. A posição vertical é o `step`: 0 é a linha de baixo (E4), +1 por linha ou espaço; portanto, valores pares são linhas e ímpares são espaços. `NOTES` associa os ids das notas (apenas C4–C5) a step, frequência, cor, letra escrita no sino (`letter`: C, D, E…) e nome falado (`say`: Dó, Ré, Mi…). As respostas são tocadas em sinos de mesa, montados por `bells()`. Melodias são pares `[idDaNota, tempos]`; `songSVG` pressupõe compasso 4/4 e só desenha notas de 1 tempo (semínima) e 2 tempos (mínima).

**Persistência.** A chave `pipo-notas-v1` do `localStorage` guarda `{stars, voice, unlockAll}`. As estrelas são indexadas pelo `id` da fase, então renomear um `id` apaga o progresso dos jogadores nela.

## O que precisa ficar sincronizado

- Cada música precisa ficar em `LEVELS` depois das lições que ensinam todas as suas notas, e depois da fase `ritmo` (as músicas usam mínimas).
- Cada parte de uma música tem exatamente 8 tempos (2 compassos de 4/4). As partituras dos hinos ficam em `hinos/`, que não vai para o repositório.
- `XS` guarda a posição horizontal de cada fase no mapa e recomeça do início se houver mais fases do que valores.
- As variáveis do tema escuro são declaradas duas vezes no CSS: na media query `prefers-color-scheme` e em `[data-theme="dark"]`.
