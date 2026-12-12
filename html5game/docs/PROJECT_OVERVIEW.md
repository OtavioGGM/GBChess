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

- Desenvolvimento em **3 sessões de 1 hora cada** (2 concluídas). O escopo deve ser mantido pequeno.
- O autor é **iniciante em GameMaker/GML**. Soluções devem ser simples e explicadas.
- Tudo deve ser **compatível com HTML5**. Evitar `file_*`, `shader_*`, `os_*` e qualquer função que não funcione na exportação web.
- **No HTML5, `draw_rectangle` não é confiável para pixels exatos** (no navegador do autor ele não pintou `x2`/`y2` quando preenchido). Para bordas, quadrados e marcas usar `retang()` e `contorno()` do `obj_game`.
- Não inventar funções do GameMaker. Em dúvida, usar apenas funções conhecidas e documentadas.

## 3. Prioridades

| Nível | Itens |
|---|---|
| **MAX** | Tabuleiro 8×8, renderização das peças, posicionamento, seleção e movimentação, PvP local, exportação HTML5 funcional |
| **MED** | CPU (engine de xadrez), temas visuais, música |
| **MIN** | Efeito CRT, animações, multiplayer online |

## 4. Funcionalidades atuais (fim da Sessão 2)

- Tabuleiro 8×8 com casas claras/escuras e peças na posição inicial (arte final do autor)
- Seleção por clique (contorno na casa) e movimento por segundo clique
- **Marcação das casas possíveis** da peça selecionada (ponto = lance, cantinhos = captura)
- Regras de movimento de todas as peças
- Alternância de turnos (brancas começam)
- Xeque (rei ganha contorno duplo), xeque-mate e afogamento
- Lances que deixariam o próprio rei em xeque são **recusados**
- **Roque** (curto e longo) com todas as condições
- **En passant**
- **Promoção com escolha** da peça (dama, torre, bispo ou cavalo)
- Texto de fim de jogo e reinício com um clique
- Tela ampliada 4× sem borrado
- Exibição no mobile ajustada via `datafiles/mobile.css` (confirmada pelo autor)

Não implementado: empates por repetição/50 lances/material insuficiente, rotação do tabuleiro, CPU, música, sons, temas, menu, CRT, animações. Ver `TODO.md`.

## 5. Estética

Paleta Game Boy de 5 tons:

| Tom | Hex | RGB (GML `make_color_rgb`) |
|---|---|---|
| Verde muito escuro | `#0F380F` | `(15, 56, 15)` |
| Verde Escuro | `#306230` | `(48, 98, 48)` |
| Verde Médio | `#3E7F3E` | `(62, 127, 62)` |
| Verde Claro | `#8BAC0F` | `(139, 172, 15)` |
| Verde muito claro | `#9BBC0F` | `(155, 188, 15)` |

Observação: as bordas desenhadas por `retang()`/`contorno()` usam `cor_escura = make_color_rgb(80, 145, 80)` aplicada sobre o quadro escuro (`#306230`) do `spr_tiles`, o que resulta em `#0F380F`. Os textos usam `(15, 56, 15)` direto.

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
