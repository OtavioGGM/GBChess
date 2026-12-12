# TODO

Próximas tarefas e problemas conhecidos. Atualizar ao fim de cada sessão. Prioridades: **MAX** > **MED** > **MIN** (ver `PROJECT_OVERVIEW.md`). **Estado: fim da Sessão 2.**

## 0. Concluído na Sessão 2

- [x] Roque (curto e longo)
- [x] En passant
- [x] Escolha da peça na promoção
- [x] Marcar as casas possíveis da peça selecionada
- [x] Redesign das peças
- [x] Bordas e caixas corrigidas (fim de jogo, promoção, seleção, indicador de turno)
- [x] **Visualização no mobile** (`datafiles/mobile.css` + `datafiles/index.html`). Exibição confirmada pelo autor.
- [x] **Automatizar o `<link>` do `mobile.css`** com `datafiles/index.html` próprio (o `<link>` aponta para `html5game/mobile.css`).

## 1. Próximas funcionalidades

### Regras do xadrez

- [ ] **Empates:** material insuficiente (mais simples; só precisa olhar as peças), repetição de posição e regra dos 50 lances (precisam de histórico). Ver receitas em `CODE_REFERENCE.md`, seção 12.
- [ ] **Rotação do tabuleiro** no modo PvP (opcional).
- [ ] Mostrar de quem é a vez com **texto** além do quadrado indicador (opcional).
- [ ] Histórico de lances / desfazer (opcional).

### [MED] Arte e acabamento

- [ ] Temas visuais (outras paletas, ex.: Game Boy Pocket, roxo, etc.). Sugestão: guardar a paleta em variáveis e trocar as cores. Atenção: `cor_escura` e `retang()` dependem do quadro escuro do `spr_tiles`, então a cor das bordas muda junto com o sprite.
- [ ] Música e sons (compatíveis com HTML5; testar formatos no navegador).
- [ ] Tela de menu antes de iniciar o jogo com fluxo de título -> Modo de jogo (CPU ou VS) + Temas + Volume -> Jogo em si (no modo escolhido).
- [ ] Botão de reiniciar durante a partida.

### [MED] CPU

- [ ] CPU simples. Sugestão de versão simplificada para caber no tempo: gerar todos os lances legais com `scr_lance_legal` (mais `scr_roque_ok` para o rei), avaliar por material (peão 1, cavalo/bispo 3, torre 5, dama 9) e escolher o melhor lance com 1 nível de profundidade, com aleatoriedade entre empates. Depois, se der, 2 níveis (minimax). A CPU precisa executar roque, en passant e promoção (promover sempre para dama), então vale reaproveitar o bloco "Executa o lance" do Etapa numa função. Atenção ao tempo de execução no HTML5: `scr_tem_lance` e `scr_lance_legal` copiam o tabuleiro a cada chamada, então busca profunda será lenta.

### [MIN]

- [ ] Efeito CRT, animações, multiplayer online.
- [ ] Trocar o fundo preto da página por visual similar ao Game Boy

## 2. Limitações e dívidas técnicas conhecidas
 
- Sem empate por repetição, 50 lances ou material insuficiente. Uma partida pode não terminar.
- Sem histórico de lances nem opção de desfazer.
- Sem menu inicial, placar ou botão de reiniciar (só reinicia ao fim da partida, com um clique).
- Desempenho: `scr_tem_lance` testa todas as peças × 64 casas e `scr_lance_legal` copia o tabuleiro a cada teste. `calcula_marcas` faz até 64 testes por seleção. Suficiente para PvP, **não** para busca de CPU profunda.
- O indicador de turno é só um quadrado (vazado = brancas, cheio = pretas), sem texto.
- **HTML5:** no navegador do autor, `draw_rectangle` preenchido não pintou `x2`/`y2` e o contorno (`true`) saiu fraco. Para bordas e quadrados use `retang()`/`contorno()` (definidos no Criar). Os "miolos" das caixas usam `draw_rectangle` 1 px para dentro.
- As caixas de fim de jogo e promoção têm posição fixa: (24,56)–(135,88) e (24,52)–(135,92). Os quadrados de escolha da promoção estão em x = 32, 56, 80, 104 (y 68–83) e **precisam coincidir** entre Etapa e Desenhar.
- "BRANCAS VENCEM" só cabe por causa do desenho em duas palavras com `folga`; se a fonte `fnt_gb` for alterada, ajustar `folga` ou alargar a caixa.
- Dependência de `fnt_gb`: se a fonte for apagada, as linhas `draw_set_font(fnt_gb);` do Desenhar geram erro.
- `cor_escura = make_color_rgb(80, 145, 80)` foi calculada para resultar em `#0F380F` sobre o quadro escuro do `spr_tiles`. Se esse quadro mudar de cor, recalcular.
- O `<link>` do `mobile.css` está antes do `<head>` no `datafiles/index.html` (funciona, confirmado, mas não é o ideal; poderia ir para "Custom PreStyle", dentro do `<head>`). Se algum export da raiz vier sem o `<link>`, o modelo não está sendo usado.
- Durante a caixa de promoção, o contorno duplo do rei (se a vez estava em xeque) continua desenhado até a escolha, porque `rei_r`/`rei_c` só são recalculados em `finaliza_lance()`.
- Promoção sempre mostra as 4 opções (dama, torre, bispo, cavalo), sem tecla de atalho.

## 3. Checklist de teste rápido (regressão)

Rodar após qualquer mudança nas regras:

1. **Mate do pastor:** `e2-e4`, `e7-e5`, bispo para `c4`, qualquer lance preto (`a7-a6`), dama para `h5`, outro lance preto (`a6-a5`), dama captura em `f7` → deve mostrar XEQUE-MATE / BRANCAS VENCEM, e um clique reinicia.
2. **Xeque:** após dar xeque, o rei ganha contorno duplo; lances que não resolvem o xeque não são aceitos.
3. **Peça cravada:** uma peça que protege o rei contra um ataque em linha não pode sair da linha.
4. **Peão:** anda 2 casas só no primeiro lance e com a casa do meio livre; captura só na diagonal; não anda reto sobre outra peça.
5. **Cavalo** é a única peça que salta; torre, bispo e dama **não**.
6. **Turnos:** não é possível selecionar peça do adversário.
7. **Cliques:** com a janela em tamanho normal, a casa clicada é a casa que seleciona (testar também no navegador, com zoom em 100%).
8. **En passant:** `e2-e4`, `a7-a6`, `e4-e5`, `d7-d5`, `e5xd6` → o peão preto de `d5` some. Repetir fazendo um lance qualquer antes de `e5xd6` → deve ser **recusado**.
9. **Promoção:** `a2-a4`, `b7-b5`, `a4xb5`, `h7-h6`, `b5-b6`, `h6-h5`, `b6-b7`, `h5-h4`, `b7xa8` → caixa PROMOVER com 4 peças; clicar no tabuleiro não faz nada; escolher uma peça troca o peão e passa o turno; promover para peça que dá xeque mostra o contorno duplo.
10. **Roque curto (brancas):** `e2-e4`, `e7-e5`, `g1-f3`, `b8-c6`, `f1-c4`, `g8-f6`, rei `e1` → `g1`: rei em `g1`, torre em `f1`.
11. **Roque longo (brancas):** `d2-d3`, `d7-d6`, `c1-e3`, `c8-e6`, `b1-c3`, `b8-c6`, `d1-d2`, `d8-d7`, rei `e1` → `c1`: rei em `c1`, torre em `d1`.
12. **Roque, negativos (devem ser recusados):** rei que já se moveu (mesmo voltando), torre que já se moveu, peça entre rei e torre, rei em xeque, casa de passagem ou destino atacada.
13. **Marcas:** peão inicial mostra 2 pontos; cavalo `g1` mostra `f3` e `h3`; captura mostra cantinhos; em xeque só aparecem casas que resolvem; peça cravada não mostra casas fora da linha; rei com roque livre mostra ponto em `g1`/`c1`; en passant mostra ponto na casa vazia atrás do peão.
14. **Visual:** bordas das caixas de fim de jogo e promoção, moldura das 4 peças da promoção centrada, quadrado de seleção menor que a casa, indicador de turno alternando entre vazado e cheio.
15. **Mobile:** tabuleiro inteiro visível, primeira e última coluna clicáveis, clique caindo na casa certa (Chrome F12 → ícone de celular → Ctrl+F5, e no celular de verdade pelo GitHub Pages).

## 4. Referência rápida de exportação e publicação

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
   O `mobile.css` agora vai dentro de `html5game/` (vem de `datafiles/`), então o `rm -rf html5game` + `cp -r` já o atualiza. Depois do `cp`, confira se o `index.html` tem a linha `<link rel="stylesheet" href="html5game/mobile.css">`.
4. GitHub → Settings → Pages: branch `main`, `/ (root)`. Ctrl+F5 para ignorar cache ao testar.
5. Não colocar o projeto-fonte (`.yyp`) no repositório do site.