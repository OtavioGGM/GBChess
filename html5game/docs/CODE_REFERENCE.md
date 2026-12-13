# CODE_REFERENCE

Código GML completo do estado atual (**fim da Sessão 3 (versão final)**), com explicação. Com este arquivo e a lista de assets de `ARCHITECTURE.md` é possível recriar o projeto do zero.

Convenções: peças em letras (minúscula = branca, MAIÚSCULA = preta, `""` = vazia). `board[linha][coluna]`, linha 0 no topo. Detalhes em `ARCHITECTURE.md`.

**Regra de ouro do HTML5:** não use `draw_rectangle` para bordas ou quadrados de 1 px (no navegador do autor ele não pintou `x2`/`y2`; a causa exata não foi investigada). Use `retang()` e `contorno()` definidos no Criar (borda) ou `solido()` (cor sólida lisa, usa o `spr_pixel`).

---


## 1. `obj_game`: evento Criar

A ordem importa: `novo_jogo()` precisa ser a **última linha**, porque usa tudo que vem antes. O bloco de temas (`aplica_tema`) precisa vir antes de qualquer função que use `gb_claro`, `gb_escuro`, `gb_texto` ou `cor_escura`.

```gml
// Pixels nítidos (sem suavização)
gpu_set_texfilter(false);

// Tamanho da casa e posição do tabuleiro na tela
tam = 16;
ox = 16;
oy = 8;

// Ordem dos quadros do spr_pieces (brancas minúsculas, depois pretas maiúsculas)
letras = "pnbrqkPNBRQK";

// ===== TEMAS =====
// Cada tema é uma cor que tinge (multiplica) os sprites. O primeiro (branco) é o Clássico
tema = 0;
temas_blend = [
    c_white,                       // 0 Clássico
    make_color_rgb(255, 150, 255), // 1 Âmbar
    make_color_rgb(150, 150, 150)  // 2 Noite
];

// Recalcula todas as cores a partir do tema atual
aplica_tema = function() {
    tema_blend = temas_blend[tema];
    var br = color_get_red(tema_blend);
    var bg = color_get_green(tema_blend);
    var bb = color_get_blue(tema_blend);

    // Cores sólidas = cor do tile tingida
    gb_claro = make_color_rgb(round(155 * br / 255), round(188 * bg / 255), round(15 * bb / 255));
    gb_escuro = make_color_rgb(round(48 * br / 255), round(98 * bg / 255), round(48 * bb / 255));
    gb_texto = make_color_rgb(round(15 * br / 255), round(56 * bg / 255), round(15 * bb / 255));

    // Cor das bordas (retang/contorno), multiplicada pelo quadro escuro #306230 do spr_tiles
    cor_escura = make_color_rgb(min(255, round(15 * br / 48)), min(255, round(56 * bg / 98)), min(255, round(15 * bb / 48)));
};
aplica_tema();

// Menu: 0 = título, 1 = escolha do modo, 2 = jogo, 3 = lista de temas
tela = 0;
modo_cpu = false;     // false = 2 jogadores, true = CPU (joga de pretas)
cpu_espera = 30;      // quadros de espera antes da CPU jogar

// Botões da tela de modo: [x1, y1, x2, y2] inclusivos. 0 = 2 jogadores, 1 = CPU, 2 = temas
btn = [
    [32, 54, 127, 71],
    [32, 77, 127, 94],
    [32, 100, 127, 117]
];

// Tela de temas: um botão por tema + voltar
btn_tema = [
    [32, 54, 127, 69],
    [32, 73, 127, 88],
    [32, 92, 127, 107]
];
btn_voltar = [32, 116, 127, 131];
temas_nome = ["CLASSICO", "AMBAR", "NOITE"];

// Botões da partida (margem direita): 0 = reiniciar, 1 = voltar ao menu
btn_jogo = [
    [146, 8, 157, 19],
    [146, 22, 157, 33]
];

// true se o mouse está dentro do botão b
mouse_em = function(_b) {
    return (mouse_x >= _b[0] && mouse_x <= _b[2] && mouse_y >= _b[1] && mouse_y <= _b[3]);
};

// Bloco de COR SÓLIDA com pixels exatos (x2 e y2 INCLUSOS). Usa o spr_pixel (branco liso)
solido = function(_x1, _y1, _x2, _y2, _cor) {
    draw_sprite_ext(spr_pixel, 0, _x1, _y1, (_x2 - _x1 + 1) / 16, (_y2 - _y1 + 1) / 16, 0, _cor, 1);
};

// Zera a partida (tabuleiro, turno, estado...) sem reiniciar o jogo
novo_jogo = function() {
    board = array_create(8);
    for (var r = 0; r < 8; r++) {
        board[r] = array_create(8, "");
    }

    var fundo = ["R", "N", "B", "Q", "K", "B", "N", "R"];
    for (var c = 0; c < 8; c++) {
        board[0][c] = fundo[c];
        board[1][c] = "P";
        board[6][c] = "p";
        board[7][c] = string_lower(fundo[c]);
    }

    sel_r = -1;
    sel_c = -1;
    turno_branco = true;
    estado = 0;     // 0 normal, 1 xeque, 2 mate, 3 afogamento, 4 promoção, 5 empate (material)
    rei_r = -1;
    rei_c = -1;
    ep_r = -1;
    ep_c = -1;
    promo_r = -1;
    promo_c = -1;

    mexeu = array_create(8);
    for (var r2 = 0; r2 < 8; r2++) {
        mexeu[r2] = array_create(8, false);
    }

    marcas = array_create(64, 0);
    cpu_espera = 30;
};

// Fecha o lance: troca o turno e verifica xeque / mate / afogamento / empate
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

    // Empate por material insuficiente
    if (scr_material_insuficiente(board)) {
        estado = 5;
        rei_r = -1;
        rei_c = -1;
    }
};

// Retângulo com a cor das bordas, pixels exatos (x2 e y2 INCLUSOS). Estica o quadro escuro do spr_tiles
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

// Executa um lance JÁ VALIDADO (normal, roque, en passant, promoção)
// _auto_dama = true: promove para dama sem abrir a caixa de escolha (usado pela CPU)
executa_lance = function(_r0, _c0, _r1, _c1, _auto_dama = false) {
    var origem = board[_r0][_c0];
    var destino = board[_r1][_c1];

    // Roque: rei anda 2 colunas na mesma linha
    if (string_lower(origem) == "k" && _r0 == _r1 && abs(_c1 - _c0) == 2) {
        var lado = sign(_c1 - _c0);
        var col_torre = (lado == 1) ? 7 : 0;

        board[_r1][_c1] = origem;
        board[_r0][_c0] = "";
        board[_r1][_c0 + lado] = board[_r1][col_torre];
        board[_r1][col_torre] = "";

        mexeu[_r1][_c0] = true;
        mexeu[_r1][_c1] = true;
        mexeu[_r1][col_torre] = true;
        mexeu[_r1][_c0 + lado] = true;

        ep_r = -1;
        ep_c = -1;
        finaliza_lance();
        return;
    }

    var eh_peao = (string_lower(origem) == "p");

    // En passant: remove o peão capturado (antes de mover, com o destino ainda vazio)
    if (eh_peao && _c1 != _c0 && destino == "") {
        board[_r0][_c1] = "";
    }

    // Move a peça
    board[_r1][_c1] = origem;
    board[_r0][_c0] = "";

    // Origem e destino passam a contar como "já movidos" (para o roque)
    mexeu[_r0][_c0] = true;
    mexeu[_r1][_c1] = true;

    // Novo alvo de en passant (só vale para o lance seguinte)
    ep_r = -1;
    ep_c = -1;
    if (eh_peao && abs(_r1 - _r0) == 2) {
        ep_r = (_r1 + _r0) / 2;
        ep_c = _c1;
    }

    // Promoção
    if ((origem == "p" && _r1 == 0) || (origem == "P" && _r1 == 7)) {
        if (_auto_dama) {
            board[_r1][_c1] = (origem == "p") ? "q" : "Q";
            finaliza_lance();
        } else {
            promo_r = _r1;
            promo_c = _c1;
            sel_r = -1;
            sel_c = -1;
            estado = 4;
        }
    } else {
        finaliza_lance();
    }
};

// Material no tabuleiro do ponto de vista das PRETAS (pretas somam, brancas subtraem)
cpu_material = function(_b) {
    var tab = [1, 3, 3, 5, 9, 0];   // p n b r q k
    var soma = 0;
    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            var p = _b[r][c];
            if (p == "") continue;
            var v = tab[string_pos(string_lower(p), "pnbrqk") - 1];
            if (p == string_lower(p)) soma -= v; else soma += v;
        }
    }
    return soma;
};

// Escolhe e executa o lance das pretas
cpu_joga = function() {
    var tab = [1, 3, 3, 5, 9, 0];
    var melhor = -9999;
    var b_r0 = -1, b_c0 = -1, b_r1 = -1, b_c1 = -1;

    for (var r0 = 0; r0 < 8; r0++) {
        for (var c0 = 0; c0 < 8; c0++) {
            var p = board[r0][c0];
            if (p == "" || p == string_lower(p)) continue;   // só peças pretas

            for (var r1 = 0; r1 < 8; r1++) {
                for (var c1 = 0; c1 < 8; c1++) {
                    var ok = scr_lance_legal(board, r0, c0, r1, c1, ep_r, ep_c);

                    // Roque
                    if (!ok && string_lower(p) == "k" && r1 == r0 && abs(c1 - c0) == 2) {
                        ok = scr_roque_ok(board, false, sign(c1 - c0), mexeu);
                    }
                    if (!ok) continue;

                    // Cópia do tabuleiro para simular o lance
                    var cp = array_create(8);
                    for (var i = 0; i < 8; i++) {
                        cp[i] = array_create(8, "");
                        for (var j = 0; j < 8; j++) cp[i][j] = board[i][j];
                    }

                    // En passant na cópia
                    if (p == "P" && c1 != c0 && board[r1][c1] == "") cp[r0][c1] = "";

                    cp[r1][c1] = p;
                    cp[r0][c0] = "";
                    if (p == "P" && r1 == 7) cp[r1][c1] = "Q";   // promoção para dama

                    var nota = cpu_material(cp);

                    // Se a peça movida fica atacada pelas brancas, desconta o valor dela
                    var atacada = false;
                    for (var a = 0; a < 8 && !atacada; a++) {
                        for (var d = 0; d < 8 && !atacada; d++) {
                            var q = cp[a][d];
                            if (q != "" && q == string_lower(q)) {
                                if (scr_mov_valido(cp, a, d, r1, c1)) atacada = true;
                            }
                        }
                    }
                    if (atacada) {
                        nota -= tab[string_pos(string_lower(cp[r1][c1]), "pnbrqk") - 1];
                    }

                    nota += random(0.5);   // desempate aleatório

                    // ----- Incentivos (ordem: mate > empate se perdendo > promoção/captura > xeque > roque) -----
                    var em_x = scr_em_xeque(cp, true);   // brancas em xeque?

                    // EP que o lance cria (para testar se as brancas têm lance)
                    var novo_ep_r = -1;
                    var novo_ep_c = -1;
                    if (p == "P" && r1 - r0 == 2) {
                        novo_ep_r = (r0 + r1) / 2;
                        novo_ep_c = c1;
                    }

                    // Quantas peças brancas restam (afogamento só é plausível com poucas)
                    var n_brancas = 0;
                    for (var a2 = 0; a2 < 8; a2++) {
                        for (var d2 = 0; d2 < 8; d2++) {
                            var q2 = cp[a2][d2];
                            if (q2 != "" && q2 == string_lower(q2)) n_brancas++;
                        }
                    }

                    if (em_x) {
                        nota += 0.4;                                    // xeque
                        if (!scr_tem_lance(cp, true, novo_ep_r, novo_ep_c)) nota += 1000;   // xeque-mate
                    } else {
                        var empate = scr_material_insuficiente(cp);
                        if (!empate && n_brancas <= 5) {
                            empate = !scr_tem_lance(cp, true, novo_ep_r, novo_ep_c);        // afogamento
                        }
                        if (empate) {
                            if (nota >= 1) nota -= 500;         // ganhando: evita empatar
                            else if (nota <= -1) nota += 50;    // perdendo: procura empatar
                        }
                    }

                    // Roque
                    if (p == "K" && abs(c1 - c0) == 2) nota += 0.3;

                    if (nota > melhor) {
                        melhor = nota;
                        b_r0 = r0; b_c0 = c0; b_r1 = r1; b_c1 = c1;
                    }
                }
            }
        }
    }

    cpu_espera = 30;
    if (b_r0 != -1) executa_lance(b_r0, b_c0, b_r1, b_c1, true);
};

// Cria a primeira partida (precisa ser a ÚLTIMA linha do Criar)
novo_jogo();
```

Notas:
- `novo_jogo()` recria `board`, `mexeu`, `marcas` e zera `estado`, `ep`, `promo`, `rei`. Não mexe em `tela`, `modo_cpu` nem `tema`, então reiniciar mantém o modo e o tema.
- `aplica_tema()` calcula `gb_claro`, `gb_escuro`, `gb_texto` e `cor_escura` multiplicando a cor-base do tile pela cor do tema (`temas_blend`). No Clássico (branco) os valores são os originais: `gb_claro = (155,188,15)`, `gb_escuro = (48,98,48)`, `gb_texto = (15,56,15)`, `cor_escura = (80,145,80)`.
- `solido()` usa o `spr_pixel` (branco liso 16×16). `retang()`/`contorno()` continuam usando o quadro escuro do `spr_tiles` (cor das bordas).
- `finaliza_lance` roda depois de qualquer lance: troca `turno_branco` (que passa a apontar para **quem joga agora**) e testa xeque/mate dessa cor. O teste de material insuficiente vem por último e sobrescreve o `estado`.
- `executa_lance` **não valida**: quem chama (Etapa ou CPU) garante que o lance é legal. Com `_auto_dama = true` a promoção vira dama e fecha o lance na hora.
- **CPU (`cpu_joga`):** joga sempre de pretas, 1 nível. Nota = saldo de material depois do lance (peão 1, cavalo/bispo 3, torre 5, dama 9) menos o valor da peça movida se ela ficar atacada, mais aleatoriedade (< 0,5). Bônus: xeque +0,4, **xeque-mate +1000**, roque +0,3. Empate (material ou afogamento): se a CPU está ganhando (nota ≥ 1) −500, se está perdendo (nota ≤ −1) +50. O teste de afogamento só roda com 5 ou menos peças brancas, para não pesar no HTML5.
- Limites da CPU: só enxerga mate em 1 lance e ataques diretos à peça movida. Não vê peças próprias desprotegidas, nem ameaças do adversário a outras peças.

## 2. `obj_game`: evento Etapa

```gml
// ===== MENU =====
if (tela != 2) {
    if (mouse_check_button_pressed(mb_left)) {
        if (tela == 0) {
            tela = 1;
        }
        else if (tela == 1) {
            if (mouse_em(btn[0])) {
                modo_cpu = false;
                novo_jogo();
                tela = 2;
            }
            else if (mouse_em(btn[1])) {
                modo_cpu = true;
                novo_jogo();
                tela = 2;
            }
            else if (mouse_em(btn[2])) {
                tela = 3;
            }
        }
        else if (tela == 3) {
            for (var k = 0; k < 3; k++) {
                if (mouse_em(btn_tema[k])) {
                    tema = k;
                    aplica_tema();
                }
            }
            if (mouse_em(btn_voltar)) tela = 1;
        }
    }
    exit;
}

// ===== JOGO =====
// Botões da partida (sempre ativos): R reinicia, M volta ao menu
if (mouse_check_button_pressed(mb_left)) {
    if (mouse_em(btn_jogo[0])) {
        novo_jogo();
        exit;
    }
    if (mouse_em(btn_jogo[1])) {
        tela = 1;
        exit;
    }
}

// Vez da CPU (pretas)? Só vale com a partida em andamento (estado 0 ou 1)
var vez_cpu = (modo_cpu && !turno_branco && (estado == 0 || estado == 1));

if (vez_cpu) {
    cpu_espera--;
    if (cpu_espera <= 0) cpu_joga();
}

if (mouse_check_button_pressed(mb_left) && !vez_cpu) {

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

    // Partida terminada: um clique começa outra (mesmo modo)
    if (estado == 2 || estado == 3 || estado == 5) {
        novo_jogo();
        exit;
    }

    var c = floor((mouse_x - ox) / tam);
    var r = floor((mouse_y - oy) / tam);

    // Tabuleiro virado (2 jogadores, vez das pretas): inverte o clique
    var vir = (!modo_cpu && !turno_branco);
    if (vir) {
        r = 7 - r;
        c = 7 - c;
    }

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
        // Roque
        else if (string_lower(origem) == "k" && r == sel_r && abs(c - sel_c) == 2
                 && scr_roque_ok(board, turno_branco, sign(c - sel_c), mexeu)) {
            executa_lance(sel_r, sel_c, r, c);
        }
        // Lance normal
        else if (scr_lance_legal(board, sel_r, sel_c, r, c, ep_r, ep_c)) {
            executa_lance(sel_r, sel_c, r, c);
        }
    }
}
```

Notas:
- `mouse_x`/`mouse_y` são coordenadas da sala (funcionam com visor). `exit` encerra o evento.
- O bloco do menu sai do evento (`exit`) enquanto `tela != 2`, então o jogo não roda por trás do menu.
- Os botões **R** e **M** ficam antes da CPU e valem em qualquer estado (inclusive na vez da CPU e no fim de jogo). **M** só muda `tela = 1`: o tabuleiro fica guardado até um novo modo ser escolhido (`novo_jogo()`).
- `vez_cpu` testa `estado == 0 || 1`: sem isso, no xeque-mate das brancas (quem fica sem lance são as pretas) o clique de reiniciar seria bloqueado.
- **Rotação (`vir`):** só no modo 2 jogadores, na vez das pretas. Com 180°, linha e coluna viram `7 - r` e `7 - c`. O `dentro` continua certo depois da inversão. Durante a promoção o turno ainda não trocou, então a caixa aparece sem girar.
- **Ordem dos `else if` importa:** cancelar/trocar seleção → roque → lance normal. O roque vem antes porque o rei andando 2 casas não passa em `scr_lance_legal`.
- Todo lance (do jogador e da CPU) passa por `executa_lance`, que cuida de roque, en passant, `mexeu`, novo `ep` e promoção.
- Os 4 quadrados de escolha da promoção estão em `x = 32, 56, 80, 104` (cada um 16×16, y de 68 a 83). Devem coincidir com o Desenhar.

## 3. `obj_game`: evento Desenhar

```gml
// ===== MENU =====
if (tela != 2) {
    // Fundo: casa escura repetida (tingida pelo tema)
    for (var yy = 0; yy < 9; yy++) {
        for (var xx = 0; xx < 10; xx++) {
            draw_sprite_ext(spr_tiles, 1, xx * 16, yy * 16, 1, 1, 0, tema_blend, 1);
        }
    }

    // Logo centralizada (mais abaixo só no título)
    var lx = floor((160 - sprite_get_width(spr_logo)) / 2);
    draw_sprite(spr_logo, 0, lx, (tela == 0) ? 36 : 12);

    draw_set_font(fnt_gb);
    draw_set_halign(fa_center);
    draw_set_valign(fa_middle);

    if (tela == 0) {
        var b_iniciar = [44, 95, 115, 112];
        var sobre_i = mouse_em(b_iniciar);
        solido(b_iniciar[0], b_iniciar[1], b_iniciar[2], b_iniciar[3], sobre_i ? gb_claro : gb_escuro);
        draw_set_color(sobre_i ? gb_escuro : gb_claro);
        draw_text((b_iniciar[0] + b_iniciar[2] + 1) / 2, (b_iniciar[1] + b_iniciar[3] + 1) / 2, "INICIAR");
    }
    else if (tela == 1) {
        var nomes = ["2 JOGADORES", "VS CPU", "TEMAS"];
        for (var k = 0; k < 3; k++) {
            var b = btn[k];
            var sobre_b = mouse_em(b);
            solido(b[0], b[1], b[2], b[3], sobre_b ? gb_escuro : gb_claro);
            draw_set_color(sobre_b ? gb_claro : gb_escuro);
            draw_text((b[0] + b[2] + 1) / 2, (b[1] + b[3] + 1) / 2, nomes[k]);
        }
    }
    else {
        // Lista de temas (o atual leva um quadradinho à esquerda)
        for (var t = 0; t < 3; t++) {
            var bt = btn_tema[t];
            var sobre_t = mouse_em(bt);
            var cor_txt = sobre_t ? gb_claro : gb_escuro;
            solido(bt[0], bt[1], bt[2], bt[3], sobre_t ? gb_escuro : gb_claro);
            draw_set_color(cor_txt);
            var cy = floor((bt[1] + bt[3] + 1) / 2);
            draw_text((bt[0] + bt[2] + 1) / 2, cy, temas_nome[t]);
            if (t == tema) solido(bt[0] + 5, cy - 2, bt[0] + 8, cy + 1, cor_txt);
        }

        // Voltar
        var sobre_v = mouse_em(btn_voltar);
        solido(btn_voltar[0], btn_voltar[1], btn_voltar[2], btn_voltar[3], sobre_v ? gb_escuro : gb_claro);
        draw_set_color(sobre_v ? gb_claro : gb_escuro);
        draw_text((btn_voltar[0] + btn_voltar[2] + 1) / 2, (btn_voltar[1] + btn_voltar[3] + 1) / 2, "VOLTAR");
    }

    draw_set_halign(fa_left);
    draw_set_valign(fa_top);
    draw_set_color(c_white);
    exit;
}

// ===== JOGO =====
var vir = (!modo_cpu && !turno_branco);   // tabuleiro virado? (2 jogadores, vez das pretas)

for (var r = 0; r < 8; r++) {
    for (var c = 0; c < 8; c++) {
        var px = ox + (vir ? 7 - c : c) * tam;
        var py = oy + (vir ? 7 - r : r) * tam;

        // Casa clara ou escura
        draw_sprite_ext(spr_tiles, (r + c) mod 2, px, py, 1, 1, 0, tema_blend, 1);

        // Peça, se houver
        var p = board[r][c];
        if (p != "") {
            var quadro = string_pos(p, letras) - 1;
            draw_sprite_ext(spr_pieces, quadro, px, py, 1, 1, 0, tema_blend, 1);
        }
    }
}

// Marcas das casas possíveis (ponto = lance, cantinhos = captura)
if (sel_r != -1) {
    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            var m = marcas[r * 8 + c];
            if (m == 0) continue;
            var mx = ox + (vir ? 7 - c : c) * tam;
            var my = oy + (vir ? 7 - r : r) * tam;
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
    var sx = ox + (vir ? 7 - sel_c : sel_c) * tam;
    var sy = oy + (vir ? 7 - sel_r : sel_r) * tam;
    contorno(sx + 1, sy + 1, sx + tam - 2, sy + tam - 2);
}

// Indicador de turno: bloco claro = brancas, bloco escuro = pretas
solido(4, 68, 11, 75, turno_branco ? gb_claro : gb_escuro);

// Rei em xeque: contorno duplo
if (rei_r != -1) {
    var kx = ox + (vir ? 7 - rei_c : rei_c) * tam;
    var ky = oy + (vir ? 7 - rei_r : rei_r) * tam;
    contorno(kx, ky, kx + tam - 1, ky + tam - 1);
    contorno(kx + 1, ky + 1, kx + tam - 2, ky + tam - 2);
}

// Fim de jogo: caixa com mensagem (estados 2, 3 e 5)
if (estado == 2 || estado == 3 || estado == 5) {
    draw_set_color(gb_claro);
    draw_rectangle(25, 57, 135, 88, false);
    draw_set_color(c_white);
    contorno(24, 56, 135, 88);

    draw_set_font(fnt_gb);
    draw_set_color(gb_texto);
    draw_set_valign(fa_middle);

    if (estado == 2) {
        draw_set_halign(fa_center);
        draw_text(80, 66, "XEQUE-MATE");

        // Segunda linha: duas palavras com folga ajustável no lugar do espaço
        var pal1 = turno_branco ? "PRETAS" : "BRANCAS";
        var pal2 = "VENCEM";
        var folga = 4;
        var larg = string_width(pal1) + folga + string_width(pal2);
        var xi = floor(80 - larg / 2);
        draw_set_halign(fa_left);
        draw_text(xi, 78, pal1);
        draw_text(xi + string_width(pal1) + folga, 78, pal2);
    } else if (estado == 3) {
        draw_set_halign(fa_center);
        draw_text(80, 72, "AFOGAMENTO");
    } else {
        draw_set_halign(fa_center);
        draw_text(80, 72, "EMPATE");
    }

    draw_set_halign(fa_left);
    draw_set_valign(fa_top);
}

// Promoção: caixa com 4 opções
if (estado == 4) {
    var opcoes = turno_branco ? ["q", "r", "b", "n"] : ["Q", "R", "B", "N"];

    draw_set_color(gb_claro);
    draw_rectangle(25, 53, 135, 92, false);
    draw_set_color(c_white);
    contorno(24, 52, 135, 92);

    draw_set_font(fnt_gb);
    draw_set_color(gb_texto);
    draw_set_halign(fa_center);
    draw_set_valign(fa_middle);
    draw_text(80, 59, "PROMOVER");
    draw_set_halign(fa_left);
    draw_set_valign(fa_top);
    draw_set_color(c_white);

    for (var i = 0; i < 4; i++) {
        var sx2 = 32 + i * 24;
        contorno(sx2 - 1, 67, sx2 + 16, 84);
        draw_sprite_ext(spr_pieces, string_pos(opcoes[i], letras) - 1, sx2, 68, 1, 1, 0, tema_blend, 1);
    }
}

// Botões da partida: R = reiniciar, M = voltar ao menu
draw_set_font(fnt_gb);
draw_set_halign(fa_center);
draw_set_valign(fa_middle);
var letras_btn = ["R", "M"];
for (var k2 = 0; k2 < 2; k2++) {
    var bj = btn_jogo[k2];
    var sobre_j = mouse_em(bj);
    solido(bj[0], bj[1], bj[2], bj[3], sobre_j ? gb_escuro : gb_claro);
    draw_set_color(sobre_j ? gb_claro : gb_escuro);
    draw_text((bj[0] + bj[2] + 1) / 2, (bj[1] + bj[3] + 1) / 2, letras_btn[k2]);
}
draw_set_halign(fa_left);
draw_set_valign(fa_top);

draw_set_color(c_white);
```

Notas:
- **Menu:** fundo = quadro escuro do `spr_tiles` repetido (tingido pelo tema); logo = `spr_logo` (não tingida, é arte do autor). Botões = `solido()`: claro normal, **invertido** (fundo escuro, texto claro) sob o mouse. O INICIAR é o contrário (escuro normal, claro sob o mouse). Na lista de temas o tema atual leva um quadradinho de 4×4 à esquerda do nome.
- **Rotação (`vir`):** só afeta **onde se desenha**. O `board` não muda. Giro de 180° mantém a cor das casas, então `(r + c) mod 2` continua valendo com `r`/`c` do tabuleiro.
- `string_pos(p, letras) - 1` converte a letra em quadro do sprite (`string_pos` diferencia maiúscula de minúscula e conta a partir de 1).
- Quem está sem lance perdeu: no xeque-mate, se `turno_branco` é `true`, as pretas vencem.
- Os **miolos** das caixas usam `draw_rectangle(..., false)` 1 px para dentro (25, 57 em vez de 24, 56), e a borda de `contorno` cobre o resto. Assim não depende do `x2`/`y2` do `draw_rectangle`.
- Se o texto de fim de jogo cortar: diminuir `folga`, reduzir `fnt_gb`, ou alargar só essa caixa (ex.: miolo `(9, 57, 151, 88)` e `contorno(8, 56, 151, 88)`).
- Dependência de `fnt_gb`, `spr_pixel` e `spr_logo`: se algum for apagado ou renomeado, o Desenhar dá erro.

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

## 10. Script `scr_material_insuficiente`

```gml
function scr_material_insuficiente(_b) {
    var menores = 0;   // quantos bispos/cavalos existem no tabuleiro

    for (var r = 0; r < 8; r++) {
        for (var c = 0; c < 8; c++) {
            var p = _b[r][c];
            if (p == "") continue;

            var t = string_lower(p);
            if (t == "k") continue;                   // reis não contam
            if (t == "n" || t == "b") menores++;      // peça menor
            else return false;                        // peão, torre ou dama: ainda dá mate
        }
    }

    return (menores <= 1);
}
```

`true` se só restam reis, ou reis + **uma** peça menor (bispo ou cavalo, de qualquer lado). Chamado no fim de `finaliza_lance()` (define `estado = 5`) e pela CPU para evitar/buscar empate. **Não cobre** bispo contra bispo de mesma cor nem dois cavalos contra rei (não dão empate automático).

---

## 11. Mobile: `mobile.css` e `index.html` (Arquivos Incluídos)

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

## 12. Configurações fora do código

| Onde | Configuração |
|---|---|
| `Room1` → Visores e Câmeras | Ativar Visores; Visor 0 visível; Câmera 160×144 em (0,0); Porta do visor 640×576 em (0,0) |
| Opções do Jogo → HTML5 → Gráficos | Desmarcar *Interpolar cores entre pixels* |
| `fnt_gb` | Suavização desligada; tamanho ~9 a 10 (ajustado pelo autor) |
| `spr_tiles`, `spr_pieces` | 16×16; origem Superior Esquerdo |
| `spr_pixel` | 16×16; origem Superior Esquerdo; **branco puro opaco, sem textura**. Base do `solido()` |
| `spr_logo` | Origem Superior Esquerdo; até 160 px de largura e ~38 px de altura (os botões do menu começam em y = 54 e a logo fica em y = 12 na tela de modo; no título fica em y = 36). Arte do autor, não é tingida pelo tema |
| Arquivos Incluídos (`datafiles/`) | `mobile.css` e `index.html` (ver seção 11) |

---

## 13. Como estender (receitas curtas)

**Trocar a ordem/arte das peças:** mexer só no sprite e/ou na string `letras`.

**Novo tema:** acrescentar uma cor em `temas_blend` e um nome em `temas_nome`, e um botão em `btn_tema` (e ajustar o `for (var t = 0; t < 3; ...)` no Desenhar e o `for (var k = 0; k < 3; ...)` na tela 3 do Etapa). O tema só **tinge** (multiplica) os sprites; como o azul das cores-base é quase zero, não dá para fazer roxo ou cinza verdadeiro. Isso exigiria sprites separados por tema ou um shader (a avaliar no HTML5).

**Empate por repetição e 50 lances:** precisam de histórico. Guardar uma string/array por posição (tabuleiro + turno + `ep` + direitos de roque) e um contador de lances sem captura nem movimento de peão, ambos atualizados em `executa_lance` e conferidos em `finaliza_lance()` (que já define `estado = 5` para empates).

**CPU jogando de brancas ou escolha de cor:** `cpu_joga` e o `vez_cpu` do Etapa assumem a CPU de pretas. Para a CPU de brancas, generalizar `cpu_material` (sinal), os testes de cor em `cpu_joga`, e o `vir` (não girar nunca contra CPU já é o caso).

**Modo difícil da CPU:** ver seção 14.

---

## 14. Ideias para um modo difícil da CPU (não implementado)

Estas são **ideias**, nenhuma testada. A CPU atual é de 1 nível (seção 1).

1. **Peça desprotegida:** depois de simular o lance, verificar se alguma peça **própria** (não só a movida) ficou atacada sem defesa, e descontar o valor dela. Para saber se uma casa está defendida, simular a captura e ver se a outra cor consegue recapturar (`scr_mov_valido`).
2. **Ameaças do adversário:** pontuar lances que **resolvem** uma peça atacada do tabuleiro atual (fugir, defender ou capturar o atacante), e lances que **ameaçam** peças desprotegidas do adversário.
3. **Busca de 2 níveis (minimax):** para cada lance da CPU, simular a melhor resposta das brancas pelo mesmo critério de material, e escolher o lance cuja pior resposta é melhor. Custo: ~30 lances × ~30 respostas × cópia de tabuleiro × `scr_lance_legal`. Pode exigir **quebrar o cálculo em vários quadros** (por exemplo, avaliar algumas peças por `Etapa`) para não travar o navegador.
4. **Avaliação posicional:** tabelas de valor por casa (peões avançados, cavalos no centro, rei protegido no meio-jogo), mobilidade (quantos lances legais) e bônus de dama/torres em colunas abertas.
5. **Evitar repetição** quando estiver ganhando (depende do histórico de posições da seção 13).
6. **Abertura:** pequena lista de lances de abertura em vez de aleatório.
7. **Níveis de dificuldade** no menu: fácil (aleatório com preferência por capturas), médio (atual), difícil (itens acima).
8. **Biblioteca externa (hipótese, não verificada):** pesquisar se existe algum motor de xadrez em JavaScript (por exemplo, algo na linha do Stockfish.js) que possa ser chamado pelo GameMaker HTML5 por extensão ou arquivo JS incluído, e como trocar mensagens (notação FEN/UCI). Precisaria converter o `board` para FEN e o lance recebido para `(r0, c0, r1, c1)`, e confirmar licença e funcionamento no export. Também verificar se existe alguma biblioteca de xadrez em GML na comunidade/Marketplace do GameMaker compatível com a versão LTS usada. **Nada disso foi pesquisado ainda.**
