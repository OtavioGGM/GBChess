# ARCHITECTURE

Como os sistemas do GBChess se relacionam. O código completo está em `CODE_REFERENCE.md`. **Estado: fim da Sessão 3 (versão final).**


## 1. Visão geral

Todo o jogo vive em **um único objeto** (`obj_game`), colocado na `Room1`, mais **7 scripts de regras** (funções puras que recebem o tabuleiro e devolvem um resultado). Não há outros objetos, nem físicas, nem colisões.

```
Room1 (160×144, visor 640×576)
 └── obj_game
      ├── Criar     → inicializa tudo (temas, botões, tabuleiro) e define as funções de instância:
      │               aplica_tema, mouse_em, solido, novo_jogo, finaliza_lance, retang, contorno,
      │               calcula_marcas, executa_lance, cpu_material, cpu_joga
      ├── Etapa     → menu (telas 0, 1, 3), botões R/M, CPU, clique no tabuleiro (com rotação)
      └── Desenhar  → menu, casas, peças, marcas, seleção, turno, xeque, caixas de fim/promoção, botões R/M

Scripts (funções):
  scr_mov_valido  ←── scr_em_xeque ←── scr_lance_legal ←── scr_tem_lance
                           ↑                  
                     scr_acha_rei        scr_roque_ok (usa scr_em_xeque)

  scr_material_insuficiente  (independente; só olha as peças)
```

Dependências:
- `scr_em_xeque` usa `scr_acha_rei` e `scr_mov_valido`.
- `scr_lance_legal` usa `scr_mov_valido` e `scr_em_xeque`.
- `scr_tem_lance` usa `scr_lance_legal`.
- `scr_roque_ok` usa `scr_em_xeque`.
- `calcula_marcas` usa `scr_lance_legal` e `scr_roque_ok`.
- `finaliza_lance` usa `scr_em_xeque`, `scr_acha_rei`, `scr_tem_lance` e `scr_material_insuficiente`.
- `cpu_joga` usa `scr_lance_legal`, `scr_roque_ok`, `scr_mov_valido`, `scr_em_xeque`, `scr_tem_lance`, `scr_material_insuficiente`, `cpu_material` e `executa_lance`.

## 2. Assets do projeto

| Tipo | Nome | Detalhes |
|---|---|---|
| Sala | `Room1` | 160×144. Visores ativados. Câmera 160×144 em (0,0). Porta do visor 640×576 em (0,0). Contém uma instância de `obj_game` numa camada de Instâncias |
| Objeto | `obj_game` | Eventos Criar, Etapa, Desenhar |
| Sprite | `spr_tiles` | 16×16, **origem Superior Esquerdo**, 2 quadros: 0 = casa clara (`#9BBC0F`), 1 = casa escura (`#306230`). **Tem textura desenhada.** O quadro 1 também é usado por `retang()` (bordas) e pelo fundo do menu |
| Sprite | `spr_pieces` | 16×16, **origem Superior Esquerdo**, 12 quadros na ordem da string `"pnbrqkPNBRQK"`. Arte final feita pelo autor |
| Sprite | `spr_pixel` | 16×16, origem Superior Esquerdo, **branco puro e liso**. Base do `solido()` (blocos de cor sólida: botões, indicador de turno, caixas do menu) |
| Sprite | `spr_logo` | Logo do jogo (arte do autor), origem Superior Esquerdo, ≤ 160 px de largura. Usada nas telas de menu. Não é tingida pelo tema |
| Fonte | `fnt_gb` | Suavização desligada, tamanho ajustado pelo autor (~9 a 10). Usada em todos os textos |
| Scripts | `scr_mov_valido`, `scr_acha_rei`, `scr_em_xeque`, `scr_lance_legal`, `scr_tem_lance`, `scr_roque_ok`, `scr_material_insuficiente` | Um script por função, com o mesmo nome |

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
`board` é um **array de 8 arrays de 8 strings**. `board[r][c]`: `r` = linha (0 = topo da tela, lado das pretas), `c` = coluna (0 = esquerda). **Na tela do modo 2 jogadores o desenho gira 180° na vez das pretas, mas o `board` não muda.**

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
| `tema` | número | Tema atual: 0 Clássico, 1 Âmbar, 2 Noite |
| `temas_blend` | array de cores | Cor que tinge os sprites em cada tema (branco = original) |
| `tema_blend` | cor | Cor do tema atual. Usada em `draw_sprite_ext` de casas, peças e fundo do menu |
| `gb_claro`, `gb_escuro`, `gb_texto` | cores | Cores sólidas do tema atual (claro `#9BBC0F`, escuro `#306230`, texto `#0F380F` no Clássico). Calculadas por `aplica_tema()` |
| `cor_escura` | cor | Cor das bordas (`retang`/`contorno`), multiplicada pelo quadro escuro do `spr_tiles`. No Clássico `(80,145,80)` resulta em `#0F380F`. Calculada por `aplica_tema()` |
| `tela` | número | 0 título, 1 escolha de modo, 2 jogo, 3 lista de temas |
| `modo_cpu` | booleano | `false` = 2 jogadores, `true` = contra a CPU (que joga de pretas) |
| `cpu_espera` | número | Quadros que faltam para a CPU jogar (30 ≈ 0,5 s a 60 fps) |
| `btn`, `btn_tema`, `btn_voltar`, `btn_jogo` | arrays `[x1,y1,x2,y2]` | Retângulos dos botões (coordenadas inclusivas). **Etapa e Desenhar usam os mesmos arrays** |
| `temas_nome` | array de strings | Nomes mostrados na lista de temas |
| `board` | array 8×8 | Estado do tabuleiro |
| `sel_r`, `sel_c` | número | Casa selecionada; `-1` = nada selecionado |
| `turno_branco` | booleano | `true` = vez das brancas |
| `estado` | número | 0 normal, 1 xeque, 2 xeque-mate, 3 afogamento, 4 aguardando escolha da promoção, **5 empate por material insuficiente** |
| `rei_r`, `rei_c` | número | Casa do rei em xeque para desenhar o contorno; `-1` = nenhum |
| `ep_r`, `ep_c` | número | Casa-alvo de en passant (casa por onde o peão passou no avanço duplo do lance anterior); `-1` = nenhuma. Vale só para o lance imediato |
| `promo_r`, `promo_c` | número | Casa do peão que aguarda escolha de promoção; `-1` = nenhuma |
| `mexeu` | array 8×8 de booleanos | `true` se alguma peça saiu ou chegou naquela casa. Usado só para o roque |
| `marcas` | array de 64 | Casas possíveis da peça selecionada: 0 nada, 1 lance (ponto), 2 captura (cantinhos). Índice = `r * 8 + c` |

### Funções de instância (definidas no Criar)

| Função | O que faz |
|---|---|
| `aplica_tema()` | Recalcula `tema_blend`, `gb_claro`, `gb_escuro`, `gb_texto` e `cor_escura` a partir de `tema` |
| `mouse_em(b)` | `true` se o mouse está dentro do retângulo `b = [x1,y1,x2,y2]` |
| `solido(x1, y1, x2, y2, cor)` | Bloco de **cor sólida** com pixels exatos (`x2`/`y2` inclusos), esticando o `spr_pixel` |
| `novo_jogo()` | Zera a partida (tabuleiro, turno, estado, `mexeu`, `ep`, `promo`, `marcas`) **sem** mexer em `tela`, `modo_cpu` ou `tema`. Chamada no fim do Criar, pelos botões de modo, pelo R e ao fim da partida |
| `finaliza_lance()` | Troca o turno, limpa a seleção, calcula xeque/mate/afogamento/material insuficiente e define `estado`, `rei_r`, `rei_c`. Chamada ao fim de qualquer lance (normal, roque, depois da escolha da promoção) |
| `retang(x1, y1, x2, y2, cor)` | Retângulo com a **cor das bordas** (pixels exatos, `x2`/`y2` inclusos), esticando o quadro escuro do `spr_tiles` |
| `contorno(x1, y1, x2, y2)` | Contorno de 1 px com 4 chamadas de `retang` (`x2`/`y2` inclusos) |
| `calcula_marcas()` | Preenche `marcas` testando as 64 casas para a peça selecionada |
| `executa_lance(r0, c0, r1, c1, auto_dama = false)` | Executa um lance **já validado** (roque, en passant, mover, `mexeu`, novo `ep`, promoção). Com `auto_dama = true` promove para dama sem abrir a caixa |
| `cpu_material(b)` | Saldo de material do ponto de vista das pretas |
| `cpu_joga()` | Escolhe e executa o lance das pretas (1 nível; ver seção 5) |

## 4. Fluxo do jogo e de um clique (eventos Etapa/Desenhar)

```
tela != 2 (menu)
 ├─ tela 0 (título): clique → tela 1
 ├─ tela 1 (modo): 2 JOGADORES / VS CPU → modo_cpu, novo_jogo(), tela = 2
 │                 TEMAS → tela 3
 └─ tela 3 (temas): clique num tema → tema = k, aplica_tema();  VOLTAR → tela 1

tela == 2 (jogo)
 clique no botão R → novo_jogo()            (mesmo modo e tema)
 clique no botão M → tela = 1               (volta à escolha de modo)
 vez da CPU (modo_cpu, pretas, estado 0 ou 1) → conta cpu_espera, depois cpu_joga(); cliques ignorados
 clique esquerdo?
 ├─ estado == 4 (promoção) → só testa clique nas 4 opções; escolheu → troca o peão
 │                            e chama finaliza_lance(); sempre exit
 ├─ estado == 2, 3 ou 5 (fim de jogo) → novo_jogo()
 └─ converte mouse em (r, c) = floor((mouse - offset) / tam);
    se tabuleiro virado (2 jogadores, vez das pretas): r = 7 - r, c = 7 - c
     ├─ fora do tabuleiro → cancela seleção
     ├─ nada selecionado → seleciona se for peça da cor do turno (+ calcula_marcas)
     └─ já selecionado:
         ├─ mesma casa → cancela
         ├─ peça da mesma cor → troca a seleção (+ calcula_marcas)
         ├─ rei andando 2 colunas e scr_roque_ok(...) → executa_lance(...)
         ├─ scr_lance_legal(..., ep_r, ep_c) == true → executa_lance(...)
         └─ lance ilegal → não faz nada (seleção permanece)

executa_lance: roque (move rei e torre, marca mexeu, zera ep, finaliza_lance) ou
               lance normal (remove peão capturado se for en passant, move/captura, marca mexeu,
               define novo ep, promoção → estado = 4 [ou dama direto se auto_dama], senão finaliza_lance)
```

## 5. Validação de lances em camadas

1. **`scr_mov_valido`**: o lance obedece à regra da peça? (formato do movimento, caminho livre, não captura peça da própria cor, **captura en passant** quando recebe `_ep_r`/`_ep_c`). **Não** considera xeque.
2. **`scr_lance_legal`**: além de (1), copia o tabuleiro, faz o lance na cópia (**inclusive remover o peão capturado em en passant**) e verifica se o **próprio rei** ficou em xeque. Se ficou, é ilegal.
3. **`scr_roque_ok`**: caso à parte, **não passa** por `scr_lance_legal`. Confere rei/torre na casa inicial e nunca movidos (`mexeu`), casas entre eles vazias, e rei não em xeque nem passando/chegando em casa atacada (testa 3 posições numa cópia).

`scr_em_xeque` reaproveita `scr_mov_valido`: o rei está em xeque se alguma peça inimiga "consegue mover" até a casa do rei. Por isso o rei nunca é capturado em jogo normal.

Os parâmetros de en passant são **opcionais** (`_ep_r = -1, _ep_c = -1`), então chamadas sem eles (como em `scr_em_xeque`) continuam funcionando.

**Fim de jogo:** se a cor da vez não tem nenhum lance legal (`scr_tem_lance == false`), é xeque-mate (se está em xeque) ou afogamento (se não está). Obs.: `scr_tem_lance` não considera roque, e isso não muda o resultado: se o roque é possível, o rei também pode andar 1 casa para o lado (a casa intermediária precisa estar livre e não atacada), e esse lance normal já conta.

**Fim de jogo:** se a cor da vez não tem nenhum lance legal (`scr_tem_lance == false`), é xeque-mate (se está em xeque) ou afogamento (se não está). Obs.: `scr_tem_lance` não considera roque, e isso não muda o resultado: se o roque é possível, o rei também pode andar 1 casa para o lado (a casa intermediária precisa estar livre e não atacada), e esse lance normal já conta. **Empate por material insuficiente** (`scr_material_insuficiente`): só reis, ou reis + um bispo/cavalo; tem prioridade sobre os outros estados em `finaliza_lance`.

### CPU (`cpu_joga`)
Joga **sempre de pretas**, 1 nível de profundidade. Para cada lance legal (inclui roque), simula numa cópia do tabuleiro e dá uma nota:

| Componente | Peso |
|---|---|
| Saldo de material (peão 1, cavalo/bispo 3, torre 5, dama 9), pretas − brancas | direto |
| Peça movida fica atacada | − valor da peça |
| Xeque | + 0,4 |
| **Xeque-mate** (brancas em xeque e sem lance legal) | + 1000 |
| Roque | + 0,3 |
| Empate (material ou afogamento) estando ganhando (nota ≥ 1) | − 500 |
| Empate estando perdendo (nota ≤ −1) | + 50 |
| Aleatório (desempate) | + 0 a 0,5 |

Promoção entra no material (peão vira dama na cópia, +8) e é executada com `auto_dama = true`. O teste de afogamento só roda com ≤ 5 peças brancas (custo). Limites: só vê mate em 1 lance e o ataque direto à peça movida; não vê peças próprias desprotegidas nem ameaças a outras peças. Ideias futuras em `CODE_REFERENCE.md`, seção 14.

## 6. Renderização e tela

- Sala 160×144. A câmera enxerga 160×144 e a **porta do visor** mostra em 640×576 (4×).
- `mouse_x` / `mouse_y` já retornam coordenadas da sala, então o clique funciona com o visor sem conversão extra, desde que a câmera esteja em (0,0).
- Nitidez: `gpu_set_texfilter(false)` no Criar **e** desmarcar *Interpolar cores entre pixels* em **Opções do Jogo → HTML5 → Gráficos**. Desligar a suavização da fonte `fnt_gb`.
- **IMPORTANTE (HTML5), comportamento observado no navegador do autor: o `draw_rectangle` preenchido não pintou a última coluna/linha (`x2`/`y2`), o contorno (`true`) saiu fraco e linhas de 1 px feitas com ele sumiram. A causa exata não foi investigada; a solução abaixo resolveu.** Para bordas, quadrados e marcas usar sempre `retang()` e `contorno()`; para **blocos de cor sólida** (botões, indicador de turno) usar `solido()`. `draw_rectangle` preenchido só é usado nos "miolos" das caixas de fim de jogo e promoção, que ficam 1 px para dentro da borda.
- **Por que `solido()` e não o tile:** o `spr_tiles` tem textura desenhada, então tudo que o usa para preencher fica texturizado. O `spr_pixel` é branco liso; multiplicado por `gb_claro`/`gb_escuro` dá um bloco de cor uniforme.
- **Temas:** não há shader. O tema é uma cor (`tema_blend`) passada ao `image_blend` de `draw_sprite_ext` para casas, peças e fundo do menu. `aplica_tema()` calcula as cores sólidas e a cor das bordas pela mesma multiplicação. Só escurece/desloca as cores; a logo não é tingida.
- Ordem de desenho no evento Desenhar: menu (se `tela != 2`, com `exit`) → casas e peças → marcas das casas possíveis → contorno da seleção (1 px para dentro da casa) → indicador de turno → contorno duplo do rei em xeque → caixa de fim de jogo → caixa de promoção → botões R/M. Sempre restaurar `draw_set_color(c_white)`, `draw_set_halign(fa_left)` e `draw_set_valign(fa_top)` ao terminar.
- **Rotação (modo 2 jogadores):** `vir = (!modo_cpu && !turno_branco)`. Quando `vir`, as posições de tela usam `7 - r` / `7 - c` (casas, peças, marcas, seleção, rei em xeque) e o clique é invertido do mesmo jeito. O `board` nunca muda; a cor das casas se mantém porque o giro é de 180°.
- Indicador de turno: bloco sólido 8×8 na margem esquerda em (4,68)–(11,75). **Claro (`gb_claro`) = vez das brancas; escuro (`gb_escuro`) = vez das pretas.**
- Botões: claro normal, **invertido** (fundo escuro, texto claro) sob o mouse. O INICIAR é o contrário.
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
| `executa_lance()` como função de instância | O jogador e a CPU executam lances pela mesma função (roque, en passant, promoção ficam em um lugar só) |
| `novo_jogo()` em vez de `game_restart()` | Reiniciar sem perder `tela`, `modo_cpu` e `tema` |
| Menu dentro do `obj_game` (variável `tela`) | Um objeto só; sem sala extra. O Etapa sai (`exit`) enquanto `tela != 2` |
| `spr_pixel` + `solido()` para blocos de cor | O `spr_tiles` tem textura; `draw_rectangle` não é confiável no HTML5 |
| Tema por tingimento (`image_blend`), sem shader | Compatível com HTML5 e simples; limita as paletas possíveis |
| CPU só de pretas, 1 nível | Cabe no tempo e no desempenho do HTML5 (`scr_lance_legal` copia o tabuleiro a cada chamada) |
| Bônus de mate +1000 e empate dependente do material | Faz a CPU achar mate em 1 e não afogar quando está ganhando |
| Rotação só no modo 2 jogadores, só no desenho/clique | `board` intacto; contra a CPU o tabuleiro fica fixo |
| Botões R e M sempre ativos na partida | Reiniciar ou voltar ao menu a qualquer momento (inclusive na vez da CPU) |
