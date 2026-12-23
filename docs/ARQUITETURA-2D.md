# Arquitetura 2D — coordenadas, tabelas da planta, helpers, buildLayers, layout da página

> Movido do `CLAUDE.md` (2026-12-21) para não carregar em toda sessão. Ler quando a tarefa tocar neste assunto. Mudou o código descrito aqui → atualizar este arquivo junto.

## Sistema de coordenadas do lote

```
LOT_LAT  = -29.96308087   (ponto SW do lote — TERRENO SUL; antes -29.96296858 = lote norte)
LOT_LNG  = -51.63740784
LOT_ANGLE = -1.95         (graus — divisa SUL alinhada ao muro do vizinho sul; antes -3)

LAT_M  = 1 / 111320       (metros por grau de latitude)
LNG_M  = 1 / 96373        (metros por grau de longitude em −30°)
```

**Eixos 2D:**
- `mN` = metros para norte, 0 → 12,5 (testada sul → fundo norte)
- `mE` = metros para leste, 0 → 40 (rua/oeste → quintal/leste)
- Rua está em `mE = 0` (oeste)

**Eixos 3D:** X = mE (leste), Y = altura (cima), Z = **−mN** (norte → −Z).  
O Z é negado para não espelhar a planta (regra ENU: com Leste +X e Cima +Y, Norte vai para −Z).  
A rotação de `LOT_ANGLE` (−1,95°) é ignorada no 3D (irrelevante para a cena local).

**Função `rot(mN, mE)`** — converte metros do lote em `[lat, lng]` aplicando a rotação de `LOT_ANGLE` (−1,95°).

### Deslocamento da casa — constante `OE`

```javascript
const OE = -5.5;   // −5,5 m: conjunto avançado +1 m p/ a frente → pátio 8 m, menos aterro no fundo
```

A casa/garagem inteira está deslocada **5,5 m para o oeste** em relação ao lote.
O **lote/terreno não se move** (continua mE 0→40, ancorado ao satélite).

**Como é aplicado (fonte única):** os helpers métricos (`rect`, `circ`, `wall`,
`doorArc`, `win`, `roomLabel`) **somam `OE` ao `mE`** logo na entrada — isso desloca o
desenho 2D **e** o que vai pro `GEO`, então todo o 3D extrudado do GEO (paredes, vãos,
móveis, folhas de porta) acompanha automaticamente.

**Cuidados ao mexer:**
- Helpers que chamam outro helper internamente **cancelam** o `OE` p/ não duplicar:
  `doorArc` chama `circ(hn, he - OE, …)`; `win` chama `rect(n, e - OE, …)`. O `cut`
  (closure) empurra o GEO com `e + OE` para casar o recorte 3D com a parede deslocada.
- **Geometria 3D manual** (`box3d`: embasamento, baldrame, pisos, degraus, laje/roof,
  garagem) **não passa pelo GEO** → soma `OE` explicitamente (constantes `EE0/EE1`,
  `GE0/GE1`, `e0/e1`, `be0`, `ESC_E_*`, `HE1`, e nos slabs/pisos literais). O **chão da
  casa no 2D** (polígono branco do bloco base) também soma `OE` (`rot(…, 22,5+OE)` …
  `30+OE`) — senão o piso fica para trás quando o `OE` muda.
- **Cotas** (`dimLine` 2D / `_dimLine3D` 3D): endpoints sobre a parede e o **rótulo** são
  **calculados a partir do `OE`** (helper `fmtM`): frente = `22,5+OE` (V1) ou `13,5+OE`
  (garagem V2+); fundo = `40−(30+OE)`; laterais coladas na face oeste (`22,5+OE`) com valor
  fixo (recuo N-S não depende do OE). Pontos na borda do lote (0, 40) e as cotas-totais
  (40 m, 12,5 m) **não mudam**.
- **Para ajustar o deslocamento, basta mudar `OE`** — chão da casa, carros e **todas as
  cotas (2D e 3D) acompanham automaticamente** (posição e valor). Não reescrever cotas.

---

## Planta do térreo como dados — tabelas no topo do script

As cotas da casa (V1, herdada por V2/V3) ficam em tabelas logo após `OE`. **Para mudar a planta,
mexer nelas; não reintroduzir número solto em `buildLayers`/`buildBuilding3D`.**

| Tabela | Conteúdo |
|---|---|
| `FACE` | Faces externas oficiais da casa (A01), em metros do lote, já com `OE`. `EIXO.S/N/O/L` derivam delas e de `ESP.ext` |
| `EIXO` | Linha de centro de cada parede, em metros de código (sem `OE`). A prancha cota **faces**: face = eixo ± espessura/2 |
| `ESP` | Espessura das paredes externas e internas |
| `PAREDES_TERREO` | Paredes (extremidades em eixos) |
| `VAOS` | Portas: parede, início, largura, profundidade do recorte, dobradiça e giro |
| `JANELAS` | Janelas: parede, início, largura e `opts` de `win()` |
| `ESCADAS` | Início e largura das escadas externas (2D e 3D) |
| `PILARES` | 13 pilares a partir das faces da A01 (centro e seção em cada eixo) |
| `BLOCO` | Blocos de coroamento sob os pilares (enterrados) |
| `PERFIL` | Pontos do terreno; `grade(mE)` interpola entre eles. Grama, saias e contorno seguem os trechos |
| `VIGA`, `VIGAS_EO`, `VIGAS_NS` | Seção e trechos das vigas |
| `COB`, `CAIXA_DAGUA`, `TOPO_LAJE` | Laje, platibanda, beirais, junta e volume da caixa d'água |
| `LAVX` | V3: lavanderia nova a leste, porta, janela, patamar e laje que o cobre (lote, com `OE`) |

- **Móveis e rótulos** usam coordenadas relativas ao canto SO (eixos) do ambiente: `HAL`, `BAN`, `SER`,
  `QUA`, `SAL`, `COZ` (`.rect`, `.circ`, `.rot`, `.rotulo`). Móvel encostado na parede leste do ambiente
  precisa ser reposicionado se a largura do ambiente mudar.
- **Ainda em literal:** V2/V3 (garagem, 2º piso, drenagem do V3). `COTA_FUNDO_E` só divide o polígono do chão no 2D.
- **Pilares:** `userData.pilar` guarda o material de obra (concreto) e o pronto (reboco); `applyBuildPhase` troca na fase 5. Azulejo do banho: painéis finos em `buildBuilding3D`, com UV em tamanho real.
- **Junta e 2º piso:** `GE1J` (face leste da garagem, 3 cm antes de `FACE.O`) é a única fonte da junta no V2, no 2º piso e na drenagem do V3. No V3, `F2_WALLS_CASA`/`F2_T_CASA` seguem as faces oficiais; o 2º piso é a **opção I** (ver "Layout do 2º piso — opção I"): paredes internas em `F2_PAREDES`, portas em `F2_DOORS`, janelas em `F2_WINDOWS` (casa, por lado S/N/L) e `F2G_WINDOWS` (garagem). Estado em `docs/RECONCILIACAO-V2-V3.md`.
- **Migração do V1 em andamento:** ver o estado em `docs/RECONCILIACAO-V1.md`. As tabelas de "Layout V1" descrevem a planta antiga até o fim da migração.

---

## Funções helper do mapa 2D

Todas retornam `Array<L.Layer>` — usar com `.forEach(l => lys.push(l))`.

```
rot(mN, mE)
  Converte coordenadas do lote para [lat, lng] com rotação de LOT_ANGLE (-1,95°).

rect(n, e, dn, de, fill, opts?)
  Retângulo eixo-NE. n,e = canto SW; dn=tamanho N-S, de=tamanho E-O.
  opts 3D: h3d, z3d, no3d, m3d (ver seção Pipeline 2D→3D).

circ(n, e, r, fill, opts?)
  Círculo aproximado por polígono de 32 lados. n,e = centro.
  opts 3D: h3d, z3d, no3d, m3d.

wall(n1, e1, n2, e2, t, opts?)
  Parede grossa centrada na linha (n1,e1)→(n2,e2), espessura t.
  Paredes externas: EW = 0.20m. Internas: IW = 0.15m.
  Registra automaticamente em GEO quando GEO !== null.
  opts.z0 = base da parede no 3D (padrão 0 = datum/calçada). Use p/ paredes que
    assentam num piso elevado — ex.: depósito da garagem sobre GCPA=0,15 (senão a
    base começa em z=0 e atravessa a fundação/baldrame).

doorArc(hn, he, dn, de, swing, opts?)
  Arco de abertura de porta + folha + pivô.
  hinge=(hn,he); (dn,de) = direção inicial da folha;
  swing: +1 anti-horário / -1 horário.
  opts.no3d = true → não gera folha 3D (usado em glassdoor).
  opts.glass = true → gera folha de vidro no 3D (em vez de madeira).

win(n, e, dn, de, axis, opts?)
  Janela: abertura branca (no3d:true) + 3 linhas (caixilho/vidro/caixilho).
  axis='N' parede horizontal (mN=const), axis='E' parede vertical (mE=const).
  O rect de fundo branco tem no3d:true — não gera volume 3D.
  opts.sill / opts.head = peitoril/verga customizados (padrão 1,0 / 2,1).
    Ex.: fita horizontal de respaldo (entre armário de baixo e de cima) → { sill: 0.90, head: 1.50 }.

cut(n, e, dn, de, type?)
  Recorte de porta na parede. type padrão = 'door'.
  type = 'glassdoor' → vão de vidro (porta lateral dupla).
  Sempre no3d:true no rect 2D; registra k:'opening' no GEO.

dimLine(n1, e1, n2, e2, texto, cor?)
  Linha tracejada de cota com ticks perpendiculares e label central.

roomLabel(mN, mE, nome, dims, area)
  Marker com label de cômodo (3 linhas). Centralizado via CSS.

dimLabel(mN, mE, nome, dims, area, corNome, corDim)
  Label grande de área (ex: "Terreno / 12,5×40m / 500m²").
```

---

## buildLayers — estrutura atual

```javascript
function buildLayers(v) {
    // Base comum V1/V2/V3 (bloco { })
    //   → terreno cinza + casa branca + cotas + paredes + portas + janelas
    //   → banheiro + quarto + cozinha + sala + área de serviço + labels

    if (v === 'v2' || v === 'v3') {
        // → garagem (mN 1,5→8,5, mE 14→22)
    }
    if (v === 'v3') {
        // → 2º pavimento (suíte, quartos, home office)
    }
}
```

V1, V2 e V3 compartilham a mesma planta baixa detalhada do térreo. Diferenças são adicionadas nos blocos `if`.

### Regra de herança entre versões

**Toda alteração deve ser aplicada na versão alvo e em todas as versões superiores:**

| Alteração em | Deve refletir em |
|---|---|
| Base comum (térreo) | V1, V2 e V3 (automático — é o mesmo bloco) |
| `if (v === 'v2' \|\| v === 'v3')` | V2 e V3 |
| `if (v === 'v3')` | só V3 |

**Exemplos práticos:**
- Mudança na garagem (introduzida no V2) → aplicar no bloco `v2 || v3`, não só em `v2`.
- Nova janela no 2º piso → só no bloco `v3`.
- Correção de parede do térreo → base comum, já propaga para todos.

**Antes de commitar:** abrir as 3 versões e conferir se a mudança aparece/não aparece onde deveria.

---


## Sistema de layout (atualizado)

```
--sticky-h   medido via ResizeObserver no .sticky-top — atualiza automaticamente no resize
```

- Todos os painéis 2D e 3D: `height: calc(100dvh - var(--sticky-h))`, full-bleed (sem padding/borda)
- `.content { padding: 0; margin: 0; }` — sem max-width
- `[id$="-2d"] .card, #p-v1-3d .card` → full-bleed; `#p-v2-3d .card, #p-v3-3d .card` → altura padronizada com padding mantido (são placeholders)

### Mapa 2D — overlays internos

O sidebar lateral foi **removido**. Bússola e legenda ficam sobrepostos dentro do mapa:
- **Bússola:** `div.scene3d-compass` posicionado `top:10px; left:10px; z-index:800` — mesmo CSS/posição do 3D
- **Legenda:** `div.map-legend-ov` posicionado `bottom:40px; left:10px; z-index:800`
- `zoomControl: false` no Leaflet — botões +/− removidos; zoom por scroll/pinch permanece
- **Botão Hidráulica** (`.btn-hidro`, em `.map-floortoggle`): `setHidro()` alterna `hidroVisivel` e reconstrói os mapas abertos; rede, caixas, fossa, filtro e sumidouro só entram em `buildLayers` com ele ligado (começa oculto). A faixa permeável fica sempre visível. Itens `.leg-hidro` da legenda acompanham via `body.hidro-on`.

### Mapa 2D — comportamento de zoom

```
maxZoom       = 25
maxNativeZoom = 18
```

- Zoom < 22 → labels ocultos (`zlvl-far`)
- Zoom ≥ 22 → labels visíveis (`zlvl-near`)

---

## Cor do terreno — constante compartilhada

```javascript
const LOT_FILL   = '#5f7a3f';   // verde grama — string para Leaflet
const LOT_FILL_N = 0x5f7a3f;   // numérico para Three.js
```

Usada em:
- 2D: `fillColor: LOT_FILL` no polígono do lote
- 3D grass texture: base color em `texGrass()`
- 3D satellite fallback material: `color: LOT_FILL_N`

---


## Bússola — padronização 2D/3D

Ambas usam `.scene3d-compass` (58×58px, `rgba(15,23,42,0.78)`, `border-radius:50%`) com labels:
- N vermelho (classe `.n`), L verde `#4ade80`, S cinza `#64748b`, O âmbar `#f59e0b`
- Posições px: N[29,9], L[47,29], S[29,47], O[11,29]
- 3D: rose rotaciona com câmera via `updateCompass3D()` usando `pos = { N, L, S, O }`

---


## Classes CSS relevantes

| Classe | Uso |
|---|---|
| `.scene3d` | Container da cena Three.js (height: 100% do card) |
| `.scene3d-toolbar` | Barra de botões (topo direito da cena) |
| `.scene3d-hud` | HUD de horário/mês (base esquerda) |
| `.scene3d-compass` | Bússola 58px circular — usada em **ambos** 2D e 3D |
| `.map-legend-ov` | Legenda do mapa 2D (overlay bottom-left) |
| `.dim-txt` | Label de cota de afastamento 2D |
| `.rlbl` / `.rlbl-nome` / `.rlbl-dim` / `.rlbl-area` | Label de cômodo |
| `.flbl` | Label de móvel |
| `.zlvl-far` / `.zlvl-near` | Visibilidade por zoom |
| `.zoom-indicator` | Indicador de zoom (bottomleft Leaflet) |

---


