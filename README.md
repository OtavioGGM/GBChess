<p align="center">
  <img src="html5game/logo-banner.png" alt="GBChess Logo" width="600" />
</p>

<p align="center">
Um jogo de xadrez simples com visual inspirado no <b>Game Boy clássico</b>, feito no <b>GameMaker</b> (GML) e exportado para <b>HTML5</b> para rodar direto no navegador.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-GameMaker-306230" alt="GameMaker">
  <img src="https://img.shields.io/badge/-GML-8BAC0F" alt="GML">
  <img src="https://img.shields.io/badge/-HTML5-306230" alt="HTML5">
</p>

<p align="center">
  <a href="html5game/docs/README.en.md">
    <img src="https://img.shields.io/badge/-🌐_Read_in_English-000000?style=for-the-badge" alt="Read in english"/>
  </a>
</p>


<p align="center">
   <img width="298" height="267" alt="gif3_GBChess" src="https://github.com/user-attachments/assets/8401478c-4696-4946-a002-6c93d989f7f4" />
</p>

<p align="center">
  <a href="https://otavioggm.github.io/GBChess/">
    <img src="https://img.shields.io/badge/-▶_Jogar_no_navegador-000000?style=for-the-badge" alt="Jogar no navegador · Suporte mobile" height="48"/>
  </a>
</p>


---

## Sobre o projeto

O GBChess é um **desafio de aprendizado**: construir um jogo de xadrez completo em apenas **3 sessões de 1 hora cada**, com quase nenhuma experiência prévia em GameMaker/GML. O foco não é produzir um jogo completo, e sim aprender fazendo: tabuleiro, regras, interface, um adversário de computador e a publicação na web, tudo dentro de um curto período de tempo.
O desafio foi concluído. O jogo é **jogável do início ao fim** (dois jogadores ou contra a CPU), com as regras principais do xadrez implementadas, e tem **margem para crescer**: uma versão futura, o **GBChess+**, poderia ser a versão finalizada do jogo (veja [Roadmap](#roadmap-gbchess)).

| | |
|---|---|
| Engine | GameMaker (LTS 2026) |
| Linguagem | GML |
| Plataforma | HTML5 (navegador, desktop e celular) |
| Resolução | 160×144 px (Game Boy), ampliada 4× → 640×576, pixels nítidos |
| Arte | feita à mão pelo autor no editor de sprites do GameMaker |
| Tempo de desenvolvimento | 3 sessões de 1 hora + exportação e documentação |

---

## Como jogar

1. Abra o jogo, clique em **INICIAR** e escolha o modo:
   - **2 JOGADORES:** duas pessoas no mesmo dispositivo. O tabuleiro gira a cada lance, então quem joga fica sempre com as peças embaixo.
   - **VS CPU:** você joga de **brancas** contra o computador, que joga de pretas.
   - **TEMAS:** escolhe a paleta de cores (Clássico, Âmbar ou Noite).
2. **Primeiro clique** seleciona a peça. Aparecem as casas possíveis: **ponto** = lance, **cantinhos** = captura.
3. **Segundo clique** move. Clicar em outra peça da mesma cor troca a seleção; clicar na mesma casa ou fora do tabuleiro cancela.
4. Durante a partida, os botões à direita: **R** reinicia a partida e **M** volta ao menu de escolha de modo.
5. Ao fim da partida, um clique começa outra no mesmo modo.

O quadrado na margem esquerda mostra de quem é a vez: **claro = brancas, escuro = pretas**.

O rei em xeque ganha um contorno duplo.

---

## O que o jogo tem

### Regras do xadrez

- [x] Movimento de todas as peças
- [x] Alternância de turnos
- [x] Xeque, **xeque-mate** e **afogamento**
- [x] Lances que deixam o próprio rei em xeque são recusados
- [x] **Roque** (curto e longo), com todas as condições
- [x] **En passant**
- [x] **Promoção** com escolha da peça (dama, torre, bispo ou cavalo)
- [x] **Empate por material insuficiente** (só reis, ou reis + um bispo/cavalo)

### Interface e jogabilidade

- [x] Menu com título, escolha de modo e lista de temas
- [x] **CPU** de 1 nível (joga de pretas): pega material, evita entregar peças, dá xeque, **acha xeque-mate em 1 lance**, faz roque e promove para dama
- [x] Casas possíveis marcadas ao selecionar uma peça
- [x] **Rotação do tabuleiro** no modo 2 jogadores
- [x] 3 **temas** de cor
- [x] Botões de reiniciar e voltar ao menu
- [x] Exibição ajustada para **celular** (CSS separado)

### Fora do escopo desta versão

- Empate por repetição de posição
- Regra dos 50 lances
- Variações de CPU mais forte (modo difícil, níveis de dificuldade)
- Música e sons
- Efeito CRT e animações
- Multiplayer online
- Histórico de lances / desfazer

Veja a lista completa em [`docs/TODO.md`](docs/TODO.md).

---

## Como foi feito: as 3 sessões

| Sessão | Foco | Resultado |
|---|---|---|
| **1** | Protótipo jogável | Arte base das peças, tabuleiro, movimento de todas as peças, turnos, xeque, xeque-mate, afogamento, regra de não deixar o rei em xeque, tela ampliada nítida, primeira exportação HTML5 |
| **2** | Regras completas do PvP | Roque, en passant, promoção com escolha, casas possíveis, correção das bordas e caixas, arte final das peças, ajuste para celular |
| **3** | Experiência de jogo | Empate por material insuficiente, **CPU**, **menu**, **temas**, rotação do tabuleiro, botões de reiniciar/voltar ao menu, interface em cores sólidas, logo, ajustes finais |

O registro detalhado de cada sessão (decisões, problemas e como foram resolvidos) está em [`docs/DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md).

---

## Roadmap: GBChess+

Algumas ideias para uma versão futura e finalizada do jogo, o **GBChess+**. (Nada disto está feito, são somente ideias):

- **CPU mais forte:** modo difícil e níveis de dificuldade (checar peças desprotegidas e ameaças, busca de 2 níveis, avaliação por posição). Também vale pesquisar se existe alguma biblioteca de xadrez que possa ser usada com GameMaker/HTML5.
- **Regras restantes:** empate por repetição, regra dos 50 lances e mais casos de material insuficiente.
- **Áudio:** música e efeitos sonoros.
- **Visual:** temas com paletas reais (hoje os temas só tingem as cores), efeito CRT, animações dos lances e visual de Game Boy em volta da tela.
- **Opções no menu:** escolha de cor contra a CPU, volume, dificuldade.
- **Extras:** histórico de lances, desfazer, partidas com temporizador e multiplayer online.

---

## Como o código está organizado

Todo o jogo vive em **um único objeto** (`obj_game`) mais alguns scripts de regras. O guia completo está em [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) e o código em [`docs/CODE_REFERENCE.md`](docs/CODE_REFERENCE.md).

### Tabuleiro

Uma matriz 8×8 (`board[linha][coluna]`) em que cada casa guarda uma letra:

| Letra | Peça |
|---|---|
| `p` `n` `b` `r` `q` `k` | peão, cavalo, bispo, torre, dama, rei **brancos** (minúsculas) |
| `""` | casa vazia |
| `P` `N` `B` `R` `Q` `K` | as mesmas peças, **pretas** (maiúsculas) |

### Sprites

| Sprite | Conteúdo |
|---|---|
| `spr_tiles` | 2 quadros: casa clara (0) e casa escura (1) |
| `spr_pieces` | 12 quadros, na ordem da string `"pnbrqkPNBRQK"` |
| `spr_pixel` | quadrado branco liso, usado para blocos de cor sólida (botões, indicador de turno) |
| `spr_logo` | logo do jogo, usada no menu |

A origem dos sprites do tabuleiro é **Superior Esquerdo**, para que o desenho e o clique fiquem alinhados com o canto da casa.

### Objeto `obj_game`

| Evento | Função |
|---|---|
| Criar | define temas, botões, tabuleiro e as funções do jogo (`novo_jogo`, `finaliza_lance`, `executa_lance`, `calcula_marcas`, `cpu_joga`...) |
| Etapa | menu, botões da partida, vez da CPU e clique no tabuleiro |
| Desenhar | menu, casas, peças, marcas, seleção, xeque, caixas de fim de jogo e promoção, botões |

### Scripts de regras

| Script | O que faz |
|---|---|
| `scr_mov_valido` | diz se uma peça pode ir de uma casa para outra, segundo as regras daquela peça (inclui en passant) |
| `scr_acha_rei` | encontra a posição do rei de uma cor |
| `scr_em_xeque` | verifica se o rei de uma cor está sendo atacado |
| `scr_lance_legal` | testa o lance numa **cópia** do tabuleiro e recusa se o próprio rei ficar em xeque |
| `scr_tem_lance` | verifica se a cor da vez ainda tem algum lance legal (base do mate e do afogamento) |
| `scr_roque_ok` | confere todas as condições do roque |
| `scr_material_insuficiente` | detecta o empate por falta de material |

A ideia central: `scr_em_xeque` reaproveita `scr_mov_valido` (uma peça inimiga que "consegue ir" até a casa do rei dá xeque), e `scr_lance_legal` reaproveita os dois. A **CPU** reaproveita todos esses scripts: testa cada lance legal, dá uma nota e joga o melhor.

### Estados do jogo

A variável `estado` controla o que aparece na tela (essa parte é bem importante pra entender o código):

| Valor | Significado |
|---|---|
| 0 | lance normal |
| 1 | xeque |
| 2 | xeque-mate |
| 3 | afogamento |
| 4 | aguardando a escolha da promoção |
| 5 | empate por material insuficiente |

---

## Paleta (Game Boy)

O Game Boy em si não possuía cores no sentido de HEX ou RGB, e sim processava a imagem em 4 níveis de intensidade (do claro ao escuro), adotando a coloração esverdeada em decorrência do painel LCD da época. Para manter o tom nostálgico do console, mas buscando um nível de detalhe maior, decidi seguir com 5 tons de verde:

| Tom | Hex |
|---|---|
| Verde muito escuro | `#0F380F` |
| Verde escuro | `#306230` |
| Verde médio | `#3E7F3E` |
| Verde claro | `#8BAC0F` |
| Verde muito claro | `#9BBC0F` |

Os temas **Âmbar** e **Noite** são feitos tingindo (multiplicando) as cores acima, portanto são variações da mesma paleta.

---

## Publicação e exportação

O repositório contém **somente a versão compilada** do jogo, publicada via **GitHub Pages** (`index.html` na raiz). O projeto-fonte do GameMaker (`.yyp`) não está aqui.

- Exportar no GameMaker: alvo **HTML5** → **Compilar → Criar Executável**.
- Abrir o `index.html` com duplo clique mostra tela em branco (o navegador bloqueia `file://`). Para testar localmente, use um servidor, por exemplo `python -m http.server 8000`.
- No celular, o arquivo `mobile.css` (incluído no export) ajusta o tamanho do canvas para o tabuleiro caber na tela.

---

## Documentação

Os arquivos em `docs/` descrevem o projeto com detalhes (foram escritos também para que alguém, ou uma IA, consiga continuar o trabalho sem contexto prévio):

| Arquivo | Conteúdo |
|---|---|
| [`PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) | visão geral, restrições, prioridades, guia de colaboração |
| [`ARCHITECTURE.md`](docs/ARCHITECTURE.md) | como os sistemas se relacionam, modelo de dados, decisões |
| [`CODE_REFERENCE.md`](docs/CODE_REFERENCE.md) | todo o código GML, com explicações |
| [`TODO.md`](docs/TODO.md) | tarefas futuras, limitações e checklist de testes |
| [`DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md) | registro de cada sessão |

---

## Autor

**Otávio Gasparetto** (`OtavioGGM`) · [GitHub](https://github.com/OtavioGGM) · [LinkedIn](https://www.linkedin.com/in/otavioggm/) · [Portfólio](https://otavioggm.github.io/Portfolio/)
