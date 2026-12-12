# CODE_REFERENCE

Código GML completo do estado atual (**fim da Sessão 2**), com explicação. Com este arquivo e a lista de assets de `ARCHITECTURE.md` é possível recriar o projeto do zero.

Convenções: peças em letras (minúscula = branca, MAIÚSCULA = preta, `""` = vazia). `board[linha][coluna]`, linha 0 no topo. Detalhes em `ARCHITECTURE.md`.

**Regra de ouro do HTML5:** não use `draw_rectangle` para bordas ou quadrados de 1 px (no navegador do autor ele não pintou `x2`/`y2`; a causa exata não foi investigada). Use `retang()` e `contorno()` definidos no Criar.

---

## 1. `obj_game`: evento Criar

A ordem importa: tudo abaixo do tabuleiro usa `board`, `ep_r`, `mexeu` etc., então as funções ficam **no final**.

```gml
// Pixels nítidos (sem suavização)
gpu_set_texfilter(false);

// Tamanho da casa e posição do tabuleiro na tela
tam = 16;
ox = 16;
oy = 8;

// Ordem dos quadros do spr_pieces (brancas minúsculas, depois pretas maiúsculas)
letras = "pnbrqkPNBRQK";

// Tabuleiro: 8 linhas, cada uma com 8 casas vazias ("")
board = array_create(8);
for (var r = 0; r < 8; r++) {
    board[r] = array_create(8, "");
}

// Fileira de trás (pretas): torre, cavalo, bispo, dama, rei, bispo, cavalo, torre
var fundo = ["R", "N", "B", "Q", "K", "B", "N", "R"];

for (var c = 0; c < 8; c++) {
    board[0][c] = fundo[c];                  // pretas, fileira de trás
    board[1][c] = "P";                       // peões pretos
    board[6][c] = "p";                       // peões brancos
    board[7][c] = string_lower(fundo[c]);    // brancas, fileira de trás
}

// Casa selecionada (-1 = nenhuma)
sel_r = -1;
sel_c = -1;

// De quem é a vez (brancas começam)
turno_branco = true;

// Estado: 0 = normal, 1 = xeque, 2 = xeque-mate, 3 = afogamento, 4 = aguardando promoção
estado = 0;

// Casa do rei em xeque (-1 = nenhum)
rei_r = -1;
rei_c = -1;

// Casa alvo de en passant (-1 = nenhuma)
ep_r = -1;
ep_c = -1;

// Promoção: casa do peão aguardando escolha (-1 = nenhuma)
promo_r = -1;
promo_c = -1;

// Fecha o lance: troca o turno e verifica xeque / mate / afogamento
finaliza_lance = function() {
    turno_branco = !turno_branco;
    sel_r = -1;
    sel_c = -1;

    var em_x = scr_em_xeque(board, turno_branco);
    var tem = scr_tem_lance(board, turno_branco, ep_r, ep_c);

    if (em_x) {
        var rei = scr_acha_rei(board, turno_branco);
        rei_r = rei[0];
        rei_c = rei[1];
    } else {
        rei_r = -1;
        rei_c = -1;
    }

    if (tem) {
        estado = em_x ? 1 : 0;
    } else {
        estado = em_x ? 2 : 3;
    }
};

// Marca das casas onde alguma peça já saiu/chegou (para o roque)
mexeu = array_create(8);
for (var r = 0; r < 8; r++) {
    mexeu[r] = array_create(8, false);
}

// Cor que, multiplicada pelo quadro escuro do spr_tiles (#306230), resulta em #0F380F
cor_escura = make_color_rgb(80, 145, 80);

// Retângulo preenchido com pixels exatos (x2 e y2 INCLUSOS)
retang = function(_x1, _y1, _x2, _y2, _cor) {
    draw_sprite_ext(spr_tiles, 1, _x1, _y1, (_x2 - _x1 + 1) / 16, (_y2 - _y1 + 1) / 16, 0, _cor, 1);
};

// Contorno de 1 px (x2 e y2 inclusos)
contorno = function(_x1, _y1, _x2, _y2) {
    retang(_x1, _y1, _x2, _y1, cor_escura);
    retang(_x1, _y2, _x2, _y2, cor_escura);
    retang(_x1, _y1, _x1, _y2, cor_escura);
    retang(_x2, _y1, _x2, _y2, cor_escura);
};

// Marcas das casas possíveis: 0 = nada, 1 = lance, 2 = captura (índice = r * 8 + c)
marcas = array_create(64, 0);

calcula_marcas = function() {
    for (var i = 0; i < 64; i++) marcas[i] = 0;
    if (sel_r == -1) exit;

    var origem = board[sel_r][sel_c];

    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            if (r == sel_r && c == sel_c) continue;

            var legal = scr_lance_legal(board, sel_r, sel_c, r, c, ep_r, ep_c);

            // Roque: rei anda 2 colunas na mesma linha
            if (!legal && string_lower(origem) == "k" && r == sel_r && abs(c - sel_c) == 2) {
                legal = scr_roque_ok(board, turno_branco, sign(c - sel_c), mexeu);
            }

            if (legal) {
                var en_passant = (string_lower(origem) == "p" && c != sel_c && board[r][c] == "");
                marcas[r * 8 + c] = (board[r][c] != "" || en_passant) ? 2 : 1;
            }
        }
    }
};
```

Notas:
- O comentário de `estado` no seu Criar ainda diz "0 a 3"; vale acrescentar "4 = aguardando promoção".
- `ox = 16` e `oy = 8` centralizam o tabuleiro 128×128 na tela 160×144. `gpu_set_texfilter(false)` fica no **começo** do Criar.
- `finaliza_lance` roda depois de qualquer lance: troca `turno_branco` (que passa a apontar para **quem joga agora**) e testa xeque/mate dessa cor.
- `cor_escura = (80, 145, 80)`: o GameMaker multiplica a cor do quadro pelo `image_blend`, então `#306230 × (80,145,80)/255 ≈ #0F380F`. Se a borda sair com tom errado, ajuste esses 3 valores.
- `retang` estica o quadro escuro (16×16) por `(largura/16, altura/16)`. Isso desenha pixels exatos, sem depender do `draw_rectangle`.
- `calcula_marcas` roda uma vez ao selecionar uma peça; o `continue` pula a casa da própria peça. Não seria um lance legal de qualquer forma (o teste "nunca captura peça da própria cor" do `scr_mov_valido` já recusa), então é só um teste a menos.

---

## 2. `obj_game`: evento Etapa

```gml
if (mouse_check_button_pressed(mb_left)) {

    // Aguardando escolha da promoção
    if (estado == 4) {
        var opcoes = turno_branco ? ["q", "r", "b", "n"] : ["Q", "R", "B", "N"];
        for (var i = 0; i < 4; i++) {
            var sx = 32 + i * 24;
            if (mouse_x >= sx && mouse_x < sx + 16 && mouse_y >= 68 && mouse_y < 84) {
                board[promo_r][promo_c] = opcoes[i];
                promo_r = -1;
                promo_c = -1;
                finaliza_lance();
            }
        }
        exit;
    }

    // Partida terminada: um clique reinicia
    if (estado == 2 || estado == 3) {
        game_restart();
        exit;
    }

    var c = floor((mouse_x - ox) / tam);
    var r = floor((mouse_y - oy) / tam);

    var dentro = (r >= 0 && r < 8 && c >= 0 && c < 8);

    if (!dentro) {
        sel_r = -1;
        sel_c = -1;
    }
    else if (sel_r == -1) {
        var p = board[r][c];
        if (p != "" && ((p == string_lower(p)) == turno_branco)) {
            sel_r = r;
            sel_c = c;
            calcula_marcas();
        }
    }
    else {
        var origem = board[sel_r][sel_c];
        var destino = board[r][c];

        if (r == sel_r && c == sel_c) {
            sel_r = -1;
            sel_c = -1;
        }
        else if (destino != "" && ((destino == string_lower(destino)) == (origem == string_lower(origem)))) {
            sel_r = r;
            sel_c = c;
            calcula_marcas();
        }
        // Roque: rei anda 2 colunas na mesma linha
        else if (string_lower(origem) == "k" && r == sel_r && abs(c - sel_c) == 2
                 && scr_roque_ok(board, turno_branco, sign(c - sel_c), mexeu)) {
            var lado = sign(c - sel_c);
            var col_torre = (lado == 1) ? 7 : 0;

            board[r][c] = origem;
            board[sel_r][sel_c] = "";
            board[r][sel_c + lado] = board[r][col_torre];
            board[r][col_torre] = "";

            mexeu[r][sel_c] = true;
            mexeu[r][c] = true;
            mexeu[r][col_torre] = true;
            mexeu[r][sel_c + lado] = true;

            ep_r = -1;
            ep_c = -1;
            finaliza_lance();
        }
        else if (scr_lance_legal(board, sel_r, sel_c, r, c, ep_r, ep_c)) {
            var eh_peao = (string_lower(origem) == "p");

            // En passant
            if (eh_peao && c != sel_c && destino == "") {
                board[sel_r][c] = "";
            }

            // Executa o lance
            board[r][c] = origem;
            board[sel_r][sel_c] = "";

            // Marca origem e destino como "já movidos" (para o roque)
            mexeu[sel_r][sel_c] = true;
            mexeu[r][c] = true;

            // Novo alvo de en passant
            ep_r = -1;
            ep_c = -1;
            if (eh_peao && abs(r - sel_r) == 2) {
                ep_r = (r + sel_r) / 2;
                ep_c = c;
            }

            // Promoção: espera o jogador escolher a peça
            if ((origem == "p" && r == 0) || (origem == "P" && r == 7)) {
                promo_r = r;
                promo_c = c;
                sel_r = -1;
                sel_c = -1;
                estado = 4;
            } else {
                finaliza_lance();
            }
        }
    }
}
```

Notas:
- `mouse_x`/`mouse_y` são coordenadas da sala (funcionam com visor). `exit` encerra o evento.
- **Ordem dos `else if` importa:** cancelar/trocar seleção → roque → lance normal. O roque vem antes porque o rei andando 2 casas não passa em `scr_lance_legal`.
- O en passant (remover o peão ao lado) precisa vir **antes** de `board[r][c] = origem`, enquanto `destino` ainda está vazio.
- O novo `ep_r`/`ep_c` é calculado a cada lance normal, então só vale para o lance seguinte. O roque zera o `ep`.
- Promoção: o jogo para no `estado = 4` **sem** trocar o turno. A escolha chama `finaliza_lance()`.
- Os 4 quadrados de escolha da promoção estão em `x = 32, 56, 80, 104` (cada um 16×16, y de 68 a 83). Devem coincidir com o Desenhar.

---

## 3. `obj_game`: evento Desenhar

```gml
for (var r = 0; r < 8; r++) {
    for (var c = 0; c < 8; c++) {
        var px = ox + c * tam;
        var py = oy + r * tam;

        // Casa clara ou escura
        draw_sprite(spr_tiles, (r + c) mod 2, px, py);

        // Peça, se houver
        var p = board[r][c];
        if (p != "") {
            var quadro = string_pos(p, letras) - 1;
            draw_sprite(spr_pieces, quadro, px, py);
        }
    }
}

// Marcas das casas possíveis (ponto = lance, cantinhos = captura)
if (sel_r != -1) {
    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            var m = marcas[r * 8 + c];
            if (m == 0) continue;
            var mx = ox + c * tam;
            var my = oy + r * tam;
            if (m == 1) {
                retang(mx + 6, my + 6, mx + 9, my + 9, cor_escura);
            } else {
                retang(mx + 1, my + 1, mx + 2, my + 2, cor_escura);
                retang(mx + tam - 3, my + 1, mx + tam - 2, my + 2, cor_escura);
                retang(mx + 1, my + tam - 3, mx + 2, my + tam - 2, cor_escura);
                retang(mx + tam - 3, my + tam - 3, mx + tam - 2, my + tam - 2, cor_escura);
            }
        }
    }
}

// Contorno na casa selecionada (1 px para dentro da casa)
if (sel_r != -1) {
    var sx = ox + sel_c * tam;
    var sy = oy + sel_r * tam;
    contorno(sx + 1, sy + 1, sx + tam - 2, sy + tam - 2);
}

// Indicador de turno: contorno = brancas, cheio = pretas
if (turno_branco) {
    contorno(4, 68, 11, 75);
} else {
    retang(4, 68, 11, 75, cor_escura);
}

// Rei em xeque: contorno duplo
if (rei_r != -1) {
    var kx = ox + rei_c * tam;
    var ky = oy + rei_r * tam;
    contorno(kx, ky, kx + tam - 1, ky + tam - 1);
    contorno(kx + 1, ky + 1, kx + tam - 2, ky + tam - 2);
}

// Fim de jogo: caixa com mensagem (estados 2 e 3)
if (estado == 2 || estado == 3) {
    // Fundo (miolo) e depois a borda por cima
    draw_set_color(make_color_rgb(155, 188, 15));
    draw_rectangle(25, 57, 135, 88, false);
    draw_set_color(c_white);
    contorno(24, 56, 135, 88);

    draw_set_font(fnt_gb);
    draw_set_color(make_color_rgb(15, 56, 15));
    draw_set_valign(fa_middle);

    if (estado == 2) {
        draw_set_halign(fa_center);
        draw_text(80, 66, "XEQUE-MATE");

        // Segunda linha: duas palavras com folga ajustável no lugar do espaço
        var pal1 = turno_branco ? "PRETAS" : "BRANCAS";
        var pal2 = "VENCEM";
        var folga = 4;   // pixels entre as palavras (diminua se ainda cortar)
        var larg = string_width(pal1) + folga + string_width(pal2);
        var xi = floor(80 - larg / 2);
        draw_set_halign(fa_left);
        draw_text(xi, 78, pal1);
        draw_text(xi + string_width(pal1) + folga, 78, pal2);
    } else {
        draw_set_halign(fa_center);
        draw_text(80, 72, "AFOGAMENTO");
    }

    draw_set_halign(fa_left);
    draw_set_valign(fa_top);
}

// Promoção: caixa com 4 opções
if (estado == 4) {
    var opcoes = turno_branco ? ["q", "r", "b", "n"] : ["Q", "R", "B", "N"];

    draw_set_color(make_color_rgb(155, 188, 15));
    draw_rectangle(25, 53, 135, 92, false);
    draw_set_color(c_white);
    contorno(24, 52, 135, 92);

    draw_set_font(fnt_gb);
    draw_set_color(make_color_rgb(15, 56, 15));
    draw_set_halign(fa_center);
    draw_set_valign(fa_middle);
    draw_text(80, 59, "PROMOVER");
    draw_set_halign(fa_left);
    draw_set_valign(fa_top);
    draw_set_color(c_white);

    for (var i = 0; i < 4; i++) {
        var sx = 32 + i * 24;
        contorno(sx - 1, 67, sx + 16, 84);
        draw_sprite(spr_pieces, string_pos(opcoes[i], letras) - 1, sx, 68);
    }
}

draw_set_color(c_white);
```

Notas:
- `string_pos(p, letras) - 1` converte a letra em quadro do sprite (`string_pos` diferencia maiúscula de minúscula e conta a partir de 1).
- Quem está sem lance perdeu: no xeque-mate, se `turno_branco` é `true`, as pretas vencem.
- Os **miolos** das caixas usam `draw_rectangle(..., false)` 1 px para dentro (25, 57 em vez de 24, 56), e a borda de `contorno` cobre o resto. Assim não depende do `x2`/`y2` do `draw_rectangle`.
- Se o texto de fim de jogo cortar: diminuir `folga`, reduzir `fnt_gb`, ou alargar só essa caixa (ex.: miolo `(9, 57, 151, 88)` e `contorno(8, 56, 151, 88)`).
- Dependência de `fnt_gb`: se a fonte for apagada, apague também os `draw_set_font(fnt_gb);`.

---

## 4. Script `scr_mov_valido`

Pergunta: "esta peça pode ir de (r0,c0) para (r1,c1) segundo as regras de movimento dela?" **Não** considera xeque. Os dois últimos parâmetros (casa de en passant) são opcionais.

```gml
function scr_mov_valido(_b, _r0, _c0, _r1, _c1, _ep_r = -1, _ep_c = -1) {
    var p = _b[_r0][_c0];
    var alvo = _b[_r1][_c1];
    var branca = (p == string_lower(p));
    var tipo = string_lower(p);

    var dr = _r1 - _r0;
    var dc = _c1 - _c0;
    var adr = abs(dr);
    var adc = abs(dc);

    var dir = branca ? -1 : 1;              // sentido do peão
    var linha_inicial = branca ? 6 : 1;     // linha onde o peão começa

    // Nunca captura peça da própria cor
    if (alvo != "" && ((alvo == string_lower(alvo)) == branca)) {
        return false;
    }

    switch (tipo) {
        case "p":
            if (dc == 0 && alvo == "") {
                if (dr == dir) return true;
                if (_r0 == linha_inicial && dr == 2 * dir && _b[_r0 + dir][_c0] == "") return true;
            }
            // Captura na diagonal: peça inimiga OU casa de en passant
            if (adc == 1 && dr == dir) {
                if (alvo != "") return true;
                if (_r1 == _ep_r && _c1 == _ep_c) return true;
            }
            return false;

        case "n":
            return (adr == 1 && adc == 2) || (adr == 2 && adc == 1);

        case "k":
            return (adr <= 1 && adc <= 1);

        case "r":
            if (dr != 0 && dc != 0) return false;
            break;

        case "b":
            if (adr != adc) return false;
            break;

        case "q":
            if (dr != 0 && dc != 0 && adr != adc) return false;
            break;
    }

    // Torre, bispo e dama: o caminho precisa estar livre
    var sr = sign(dr);
    var sc = sign(dc);
    var r = _r0 + sr;
    var c = _c0 + sc;
    while (r != _r1 || c != _c1) {
        if (_b[r][c] != "") return false;
        r += sr;
        c += sc;
    }
    return true;
}
```

Como funciona: peão anda reto só em casa vazia (1 casa, ou 2 a partir da linha inicial com a casa do meio livre) e captura só na diagonal (em peça inimiga ou na casa de en passant). Cavalo e rei são comparações simples (o cavalo ignora o caminho). Torre/bispo/dama primeiro validam o **formato** do movimento (reta, diagonal ou ambos) com `break`, e depois o laço `while` percorre as casas intermediárias exigindo que estejam vazias. Atenção: um movimento "para a mesma casa" (`dr == 0 && dc == 0`) é recusado pelo teste "nunca captura peça da própria cor" do início da função, porque o destino é a própria peça (além disso, o Etapa cancela a seleção antes e `calcula_marcas` pula a casa).

---

## 5. Script `scr_acha_rei`

```gml
function scr_acha_rei(_b, _branca) {
    var alvo = _branca ? "k" : "K";
    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            if (_b[r][c] == alvo) return [r, c];
        }
    }
    return [-1, -1];
}
```

Devolve `[linha, coluna]` do rei da cor pedida, ou `[-1, -1]` se não existir.

---

## 6. Script `scr_em_xeque`

```gml
function scr_em_xeque(_b, _branca) {
    var rei = scr_acha_rei(_b, _branca);
    if (rei[0] == -1) return false;

    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            var q = _b[r][c];
            // Só peças inimigas (cor diferente da do rei)
            if (q != "" && ((q == string_lower(q)) != _branca)) {
                if (scr_mov_valido(_b, r, c, rei[0], rei[1])) return true;
            }
        }
    }
    return false;
}
```

`true` se o rei da cor `_branca` está sendo atacado: alguma peça inimiga "consegue mover" até a casa dele. Não recebe en passant (não é necessário para atacar o rei).

---

## 7. Script `scr_lance_legal`

```gml
function scr_lance_legal(_b, _r0, _c0, _r1, _c1, _ep_r = -1, _ep_c = -1) {
    // Primeiro, o movimento tem que seguir as regras da peça
    if (!scr_mov_valido(_b, _r0, _c0, _r1, _c1, _ep_r, _ep_c)) return false;

    var p = _b[_r0][_c0];

    // Cópia do tabuleiro (para não mexer no original)
    var copia = array_create(8);
    for (var r = 0; r < 8; r++) {
        copia[r] = array_create(8, "");
        for (var c = 0; c < 8; c++) {
            copia[r][c] = _b[r][c];
        }
    }

    // En passant na cópia: peão na diagonal para casa vazia remove o peão ao lado
    if (string_lower(p) == "p" && _c1 != _c0 && _b[_r1][_c1] == "") {
        copia[_r0][_c1] = "";
    }

    // Faz o lance na cópia e vê se o próprio rei fica em xeque
    copia[_r1][_c1] = p;
    copia[_r0][_c0] = "";
    return !scr_em_xeque(copia, p == string_lower(p));
}
```

A **cópia profunda** (linha por linha) é necessária porque arrays aninhados em GML são referências. Copiar só o array externo faria a cópia compartilhar as linhas com o tabuleiro real e corromperia o jogo. O bloco de en passant precisa existir na cópia porque, sem remover o peão capturado, o teste de xeque ficaria errado (ex.: o peão capturado poderia estar protegendo/bloqueando uma linha).

---

## 8. Script `scr_tem_lance`

```gml
function scr_tem_lance(_b, _branca, _ep_r = -1, _ep_c = -1) {
    for (var r0 = 0; r0 < 8; r0++) {
        for (var c0 = 0; c0 < 8; c0++) {
            var p = _b[r0][c0];
            if (p != "" && ((p == string_lower(p)) == _branca)) {
                for (var r1 = 0; r1 < 8; r1++) {
                    for (var c1 = 0; c1 < 8; c1++) {
                        if (scr_lance_legal(_b, r0, c0, r1, c1, _ep_r, _ep_c)) return true;
                    }
                }
            }
        }
    }
    return false;
}
```

`true` se a cor tem pelo menos um lance legal. Força bruta (peças × 64 casas); é chamada uma vez por lance e é rápida o bastante para HTML5. Se `false`: xeque-mate (se em xeque) ou afogamento. O en passant precisa ser repassado porque ele pode ser o único lance legal.

---

## 9. Script `scr_roque_ok`

```gml
function scr_roque_ok(_b, _branca, _lado, _mexeu) {
    // _lado: 1 = roque curto (lado do rei), -1 = roque longo (lado da dama)
    var lin = _branca ? 7 : 0;
    var rei = _branca ? "k" : "K";
    var torre = _branca ? "r" : "R";
    var col_torre = (_lado == 1) ? 7 : 0;

    // Rei e torre nas casas iniciais e nunca movidos
    if (_b[lin][4] != rei || _b[lin][col_torre] != torre) return false;
    if (_mexeu[lin][4] || _mexeu[lin][col_torre]) return false;

    // Casas entre o rei e a torre precisam estar vazias
    var cc = 4 + _lado;
    while (cc != col_torre) {
        if (_b[lin][cc] != "") return false;
        cc += _lado;
    }

    // O rei não pode estar em xeque, nem passar, nem chegar em casa atacada
    for (var i = 0; i <= 2; i++) {
        var copia = array_create(8);
        for (var rr = 0; rr < 8; rr++) {
            copia[rr] = array_create(8, "");
            for (var c2 = 0; c2 < 8; c2++) {
                copia[rr][c2] = _b[rr][c2];
            }
        }
        copia[lin][4] = "";
        copia[lin][4 + i * _lado] = rei;
        if (scr_em_xeque(copia, _branca)) return false;
    }

    return true;
}
```

Como funciona: o rei fica na coluna 4 e a torre na 7 (curto) ou 0 (longo). `_mexeu` diz se alguma peça saiu ou chegou na casa (então rei/torre "nunca se moveram"). O `while` confere as casas entre rei e torre (no roque longo isso inclui a coluna 1, que só a torre atravessa; ela precisa estar vazia, mas pode estar atacada). O `for` testa o rei em 3 posições numa cópia: onde está (`i = 0`, não pode estar em xeque), na casa que atravessa (`i = 1`) e na de destino (`i = 2`). Quem chama já garante `_lado = sign(c - sel_c)` e que o rei anda 2 colunas na mesma linha.

---

## 10. Mobile: `mobile.css` e `index.html` (Arquivos Incluídos)

Os dois ficam em `datafiles/` do projeto GameMaker, então o export os copia para `html5game/`. A ideia é não precisar editar nada à mão a cada export. **Status: exibição no mobile confirmada pelo autor.**

`datafiles/mobile.css`:

```css
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  background: #000 !important;
  overflow: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
}

canvas {
  width: min(100vw, calc(100vh * 640 / 576)) !important;
  height: auto !important;
  aspect-ratio: 640 / 576;
  image-rendering: pixelated !important;
  touch-action: none;
  -webkit-tap-highlight-color: transparent;
}
```

`datafiles/index.html`: é o modelo padrão do GameMaker com duas mudanças: `<html lang="pt-BR">` e, no espaço "Custom PreHead", a linha:

```html
<link rel="stylesheet" href="html5game/mobile.css">
```

O restante (inclusive o `<canvas id="canvas" width="640" height="576" style="position: absolute; top: 50%; ...">`) é o padrão.

Notas:
- O `!important` é necessário porque o `<canvas>` tem `style` inline e o CSS do próprio modelo vem depois do `<link>`.
- A centralização continua vindo do `style` inline do canvas (`position: absolute`, `top/left: 50%`, `translate(-50%, -50%)`). O `display: flex` do `body` é redundante, mas inofensivo.
- A linha do `<link>` está **antes** do `<head>`. Os navegadores toleram isso (criam o `<head>` implícito). Para ficar mais limpo, pode ser movida para o espaço "Custom PreStyle", que fica dentro do `<head>`.
- O caminho é `html5game/mobile.css` porque os Arquivos Incluídos vão para a pasta `html5game/` do export.
- **Verificar após cada export:** o `index.html` **da raiz** do export deve conter a linha do `<link>`. Se não contiver, o modelo não está sendo usado (um `datafiles/index.html` sozinho pode virar apenas `html5game/index.html`). Nesse caso, conferir em Opções do Jogo → HTML5 se existe um campo para apontar o arquivo de index.

---

## 11. Configurações fora do código

| Onde | Configuração |
|---|---|
| `Room1` → Visores e Câmeras | Ativar Visores; Visor 0 visível; Câmera 160×144 em (0,0); Porta do visor 640×576 em (0,0) |
| Opções do Jogo → HTML5 → Gráficos | Desmarcar *Interpolar cores entre pixels* |
| `fnt_gb` | Suavização desligada; tamanho ~9 a 10 (ajustado pelo autor) |
| `spr_tiles`, `spr_pieces` | 16×16; origem Superior Esquerdo |
| Arquivos Incluídos (`datafiles/`) | `mobile.css` e `index.html` (ver seção 10) |

---

## 12. Como estender (receitas curtas)

**Trocar a ordem/arte das peças:** mexer só no sprite e/ou na string `letras`.

**Empate por material insuficiente:** criar `scr_material_insuficiente(_b)` que devolve `true` se só restam reis, rei+bispo/cavalo contra rei, etc. Chamar em `finaliza_lance()` e, se `true`, definir `estado = 3` (ou um estado novo com outra mensagem).

**Repetição e 50 lances:** precisam de histórico. Guardar uma string/array por posição (tabuleiro + turno + `ep` + direitos de roque) e um contador de lances sem captura nem movimento de peão, ambos atualizados no Etapa e conferidos em `finaliza_lance()`.

**CPU:** gerar todos os lances com `scr_lance_legal` (e `scr_roque_ok` para o rei), avaliar por material e escolher o melhor com 1 nível de profundidade. Atenção ao desempenho: `scr_lance_legal` copia o tabuleiro a cada chamada. O roque e a promoção precisam ser tratados ao executar o lance escolhido.

**Rotação do tabuleiro:** inverter `r` ao converter clique e ao desenhar quando `turno_branco` for `false` (cuidado com os `contorno`/`retang` das marcas, que usam `r`/`c` do tabuleiro).
