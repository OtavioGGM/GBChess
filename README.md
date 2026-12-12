# GBChess

Um jogo de xadrez simples com visual inspirado no **Game Boy clássico**.

Feito no **GameMaker** (GML), com exportação para **HTML5** para rodar direto no navegador, no computador ou no celular.

> Projeto desenvolvido em **3 sessões de 1 hora** (2 concluídas).

---

## Como o jogo funciona (até o momento)

- Tela em resolução Game Boy: **160×144 pixels**, ampliada 4× (640×576) com pixels nítidos. No celular, a tela se ajusta ao tamanho do aparelho mantendo a proporção.
- Tabuleiro 8×8 com casas de 16×16 pixels, paleta de tons de verde.
- Modo **PvP local**: as brancas começam e os jogadores se alternam usando o mouse (ou o toque).
- **Primeiro clique** seleciona a peça (aparece um contorno na casa e marcas nas casas possíveis). **Segundo clique** move.
- As marcas mostram para onde a peça pode ir: **ponto** para um lance em casa vazia e **cantinhos** para uma captura.
- Clicar em outra peça da mesma cor troca a seleção. Clicar na mesma casa ou fora do tabuleiro cancela.
- Ao chegar à última linha, o peão abre uma caixa para **escolher a peça** (dama, torre, bispo ou cavalo).
- Ao fim da partida, um clique reinicia o jogo.

---

## O que foi feito

### [SESSÃO 1]

- [x] **Arte das peças** (feita à mão no editor de sprites do GameMaker)
- [x] **Tabuleiro** 8×8 com casas claras e escuras
- [x] **Movimento de cada peça** (peão, cavalo, bispo, torre, dama e rei)
- [x] **Alternância de turnos** (só é possível mexer nas peças da vez)
- [x] **Xeque**: o rei em xeque ganha um contorno duplo
- [x] **Xeque-mate**: fim de partida com o vencedor
- [x] **Afogamento** (empate quando não há lance legal e o rei não está em xeque)
- [x] **Regra de não deixar o próprio rei em xeque**: lances ilegais não acontecem
- [x] **Texto de fim de jogo** (XEQUE-MATE + quem venceu / AFOGAMENTO)
- [x] Tela ampliada sem borrado (visor 4× e suavização desligada)
- [x] Exportação HTML5 e publicação via GitHub Pages

### [SESSÃO 2]

- [x] **En passant**
- [x] **Roque** curto e longo, com todas as condições (rei e torre sem ter se movido, caminho livre, rei fora de xeque e sem passar por casa atacada)
- [x] **Escolha da peça na promoção** (dama, torre, bispo ou cavalo)
- [x] **Marcação das casas possíveis** da peça selecionada
- [x] **Redesign das peças**
- [x] **Bordas e caixas** refeitas (mensagem de fim de jogo, promoção, seleção e indicador de turno)
- [x] **Ajuste para mobile**: a tela inteira cabe no celular, com todas as colunas visíveis

### Ainda não implementado

- Empate por repetição, regra dos 50 lances e material insuficiente
- Rotação do tabuleiro no modo PvP
- Tela de menu
- CPU (jogar contra o computador)
- Música, sons, temas visuais, efeito CRT e animações

---

## Como o código está organizado

Todo o jogo vive em **um único objeto** (`obj_game`) mais alguns scripts de regras.

### Tabuleiro

O tabuleiro é uma matriz 8×8 (`board[linha][coluna]`) em que cada casa guarda uma letra:

| Letra | Peça |
|---|---|
| `p` `n` `b` `r` `q` `k` | peão, cavalo, bispo, torre, dama, rei **brancos** (minúsculas) |
| `""` | casa vazia |
| `P` `N` `B` `R` `Q` `K` | as mesmas peças **pretas** (maiúsculas) |

### Sprites

Em vez de um sprite individual para cada peça ou cor de tabuleiro, as imagens foram separadas em quadros de animação dentro de dois sprites: um para as casas e um para as peças:

| Sprite | Conteúdo |
|---|---|
| `spr_tiles` | 2 quadros: casa clara (0) e casa escura (1) |
| `spr_pieces` | 12 quadros, na ordem da string `"pnbrqkPNBRQK"` |

A origem de ambos é **Superior Esquerdo**, para que o desenho e o clique fiquem alinhados com o canto da casa.

### Objeto `obj_game`

| Evento | Função |
|---|---|
| Criar | monta o tabuleiro, o turno, a seleção e o estado do jogo, e define as funções de apoio |
| Etapa | lê o clique do mouse, seleciona, valida e executa o lance (normal, roque, en passant e promoção) |
| Desenhar | desenha casas, peças, marcas das casas possíveis, seleção, rei em xeque, indicador de turno e as caixas de fim de jogo e de promoção |

Funções de apoio definidas no evento Criar:

| Função | O que faz |
|---|---|
| `finaliza_lance` | troca o turno e verifica xeque, xeque-mate e afogamento |
| `calcula_marcas` | calcula as casas possíveis da peça selecionada |
| `retang` e `contorno` | desenham retângulos e bordas com pixels exatos (necessário para a nitidez no HTML5) |

### Scripts de regras

| Script | O que faz |
|---|---|
| `scr_mov_valido` | diz se uma peça pode ir de uma casa para outra, segundo as regras daquela peça (inclui a captura en passant) |
| `scr_acha_rei` | encontra a posição do rei de uma cor |
| `scr_em_xeque` | verifica se o rei de uma cor está sendo atacado |
| `scr_lance_legal` | testa o lance numa **cópia** do tabuleiro e recusa se o próprio rei ficar em xeque |
| `scr_tem_lance` | verifica se a cor da vez ainda tem algum lance legal (base do mate e do afogamento) |
| `scr_roque_ok` | verifica se o roque curto ou longo é possível |

A ideia central: `scr_em_xeque` reaproveita `scr_mov_valido` (uma peça inimiga que "consegue ir" até a casa do rei dá xeque), e `scr_lance_legal` reaproveita os dois.

### Estados do jogo

A variável `estado` controla o que aparece na tela:

| Valor | Significado |
|---|---|
| 0 | lance normal |
| 1 | xeque |
| 2 | xeque-mate |
| 3 | afogamento |
| 4 | aguardando a escolha da peça na promoção |

### Versão para navegador

O jogo é exportado para HTML5. Dois arquivos em `datafiles/` (`mobile.css` e `index.html`) fazem a tela se ajustar ao tamanho do aparelho. Abrir o `index.html` com duplo clique mostra uma tela em branco (bloqueio do navegador): para testar localmente, use um servidor local (`python -m http.server 8000`) ou o GitHub Pages.

---

## Paleta (Game Boy)

| Cor | Hex |
|---|---|
| Verde muito escuro | `#0F380F` |
| Verde escuro | `#306230` |
| Verde médio | `#3E7F3E` |
| Verde claro | `#8BAC0F` |
| Verde muito claro | `#9BBC0F` |

---

## Próxima sessão

**Sessão 3 (sugestão)**
- CPU simples (jogar contra o computador)
- Tela de menu (título, modo de jogo CPU ou VS, temas e volume)
- Música e temas visuais
- Empate por material insuficiente (e, se der, repetição e 50 lances)
- Acabamento: efeito CRT e pequenas animações, se sobrar tempo

---

## Créditos

Arte, design e desenvolvimento: **Otávio** (OtavioGGM)
Engine: GameMaker · Linguagem: GML · Plataforma: HTML5