# ARCHITECTURE

Como os sistemas do GBChess se relacionam. O código completo está em `CODE_REFERENCE.md`. **Estado: fim da Sessão 2.**

## 1. Visão geral

Todo o jogo vive em **um único objeto** (`obj_game`), colocado na `Room1`, mais **6 scripts de regras** (funções puras que recebem o tabuleiro e devolvem um resultado). Não há outros objetos, nem físicas, nem colisões.

```
Room1 (160×144, visor 640×576)
 └── obj_game
      ├── Criar     → inicializa tudo e define 4 funções de instância:
      │               finaliza_lance, retang, contorno, calcula_marcas
      ├── Etapa     → lê clique, valida e executa lances (normal, roque, en passant, promoção)
      └── Desenhar  → casas, peças, marcas, seleção, turno, xeque, caixas de fim de jogo e promoção

Scripts (funções):
  scr_mov_valido  ←── scr_em_xeque ←── scr_lance_legal ←── scr_tem_lance
                           ↑                  
                     scr_acha_rei        scr_roque_ok (usa scr_em_xeque)
```

Dependências:
- `scr_em_xeque` usa `scr_acha_rei` e `scr_mov_valido`.
- `scr_lance_legal` usa `scr_mov_valido` e `scr_em_xeque`.
- `scr_tem_lance` usa `scr_lance_legal`.
- `scr_roque_ok` usa `scr_em_xeque`.
- `calcula_marcas` (Criar) usa `scr_lance_legal` e `scr_roque_ok`.

## 2. Assets do projeto

| Tipo | Nome | Detalhes |
|---|---|---|
| Sala | `Room1` | 160×144. Visores ativados. Câmera 160×144 em (0,0). Porta do visor 640×576 em (0,0). Contém uma instância de `obj_game` numa camada de Instâncias |
| Objeto | `obj_game` | Eventos Criar, Etapa, Desenhar |
| Sprite | `spr_tiles` | 16×16, **origem Superior Esquerdo**, 2 quadros: 0 = casa clara (`#9BBC0F`), 1 = casa escura (`#306230`). **O quadro 1 também é usado por `retang()` para desenhar bordas** |
| Sprite | `spr_pieces` | 16×16, **origem Superior Esquerdo**, 12 quadros na ordem da string `"pnbrqkPNBRQK"`. Arte final feita pelo autor |
| Fonte | `fnt_gb` | Suavização desligada, tamanho ajustado pelo autor (~9 a 10). Usada no texto de fim de jogo e na caixa de promoção |
| Scripts | `scr_mov_valido`, `scr_acha_rei`, `scr_em_xeque`, `scr_lance_legal`, `scr_tem_lance`, `scr_roque_ok` | Um script por função, com o mesmo nome |

Mapa dos quadros de `spr_pieces`:

| Quadro | Letra | Peça | Cor |
|---|---|---|---|
| 0 | `p` | Peão | Branca |
| 1 | `n` | Cavalo | Branca |
| 2 | `b` | Bispo | Branca |
| 3 | `r` | Torre | Branca |
| 4 | `q` | Dama | Branca |
| 5 | `k` | Rei | Branca |
| 6 | `P` | Peão | Preta |
| 7 | `N` | Cavalo | Preta |
| 8 | `B` | Bispo | Preta |
| 9 | `R` | Torre | Preta |
| 10 | `Q` | Dama | Preta |
| 11 | `K` | Rei | Preta |

O cavalo é `n` (*knight*) porque `k` já é o rei. Para trocar a ordem dos quadros, basta mudar a string `letras` no Criar do `obj_game`.

Arquivos Incluídos (`datafiles/`): `mobile.css` e `index.html`, copiados pelo export para `html5game/`. Ver seção 7.

## 3. Modelo de dados

### Tabuleiro
`board` é um **array de 8 arrays de 8 strings**. `board[r][c]`: `r` = linha (0 = topo da tela, lado das pretas), `c` = coluna (0 = esquerda).

- Letra **minúscula** = peça **branca**; **MAIÚSCULA** = peça **preta**; `""` = casa vazia.
- Posição inicial: pretas nas linhas 0 (fileira de trás) e 1 (peões); brancas nas linhas 6 (peões) e 7 (fileira de trás). Fileira de trás: `R N B Q K B N R`.
- Peão branco anda para **cima** (linha diminui, `dir = -1`); peão preto anda para **baixo** (`dir = +1`).

### Convenção de cor
Uma peça `p` é branca se `p == string_lower(p)`. Esta é a convenção usada **em todo o código**. Para comparar se duas peças têm a mesma cor:
`(a == string_lower(a)) == (b == string_lower(b))`.

### Variáveis de instância de `obj_game`

| Variável | Tipo | Significado |
|---|---|---|
| `tam` | número | Tamanho da casa em pixels (16) |
| `ox`, `oy` | número | Deslocamento do tabuleiro na tela (16, 8). Tabuleiro 128×128 centrado em 160×144 |
| `letras` | string | `"pnbrqkPNBRQK"`; posição−1 = quadro do `spr_pieces` |
| `board` | array 8×8 | Estado do tabuleiro |
| `sel_r`, `sel_c` | número | Casa selecionada; `-1` = nada selecionado |
| `turno_branco` | booleano | `true` = vez das brancas |
| `estado` | número | 0 normal, 1 xeque, 2 xeque-mate, 3 afogamento, **4 aguardando escolha da promoção** |
| `rei_r`, `rei_c` | número | Casa do rei em xeque para desenhar o contorno; `-1` = nenhum |
| `ep_r`, `ep_c` | número | Casa-alvo de en passant (casa por onde o peão passou no avanço duplo do lance anterior); `-1` = nenhuma. Vale só para o lance imediato |
| `promo_r`, `promo_c` | número | Casa do peão que aguarda escolha de promoção; `-1` = nenhuma |
| `mexeu` | array 8×8 de booleanos | `true` se alguma peça saiu ou chegou naquela casa. Usado só para o roque (rei/torre na casa inicial + `false` = nunca se moveram) |
| `marcas` | array de 64 | Casas possíveis da peça selecionada: 0 nada, 1 lance (ponto), 2 captura (cantinhos). Índice = `r * 8 + c` |
| `cor_escura` | cor | `make_color_rgb(80, 145, 80)`. Multiplicada pelo quadro escuro do `spr_tiles` (`#306230`) resulta em `#0F380F` |

### Funções de instância (definidas no Criar)

| Função | O que faz |
|---|---|
| `finaliza_lance()` | Troca o turno, limpa a seleção, calcula xeque/mate/afogamento e define `estado`, `rei_r`, `rei_c`. Chamada ao fim de qualquer lance (normal, roque ou depois da escolha da promoção) |
| `retang(x1, y1, x2, y2, cor)` | Retângulo preenchido com **pixels exatos** (`x2`/`y2` inclusos), esticando o quadro escuro do `spr_tiles` com `draw_sprite_ext` |
| `contorno(x1, y1, x2, y2)` | Contorno de 1 px feito com 4 chamadas de `retang` (`x2`/`y2` inclusos) |
| `calcula_marcas()` | Preenche `marcas` testando as 64 casas para a peça selecionada |

## 4. Fluxo de um clique (evento Etapa)

```
clique esquerdo?
 ├─ estado == 4 (promoção) → só testa clique nas 4 opções; escolheu → troca o peão
 │                            e chama finaliza_lance(); sempre exit
 ├─ estado == 2 ou 3 (fim de jogo) → game_restart()
 └─ converte mouse em (r, c) = floor((mouse - offset) / tam)
     ├─ fora do tabuleiro → cancela seleção
     ├─ nada selecionado → seleciona se for peça da cor do turno (+ calcula_marcas)
     └─ já selecionado:
         ├─ mesma casa → cancela
         ├─ peça da mesma cor → troca a seleção (+ calcula_marcas)
         ├─ rei andando 2 colunas e scr_roque_ok(...) → move rei e torre, marca mexeu,
         │     zera ep, finaliza_lance()
         ├─ scr_lance_legal(..., ep_r, ep_c) == true →
         │     remove peão capturado se for en passant, move/captura, marca mexeu,
         │     define novo ep (avanço duplo de peão),
         │     peão na última linha → estado = 4 (espera escolha)
         │     senão → finaliza_lance()
         └─ lance ilegal → não faz nada (seleção permanece)
```

## 5. Validação de lances em camadas

1. **`scr_mov_valido`**: o lance obedece à regra da peça? (formato do movimento, caminho livre, não captura peça da própria cor, **captura en passant** quando recebe `_ep_r`/`_ep_c`). **Não** considera xeque.
2. **`scr_lance_legal`**: além de (1), copia o tabuleiro, faz o lance na cópia (**inclusive remover o peão capturado em en passant**) e verifica se o **próprio rei** ficou em xeque. Se ficou, é ilegal.
3. **`scr_roque_ok`**: caso à parte, **não passa** por `scr_lance_legal`. Confere rei/torre na casa inicial e nunca movidos (`mexeu`), casas entre eles vazias, e rei não em xeque nem passando/chegando em casa atacada (testa 3 posições numa cópia).

`scr_em_xeque` reaproveita `scr_mov_valido`: o rei está em xeque se alguma peça inimiga "consegue mover" até a casa do rei. Por isso o rei nunca é capturado em jogo normal.

Os parâmetros de en passant são **opcionais** (`_ep_r = -1, _ep_c = -1`), então chamadas sem eles (como em `scr_em_xeque`) continuam funcionando.

**Fim de jogo:** se a cor da vez não tem nenhum lance legal (`scr_tem_lance == false`), é xeque-mate (se está em xeque) ou afogamento (se não está). Obs.: `scr_tem_lance` não considera roque, e isso não muda o resultado: se o roque é possível, o rei também pode andar 1 casa para o lado (a casa intermediária precisa estar livre e não atacada), e esse lance normal já conta.

## 6. Renderização e tela

- Sala 160×144. A câmera enxerga 160×144 e a **porta do visor** mostra em 640×576 (4×).
- `mouse_x` / `mouse_y` já retornam coordenadas da sala, então o clique funciona com o visor sem conversão extra, desde que a câmera esteja em (0,0).
- Nitidez: `gpu_set_texfilter(false)` no Criar **e** desmarcar *Interpolar cores entre pixels* em **Opções do Jogo → HTML5 → Gráficos**. Desligar a suavização da fonte `fnt_gb`.
- **IMPORTANTE (HTML5), comportamento observado no navegador do autor: o `draw_rectangle` preenchido não pintou a última coluna/linha (`x2`/`y2`), o contorno (`true`) saiu fraco e linhas de 1 px feitas com ele sumiram. A causa exata não foi investigada; a solução abaixo resolveu.** Para bordas, quadrados e marcas usar sempre `retang()` e `contorno()`. `draw_rectangle` preenchido só é usado nos "miolos" das caixas, que ficam 1 px para dentro da borda.
- Ordem de desenho no evento Desenhar: casas e peças → marcas das casas possíveis → contorno da seleção (1 px para dentro da casa) → indicador de turno → contorno duplo do rei em xeque → caixa de fim de jogo → caixa de promoção. Sempre restaurar `draw_set_color(c_white)`, `draw_set_halign(fa_left)` e `draw_set_valign(fa_top)` ao terminar.
- Indicador de turno: quadrado 8×8 na margem esquerda em (4,68)–(11,75). **Vazado = brancas; cheio = pretas.**
- Marcas: ponto 4×4 no centro da casa = lance em casa vazia (inclui en passant e roque); 4 cantinhos 2×2 = captura.
- Texto "XEQUE-MATE / BRANCAS VENCEM": a segunda linha é desenhada em **duas palavras separadas** com `folga` em pixels no lugar do espaço, porque a fonte cortava a frase inteira.

## 7. Exportação e publicação
 
- Exportar: alvo HTML5 → menu **Compilar → Criar Executável**. Gera `index.html`, pasta `html5game/`, `options.ini`, favicon.
- O repositório GitHub contém **somente a versão compilada**, com `index.html` na **raiz**, publicada via GitHub Pages (branch `main`, pasta `/ (root)`).
- O projeto-fonte (`.yyp`) **não** deve ser colocado nesse repositório.
- Abrir `index.html` por duplo clique (`file://`) resulta em **tela em branco**; isso é comportamento do navegador. Testar via GitHub Pages ou servidor local (`python -m http.server 8000`).
- **Mobile:** o canvas do export tem `style` inline (`position: absolute`, `top/left: 50%`, `translate(-50%, -50%)`) e 640×576 fixo, o que cortava as colunas das pontas em celulares. Solução: `datafiles/mobile.css` (Arquivos Incluídos, vai para `html5game/mobile.css` no export) limita o canvas a `min(100vw, 100vh × 640/576)` mantendo a proporção, com `!important` para vencer o `style` inline. O `datafiles/index.html` é o modelo do GameMaker com `<link rel="stylesheet" href="html5game/mobile.css">` no espaço "Custom PreHead". **Verificar após cada export** que o `index.html` da raiz do export contém esse `<link>`. **Status: exibição no mobile confirmada pelo autor.**

## 8. Decisões de projeto (e por quê)

| Decisão | Motivo |
|---|---|
| Um objeto só (`obj_game`) | Menos complexidade; tempo de 1h por sessão |
| Peças como letras (`p`/`P`) em vez de números | Pedido do autor; mais legível e a cor sai de `string_lower` |
| Um sprite com 12 quadros em vez de 12 sprites | Menos assets; desenho = `draw_sprite(spr_pieces, quadro, x, y)` |
| Reuso de `scr_mov_valido` para detectar xeque | Evita duplicar regras |
| Testar lance em **cópia** do tabuleiro | Não corromper o estado real |
| Origem dos sprites em Superior Esquerdo | Desenho e clique alinhados com o canto da casa |
| Parâmetros de en passant opcionais (`= -1`) | Chamadas antigas continuam funcionando sem alteração |
| `finaliza_lance()` como função de instância | O fechamento do lance é usado em 3 lugares (normal, roque, promoção) |
| `estado = 4` para a escolha da promoção | O jogo para antes de trocar o turno; cliques no tabuleiro são ignorados |
| `mexeu[][]` por casa, não por peça | Simples: rei/torre na casa inicial + `false` = nunca se moveram, mesmo se a torre for capturada ali |
| Roque fora do `scr_lance_legal`, com script próprio | O roque move duas peças e tem regras de casas atacadas; tratado no Etapa e em `calcula_marcas` |
| `retang`/`contorno` via `draw_sprite_ext` | `draw_rectangle` não é confiável em pixels exatos no HTML5 |
| Marcas calculadas **uma vez** ao selecionar | Evita 64 testes de lance por quadro no Desenhar |
| `mobile.css` e `index.html` em `datafiles/` | Entram sozinhos em todo export; não precisa editar o `index.html` exportado |
