# GBChess

Um jogo de xadrez simples com visual inspirado no **Game Boy clássico**.

Feito no **GameMaker** (GML), com exportação para **HTML5** para rodar direto no navegador.

> Projeto será desenvolvido em **3 sessões de 1 hora**.

---

## Como o jogo funciona (até o momento)

- Tela em resolução Game Boy: **160×144 pixels**, ampliada 4× (640×576) com pixels nítidos.
- Tabuleiro 8×8 com casas de 16×16 pixels, paleta de 4 tons de verde.
- Modo **PvP local**: as brancas começam e os jogadores se alternam usando o mouse.
- **Primeiro clique** seleciona a peça (aparece um contorno na casa). **Segundo clique** move.
- Clicar em outra peça da mesma cor troca a seleção. Clicar na mesma casa ou fora do tabuleiro cancela.
- Ao fim da partida, um clique reinicia o jogo.

---

## O que foi feito na [SESSÃO 1]

- [x] **Arte das peças** (feita à mão no editor de sprites do GameMaker)
- [x] **Tabuleiro** 8×8 com casas claras e escuras
- [x] **Movimento de cada peça** (peão, cavalo, bispo, torre, dama e rei)
- [x] **Alternância de turnos** (só é possível mexer nas peças da vez)
- [x] **Xeque**: o rei em xeque ganha um contorno duplo
- [x] **Xeque-mate**: fim de partida com o vencedor
- [x] **Afogamento** (empate quando não há lance legal e o rei não está em xeque)
- [x] **Regra de não deixar o próprio rei em xeque**: lances ilegais não acontecem
- [x] **Texto de fim de jogo** (XEQUE-MATE + quem venceu / EMPATE )
- [x] **Promoção automática** do peão para dama
- [x] Tela ampliada sem borrado (visor 4× e suavização desligada)
- [x] Exportação HTML5 e publicação via GitHub Pages (em teste)

### Ainda não implementado

- Roque
- En passant
- Escolha da peça na promoção (hoje é sempre dama)
- Empate por repetição, regra dos 50 lances e material insuficiente
- Rotação do tabuleiro no modo PvP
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

Invés de um sprite individual para cada peça ou cor de tabuleiro, os mesmos foram separados em quadros de animação dentro de sprites individuais: um para as casas e um para as peças:

| Sprite | Conteúdo |
|---|---|
| `spr_tiles` | 2 quadros: casa clara (0) e casa escura (1) |
| `spr_pieces` | 12 quadros, na ordem da string `"pnbrqkPNBRQK"` |

A origem de ambos é **Superior Esquerdo**, para que o desenho e o clique fiquem alinhados com o canto da casa.

### Objeto `obj_game`

| Evento | Função |
|---|---|
| Criar | monta o tabuleiro, o turno, a seleção e o estado do jogo |
| Passo | lê o clique do mouse, seleciona, valida e executa o lance |
| Desenhar | desenha casas, peças, seleção, rei em xeque, indicador de turno e mensagem final |

### Scripts de regras

| Script | O que faz |
|---|---|
| `scr_mov_valido` | diz se uma peça pode ir de uma casa para outra, segundo as regras daquela peça |
| `scr_acha_rei` | encontra a posição do rei de uma cor |
| `scr_em_xeque` | verifica se o rei de uma cor está sendo atacado |
| `scr_lance_legal` | testa o lance numa **cópia** do tabuleiro e recusa se o próprio rei ficar em xeque |
| `scr_tem_lance` | verifica se a cor da vez ainda tem algum lance legal (base do mate e do afogamento) |

A ideia central: `scr_em_xeque` reaproveita `scr_mov_valido` (uma peça inimiga que "consegue ir" até a casa do rei dá xeque), e `scr_lance_legal` reaproveita os dois.

### Estados do jogo

A variável `estado` controla o que aparece na tela:

| Valor | Significado |
|---|---|
| 0 | lance normal |
| 1 | xeque |
| 2 | xeque-mate |
| 3 | afogamento |

---

## Paleta (Game Boy)

| Cor | Hex |
|---|---|
| Mais escura | `#0F380F` |
| Escura | `#306230` |
| Clara | `#8BAC0F` |
| Mais clara | `#9BBC0F` |

---

## Próximas sessões

**Sessão 2 (sugestão)**
- Redesign das peças
- Roque e en passant
- Escolha da peça na promoção
- Destacar as casas para onde a peça selecionada pode ir

**Sessão 3 (sugestão)**
- CPU simples (jogar contra o computador)
- Música e temas visuais
- Acabamento: efeito CRT e pequenas animações, se sobrar tempo

---

## Créditos

Arte, design e desenvolvimento: **Otávio** (OtavioGGM)
Engine: GameMaker · Linguagem: GML · Plataforma: HTML5
