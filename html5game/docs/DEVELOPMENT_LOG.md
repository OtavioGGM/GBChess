# DEVELOPMENT_LOG

Registro do que foi feito em cada sessão. **Adicione uma nova seção ao fim de cada sessão** (o que foi feito, decisões, problemas encontrados, estado final).

---

## Sessão 1 (1h)

**Objetivo da sessão:** protótipo jogável de PvP local, com tabuleiro, movimento, xeque e exportação HTML5.

### Ordem do que foi feito

1. **Planejamento da arquitetura.** Um objeto principal (`obj_game`), tabuleiro como array 2D, um sprite de peças com 12 quadros, um sprite de casas com 2 quadros, scripts de regras separados.
2. **Preparação do projeto no GameMaker** (LTS 2026, em português): projeto `GBChess` em GML, alvo HTML5, `Room1` em 160×144.
3. **Sprites:** `spr_tiles` (2 quadros) e `spr_pieces` (12 quadros), ambos 16×16 com origem Superior Esquerdo. Começaram como placeholders (quadrados vazados/cheios) e depois o autor desenhou a arte real das peças.
4. **`obj_game` na sala**, rodando sem erro em HTML5.
5. **Etapa 1:** tabuleiro e peças na posição inicial. A primeira versão usava números (0 = vazio, 1–6 brancas, 7–12 pretas).
6. **Troca para letras** a pedido do autor: minúscula = branca, MAIÚSCULA = preta, `""` = vazia. Quadro do sprite = `string_pos(letra, "pnbrqkPNBRQK") - 1`.
7. **Etapa 2:** seleção e movimento por clique, ainda sem regras. Casa selecionada em `sel_r`/`sel_c`, contorno desenhado.
8. **Etapa 3:** `scr_mov_valido` (regras de cada peça), alternância de turnos, promoção automática para dama, indicador de turno na margem.
9. **Etapa 4:** `scr_acha_rei`, `scr_em_xeque`, `scr_lance_legal`, `scr_tem_lance`. Xeque (contorno duplo no rei), xeque-mate, afogamento, caixa de fim de jogo com texto (`fnt_gb`) e reinício por clique (`game_restart`).
10. **Texto:** ajuste do tamanho da fonte `fnt_gb` (reduzir para 6 a 8).
11. **Tela maior e nítida:** visor 640×576 (câmera 160×144), `gpu_set_texfilter(false)`, desmarcar interpolação nas Opções do Jogo (HTML5), suavização da fonte desligada.
12. **Exportação HTML5 e GitHub:** export gerado, repositório `OtavioGGM/GBChess`, publicação via GitHub Pages iniciada.
13. **Documentação:** README e estes arquivos em `docs/`.

### Decisões importantes

- Tudo em um único objeto, sem objetos por peça.
- Peças como letras em vez de números.
- Lance testado numa **cópia** do tabuleiro (cópia linha por linha).
- Roque, en passant e CPU ficaram **de fora** por tempo.
- Promoção sempre para dama.

### Problemas encontrados

| Problema | Situação |
|---|---|
| Terminal: `git clone` dentro de uma pasta chamada `GBChess` criou `GBChess/GBChess` (repositório vazio), e o commit falhou com "nothing to commit" / "src refspec main does not match any" | Causa: os arquivos do export não estavam dentro do repositório clonado. Solução: copiar o **conteúdo** do export para dentro do repositório antes de `git add`/`commit`/`push` |
| `index.html` abre em branco | **Resolvido.** O export estava correto. Abrir por `file://` (duplo clique) é bloqueado pelo navegador, então o jogo deve ser aberto por servidor local ou GitHub Pages |

### Estado ao fim da sessão

- **Funciona no editor do GameMaker:** tabuleiro, peças com arte real, seleção, movimentos de todas as peças, turnos, xeque, xeque-mate, afogamento, regra de não ficar em xeque, texto de fim de jogo, reinício.
- **Funciona no navegador (HTML5):** o `index.html` do export abre e o jogo roda. O problema da tela em branco foi resolvido.
- **Pendente:** nada bloqueando. Só conferir, a cada novo export, se o jogo continua abrindo pelo link do GitHub Pages (lembrar do Ctrl+F5 para ignorar o cache).
- **Não implementado:** roque, en passant, escolha na promoção, empates por repetição/50 lances/material insuficiente, rotação do tabuleiro, CPU, música, sons, temas, CRT, animações.

---

## Sessão 2 (1h) — 2026-12-11

**Objetivo da sessão:** fechar as regras do PvP (en passant, promoção com escolha, roque), corrigir o visual das caixas, preparar o mobile e marcar as casas possíveis.

### Ordem do que foi feito

1. **En passant.** Variáveis `ep_r`/`ep_c` (casa por onde o peão passou no avanço duplo). `scr_mov_valido`, `scr_lance_legal` e `scr_tem_lance` ganharam os parâmetros opcionais `_ep_r = -1, _ep_c = -1`. A cópia do `scr_lance_legal` também remove o peão capturado, para o teste de xeque ficar correto.
2. **Escolha na promoção.** Novo `estado = 4` (aguardando escolha). Caixa "PROMOVER" com dama, torre, bispo e cavalo clicáveis. O fechamento do lance virou a função de instância `finaliza_lance()` (troca turno, recalcula xeque/mate/afogamento).
3. **Correção do descentramento da promoção.** Primeiras tentativas (deslocar a moldura 1 px, depois outra conta) falharam porque o diagnóstico estava errado. Causa real: ver "Problemas" (`draw_rectangle` no HTML5).
4. **Roque (curto e longo).** Matriz `mexeu[linha][coluna]` marca casas onde alguma peça saiu ou chegou. Script novo `scr_roque_ok(_b, _branca, _lado, _mexeu)`. O Etapa executa o roque antes do teste de lance normal.
5. **Bordas e caixas.** `retang()` e `contorno()` (pixels exatos via `draw_sprite_ext` do quadro escuro do `spr_tiles`). Bordas nas caixas de mensagem, moldura escura nas 4 peças da promoção, indicador de turno refeito, contorno de seleção 1 px para dentro da casa.
6. **Texto de fim de jogo.** "BRANCAS VENCEM" cortava na fonte maior; as duas palavras passaram a ser desenhadas separadas, com `folga` em pixels no lugar do espaço. Afogamento mostra só "AFOGAMENTO".
7. **Arte atualizada** pelo autor (peças).
8. **Mobile.** Opção de escala do GameMaker não resolveu. Criados `datafiles/mobile.css` e `datafiles/index.html` (Arquivos Incluídos) para o canvas caber na tela do celular sem editar o `index.html` exportado a cada export (ver pendências).
9. **Casas possíveis.** `marcas[64]` e `calcula_marcas()` (chamada ao selecionar uma peça). Ponto = lance, cantinhos = captura. Inclui en passant e roque.
10. **Documentação** (`ARCHITECTURE.md`, `CODE_REFERENCE.md`, `TODO.md`, `PROJECT_OVERVIEW.md` e este log) atualizada para o estado da Sessão 2.

### Decisões importantes

- Parâmetros opcionais (`= -1`) para as chamadas antigas continuarem funcionando.
- Marcas calculadas uma vez ao selecionar, não a cada quadro do Desenhar.
- Roque tratado fora do `scr_lance_legal` (script próprio + bloco no Etapa + `calcula_marcas`).
- `mexeu` por casa (não por peça).
- CSS do mobile em arquivo separado (`mobile.css`) e `index.html` modelo, ambos em `datafiles/`, para entrarem sozinhos em todo export.
- Regra de projeto: **não usar `draw_rectangle` para bordas/pixels exatos no HTML5**; usar `retang()`/`contorno()`.

### Problemas encontrados

| Problema | Situação |
|---|---|
| No HTML5, `draw_rectangle` **preenchido se comportou como se não pintasse a última coluna/linha** (`x2`/`y2`; causa exata não investigada), e o contorno (`true`) saiu fraco. Linhas de 1 px feitas com ele somem. Isso causava a moldura "off-center" da promoção e bordas ausentes nas caixas | Resolvido: `retang()` estica o quadro escuro do `spr_tiles` com `draw_sprite_ext` (x2/y2 inclusos). `contorno()` usa 4 `retang` |
| Fim de jogo estava com `estado >= 2`, o que incluía a promoção (`estado == 4`) | Resolvido: agora `estado == 2 \|\| estado == 3` |
| `BRANCAS VENCEM` cortado com a fonte 10 | Resolvido com palavras separadas e `folga` |
| Opção de escala do GameMaker não resolveu o mobile (canvas 640×576 fixo com `style` inline) | Contornado com `mobile.css` |
| O `index.html` é regerado a cada export, apagando qualquer edição | Contornado com `datafiles/index.html` contendo o `<link>` para `html5game/mobile.css`. |

### Estado ao fim da sessão

- **Funciona (confirmado pelo autor):** en passant, promoção com escolha, roque, bordas e caixas corrigidas, texto de fim de jogo, casas possíveis, arte atualizada, exibição no mobile (`mobile.css`).
- **Não implementado:** empates (repetição, 50 lances, material insuficiente), rotação do tabuleiro, CPU, música, sons, temas, menu, CRT, animações.

---

## Sessão 3

_(a preencher)_
