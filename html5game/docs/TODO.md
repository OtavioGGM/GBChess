# TODO

Próximas tarefas e problemas conhecidos. Atualizar ao fim de cada sessão. Prioridades: **MAX** > **MED** > **MIN** (ver `PROJECT_OVERVIEW.md`). **Estado: fim da Sessão 3 (versão final do plano de 3 sessões).**

## 0. Concluído

### Sessão 2
- [x] Roque, en passant, escolha na promoção, marcas das casas possíveis, bordas e caixas corrigidas, redesign das peças, mobile (`mobile.css`).

### Sessão 3
- [x] Empate por material insuficiente (`scr_material_insuficiente`, `estado = 5`)
- [x] Refatoração: `executa_lance()` compartilhada entre jogador e CPU
- [x] **CPU de 1 nível** (pretas): material, peça atacada, xeque, xeque-mate em 1, roque, regras de empate
- [x] **Menu** (título → modo → jogo) com 2 JOGADORES / VS CPU / TEMAS
- [x] **Temas** (Clássico, Âmbar, Noite) no menu, lista com nomes + VOLTAR
- [x] **Botões R (reiniciar) e M (voltar ao menu)** na partida
- [x] **Rotação do tabuleiro** no modo 2 jogadores
- [x] Indicador de turno e menu em **cor sólida** (`spr_pixel`, `solido()`), logo em sprite

## 1. Pendências imediatas (não feitas, fora do tempo da Sessão 3)

- [ ] **Exportar e conferir no navegador e no celular** (ver seção 4). Verificar se o `index.html` da raiz ainda tem o `<link>` do `mobile.css`.
- [ ] Rodar o **checklist de regressão** (seção 3), principalmente os itens novos (16 em diante).
- [ ] Testar o HTML5 com a CPU em posições com muitas peças (desempenho de `cpu_joga`).

## 2. Próximas funcionalidades

### Regras do xadrez
- [ ] **Empate por repetição de posição e regra dos 50 lances** (precisam de histórico). Ver `CODE_REFERENCE.md`, seção 13.
- [ ] Empate por material mais amplo (bispo contra bispo de mesma cor, dois cavalos contra rei).
- [ ] Histórico de lances / desfazer (opcional).
- [ ] Texto da vez (não coube: margens de 8 px e fonte maior).

### [MED] CPU
- [ ] **Modo difícil** e níveis de dificuldade. Ideias (nenhuma testada), detalhadas em `CODE_REFERENCE.md`, seção 14:
  - peça própria desprotegida e ameaças do adversário a peças desprotegidas;
  - busca de 2 níveis (minimax), possivelmente dividida em vários quadros;
  - avaliação posicional (tabelas por casa, mobilidade);
  - evitar repetição, abertura;
  - **pesquisar biblioteca** externa de xadrez para HTML5/GML (hipótese, nada verificado).
- [ ] CPU jogar de brancas / escolha da cor no menu.

### [MED] Arte e acabamento
- [ ] **Temas melhores:** hoje só tingem (multiplicam) os sprites; roxo, cinza e Game Boy Pocket de verdade exigem sprites por tema ou shader.
- [ ] Música e sons (compatíveis com HTML5; testar formatos no navegador).
- [ ] Volume no menu (o fluxo planejado previa Modo + Temas + Volume).
- [ ] Lista de temas com mais itens (hoje 3 botões fixos).

### [MIN]
- [ ] Efeito CRT, animações, multiplayer online.
- [ ] Trocar o fundo preto da página por visual similar ao Game Boy.

## 3. Limitações e dívidas técnicas conhecidas

- Sem empate por repetição ou 50 lances. Uma partida pode não terminar.
- Sem histórico de lances nem desfazer.
- **CPU fraca de propósito:** 1 nível; só vê mate em 1; não vê peças próprias desprotegidas nem ameaças a outras peças; sempre joga de pretas. Pode entregar peças que não estão "atacadas" depois do lance mas ficam em ameaça por outra peça.
- Desempenho: `scr_tem_lance` testa todas as peças × 64 casas e `scr_lance_legal` copia o tabuleiro a cada teste. `cpu_joga` faz isso para todos os lances e ainda copia o tabuleiro por lance. Suficiente para 1 nível; **não** para busca mais funda sem dividir em quadros.
- **HTML5:** no navegador do autor, `draw_rectangle` preenchido não pintou `x2`/`y2` e o contorno (`true`) saiu fraco. Para bordas use `retang()`/`contorno()`; para blocos de cor use `solido()`. Os "miolos" das caixas ainda usam `draw_rectangle` 1 px para dentro.
- As caixas de fim de jogo e promoção têm posição fixa: (24,56)–(135,88) e (24,52)–(135,92). Os quadrados de escolha da promoção estão em x = 32, 56, 80, 104 (y 68–83) e **precisam coincidir** entre Etapa e Desenhar.
- Os botões (`btn`, `btn_tema`, `btn_voltar`, `btn_jogo`) são definidos **uma vez** no Criar e usados por Etapa e Desenhar. O botão INICIAR é um array local no Desenhar (`[44, 95, 115, 112]`) e o clique do título aceita **qualquer lugar** da tela.
- "BRANCAS VENCEM" só cabe por causa do desenho em duas palavras com `folga`; se a fonte `fnt_gb` for alterada, ajustar `folga` ou alargar a caixa. Os textos de botões (como "2 JOGADORES") podem cortar se a fonte aumentar.
- Dependências de assets: `fnt_gb`, `spr_pixel`, `spr_logo`, `spr_tiles`, `spr_pieces`. Se algum for apagado ou renomeado, o Desenhar gera erro. O `spr_pixel` precisa ser branco puro opaco.
- O tema só **tinge** os sprites. `spr_logo` não é tingida. A cor das bordas depende do quadro escuro do `spr_tiles` (`aplica_tema` recalcula `cor_escura` assumindo `#306230`; se esse quadro mudar de cor, recalcular).
- Durante a caixa de promoção, o contorno duplo do rei (se a vez estava em xeque) continua desenhado até a escolha, porque `rei_r`/`rei_c` só são recalculados em `finaliza_lance()`.
- Promoção sempre mostra as 4 opções, sem tecla de atalho. A CPU sempre promove para dama.
- Rotação: no modo 2 jogadores o tabuleiro gira a cada lance (também ao fim da partida, para quem perdeu). Não há opção para desligar.
- O `<link>` do `mobile.css` está antes do `<head>` no `datafiles/index.html` (funciona, confirmado, mas não é o ideal; poderia ir para "Custom PreStyle"). Se algum export da raiz vier sem o `<link>`, o modelo não está sendo usado.
- O botão M volta para a escolha de modo (tela 1), não para o título. A partida em andamento é descartada ao escolher um modo (`novo_jogo()`).

## 4. Checklist de teste rápido (regressão)

Rodar após qualquer mudança nas regras:

1. **Mate do pastor:** `e2-e4`, `e7-e5`, bispo para `c4`, qualquer lance preto (`a7-a6`), dama para `h5`, outro lance preto (`a6-a5`), dama captura em `f7` → deve mostrar XEQUE-MATE / BRANCAS VENCEM, e um clique reinicia (em 2 jogadores).
2. **Xeque:** após dar xeque, o rei ganha contorno duplo; lances que não resolvem o xeque não são aceitos.
3. **Peça cravada:** uma peça que protege o rei contra um ataque em linha não pode sair da linha.
4. **Peão:** anda 2 casas só no primeiro lance e com a casa do meio livre; captura só na diagonal; não anda reto sobre outra peça.
5. **Cavalo** é a única peça que salta; torre, bispo e dama **não**.
6. **Turnos:** não é possível selecionar peça do adversário.
7. **Cliques:** com a janela em tamanho normal, a casa clicada é a casa que seleciona (testar também no navegador, com zoom em 100%).
8. **En passant:** `e2-e4`, `a7-a6`, `e4-e5`, `d7-d5`, `e5xd6` → o peão preto de `d5` some. Repetir fazendo um lance qualquer antes de `e5xd6` → deve ser **recusado**. (Com o tabuleiro girando em 2 jogadores, as casas das pretas ficam espelhadas na tela.)
9. **Promoção:** `a2-a4`, `b7-b5`, `a4xb5`, `h7-h6`, `b5-b6`, `h6-h5`, `b6-b7`, `h5-h4`, `b7xa8` → caixa PROMOVER com 4 peças; clicar no tabuleiro não faz nada; escolher uma peça troca o peão e passa o turno; promover para peça que dá xeque mostra o contorno duplo.
10. **Roque curto (brancas):** `e2-e4`, `e7-e5`, `g1-f3`, `b8-c6`, `f1-c4`, `g8-f6`, rei `e1` → `g1`: rei em `g1`, torre em `f1`.
11. **Roque longo (brancas):** `d2-d3`, `d7-d6`, `c1-e3`, `c8-e6`, `b1-c3`, `b8-c6`, `d1-d2`, `d8-d7`, rei `e1` → `c1`: rei em `c1`, torre em `d1`.
12. **Roque, negativos (devem ser recusados):** rei que já se moveu (mesmo voltando), torre que já se moveu, peça entre rei e torre, rei em xeque, casa de passagem ou destino atacada.
13. **Marcas:** peão inicial mostra 2 pontos; cavalo `g1` mostra `f3` e `h3`; captura mostra cantinhos; em xeque só aparecem casas que resolvem; peça cravada não mostra casas fora da linha; rei com roque livre mostra ponto em `g1`/`c1`; en passant mostra ponto na casa vazia atrás do peão.
14. **Visual:** bordas das caixas de fim de jogo e promoção, moldura das 4 peças da promoção centrada, quadrado de seleção menor que a casa, indicador de turno alternando entre bloco claro (brancas) e escuro (pretas), sem textura.
15. **Mobile:** tabuleiro inteiro visível, primeira e última coluna clicáveis, clique caindo na casa certa, e os botões R/M (à direita) tocáveis (Chrome F12 → ícone de celular → Ctrl+F5, e no celular de verdade pelo GitHub Pages).
16. **Empate por material:** posição só com reis e um cavalo/bispo → ao fim do lance aparece EMPATE, e um clique reinicia. Com dama/torre/peão no tabuleiro, **não** deve empatar.
17. **CPU:** em VS CPU, a CPU responde em ~0,5 s; cliques durante a espera são ignorados; ela captura peças soltas e dá xeque-mate em 1 quando existe; promove para dama; executa roque e en passant sem erro.
18. **Reiniciar com CPU:** clicar R durante a espera da CPU zera a partida e a CPU **não** joga em cima do tabuleiro novo.
19. **Menu:** título → INICIAR → modo; 2 JOGADORES e VS CPU iniciam o jogo; TEMAS abre a lista; cada tema aplica na hora e fica marcado; VOLTAR volta ao modo; o tema vale também na partida.
20. **Botões da partida:** R reinicia no mesmo modo; M volta à escolha de modo; funcionam também depois do fim da partida.
21. **Rotação:** em 2 jogadores o tabuleiro gira a cada lance; seleção, marcas, xeque e cliques acompanham; em VS CPU nunca gira.
22. **Hover:** botões do menu e da partida invertem as cores sob o mouse (INICIAR ao contrário).

## 5. Referência rápida de exportação e publicação

1. GameMaker: alvo **HTML5** → **Compilar → Criar Executável**.
2. Extrair o `.zip`. Subir o **conteúdo** (não o zip, não a pasta pai): `index.html`, `html5game/`, `options.ini`, favicon.
3. Git (dentro do repositório clonado):
   ```bash
   rm -rf html5game
   cp -r /caminho/do/novo/export/* .
   git add -A
   git commit -m "Atualiza GBChess"
   git push origin main
   ```
   O `mobile.css` vai dentro de `html5game/` (vem de `datafiles/`), então o `rm -rf html5game` + `cp -r` já o atualiza. Depois do `cp`, confira se o `index.html` tem a linha `<link rel="stylesheet" href="html5game/mobile.css">`.
4. GitHub → Settings → Pages: branch `main`, `/ (root)`. Ctrl+F5 para ignorar cache ao testar.
5. Não colocar o projeto-fonte (`.yyp`) no repositório do site.
