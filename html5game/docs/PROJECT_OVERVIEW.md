# PROJECT_OVERVIEW

> Leia este arquivo primeiro. Ordem de leitura recomendada para uma IA sem contexto prévio:
> `PROJECT_OVERVIEW.md` → `ARCHITECTURE.md` → `CODE_REFERENCE.md` → `TODO.md` → `DEVELOPMENT_LOG.md`.

## 1. O que é

**GBChess** é um jogo de xadrez simples para **2 pessoas no mesmo computador (PvP local)**, com estética de **Game Boy clássico**.

- Engine: **GameMaker** (versão LTS 2026, interface em **português**)
- Linguagem: **GML**
- Plataforma final: **HTML5** (navegador)
- Resolução lógica: **160×144 px**, exibida ampliada 4× (**640×576**) com pixels nítidos
- Artes: feitas exclusivamente pelo autor, direto no editor de sprites do GameMaker (sem Aseprite)
- Autor: Otávio (GitHub: `OtavioGGM`). Repositório: `https://github.com/OtavioGGM/GBChess`

## 2. Restrições de projeto

- Desenvolvimento em **3 sessões de 1 hora cada** (3 concluídas; plano encerrado). O escopo deve ser mantido pequeno.
- O autor é **iniciante em GameMaker/GML**. Soluções devem ser simples e explicadas.
- Tudo deve ser **compatível com HTML5**. Evitar `file_*`, `shader_*`, `os_*` e qualquer função que não funcione na exportação web.
- **No HTML5, `draw_rectangle` não é confiável para pixels exatos** (no navegador do autor ele não pintou `x2`/`y2` quando preenchido). Para bordas e marcas usar `retang()` e `contorno()` do `obj_game`; para blocos de cor sólida usar `solido()` (o `spr_tiles` tem textura, então não serve de preenchimento).
- Não inventar funções do GameMaker. Em dúvida, usar apenas funções conhecidas e documentadas.

## 3. Prioridades

| Nível | Itens |
|---|---|
| **MAX** | Tabuleiro 8×8, renderização das peças, posicionamento, seleção e movimentação, PvP local, exportação HTML5 funcional |
| **MED** | CPU (engine de xadrez), temas visuais, música |
| **MIN** | Efeito CRT, animações, multiplayer online |

## 4. Funcionalidades atuais (fim da Sessão 3)

- **Menu:** título → escolha de modo (**2 JOGADORES**, **VS CPU**, **TEMAS**) → partida. Logo em sprite (`spr_logo`).
- **Temas** (Clássico, Âmbar, Noite) escolhidos numa lista no menu, com botão VOLTAR
- Tabuleiro 8×8 com casas claras/escuras e peças na posição inicial (arte final do autor)
- Seleção por clique (contorno na casa) e movimento por segundo clique
- **Marcação das casas possíveis** da peça selecionada (ponto = lance, cantinhos = captura)
- Regras de movimento de todas as peças
- Alternância de turnos (brancas começam), indicador de turno em bloco sólido (claro = brancas, escuro = pretas)
- Xeque (rei ganha contorno duplo), xeque-mate e afogamento
- **Empate por material insuficiente** (só reis, ou reis + um bispo/cavalo)
- Lances que deixariam o próprio rei em xeque são **recusados**
- **Roque** (curto e longo), **en passant** e **promoção com escolha** da peça
- **CPU** (pretas), 1 nível: material, peça atacada, xeque, xeque-mate em 1, roque e regras de empate
- **Rotação do tabuleiro** no modo 2 jogadores (gira 180° a cada lance)
- **Botões R (reiniciar) e M (voltar ao menu)** durante a partida
- Texto de fim de jogo e reinício com um clique (no mesmo modo e tema)
- Tela ampliada 4× sem borrado
- Exibição no mobile ajustada via `datafiles/mobile.css` (confirmada pelo autor na Sessão 2; **não reconferida** depois dos botões novos)

Não implementado: empate por repetição e 50 lances, música, sons, CRT, animações, CPU em dificuldades e modo difícil, texto da vez. Ver `TODO.md`. **A Sessão 3 não incluiu novo export nem a regressão completa**; fazer antes de publicar.

## 5. Estética

Paleta Game Boy de 5 tons:

| Tom | Hex | RGB (GML `make_color_rgb`) |
|---|---|---|
| Verde muito escuro | `#0F380F` | `(15, 56, 15)` |
| Verde Escuro | `#306230` | `(48, 98, 48)` |
| Verde Médio | `#3E7F3E` | `(62, 127, 62)` |
| Verde Claro | `#8BAC0F` | `(139, 172, 15)` |
| Verde muito claro | `#9BBC0F` | `(155, 188, 15)` |

Os temas só **tingem** os sprites (`image_blend`); as cores sólidas (`gb_claro`, `gb_escuro`, `gb_texto`) e a cor das bordas são recalculadas por `aplica_tema()`. No tema Clássico os valores são os da tabela. Observação: as bordas desenhadas por `retang()`/`contorno()` usam `cor_escura = make_color_rgb(80, 145, 80)` aplicada sobre o quadro escuro (`#306230`) do `spr_tiles`, o que resulta em `#0F380F`. Os textos usam `(15, 56, 15)` direto.

## 6. Guia para IAs que forem colaborar

O autor definiu este estilo de trabalho. Siga-o:

1. **Idioma:** responder em **português do Brasil**. Usar os **nomes dos menus do GameMaker em português** (ex.: *Navegador de Recursos*, *Salas*, *Objetos*, *Evento Criar*, *Evento Etapa*, *Evento Desenhar*). Os nomes exatos variam por versão, então avisar quando estiver indo de memória e pedir que o autor descreva o que vê se algo não bater.
2. **Passos pequenos.** Não implementar o que não foi pedido. Evitar refatorações desnecessárias.
3. **Formato de cada tarefa:** Objetivo → Passos dentro do GameMaker → Código GML completo → Onde inserir → Como testar → Problemas comuns.
4. **Sempre dizer onde cada coisa fica** (qual objeto, qual evento, qual script, e se o código vai no começo, no final ou substitui o anterior). Quando o mesmo trecho aparece em mais de um lugar (ex.: o Desenhar tem textos em dois blocos), dizer **qual** deles trocar, ou entregar o evento inteiro.
5. **Scripts completos**, nunca trechos soltos que dependam de adivinhação. Para eventos longos (Etapa, Desenhar), preferir entregar o evento inteiro substituindo o anterior.
6. **Explicar brevemente como o código funciona**, pois o autor quer aprender.
7. **Respostas curtas.** O autor tem tempo limitado e costuma responder `S` (deu certo) ou `N` (e o erro). Terminar cada etapa pedindo `S` ou `N`.
8. Se algo for complexo demais para o tempo, avisar e propor uma versão simplificada.
9. Se existir solução mais simples, apresentá-la.
10. **Não afirmar como certo o que é palpite.** Na Sessão 2 um diagnóstico errado (deslocamento de 1 px no `draw_rectangle`) custou várias tentativas. O autor envia prints: olhar a imagem e confirmar a causa antes de propor a correção. Se não der para verificar, dizer que é hipótese.
11. **Manter a documentação em dia** ao fim de cada sessão: `DEVELOPMENT_LOG.md` (nova seção), `TODO.md` e, se o código mudou, `CODE_REFERENCE.md` e `ARCHITECTURE.md`.
