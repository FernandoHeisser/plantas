# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Metodologia de trabalho — LER E SEGUIR EM TODA SESSÃO

Esta é a forma de trabalho que produziu resultados aprovados pelo cliente. Replicar.

### 1. Incremental, com commits granulares e fluxo de deploy

#### A. Início de cada conversa — criar feature branch
**Regra obrigatória:** ao iniciar qualquer mudança no código, criar uma feature branch **antes** do primeiro commit:
```bash
git checkout -b <nome-descritivo>   # ex: feat/janela-quarto, fix/zfight-laje
```
Nunca commitar direto na `main`.

#### B. Durante o trabalho
- **Uma mudança lógica = um commit separado**, mensagem descritiva em pt-BR + `Co-Authored-By`.
  Isso dá **rollback granular**: o cliente reverte só o que não gostou sem perder o resto.
- O cliente pediu explicitamente "faz um de cada vez" — não empacotar mudanças não relacionadas.

#### C. Quando o cliente disser "concluído" — merge, deploy e limpeza
Executar **exatamente nesta sequência**, sem pular etapas:

```bash
# 1. Merge na main (--no-ff preserva o histórico da branch)
git checkout main
git merge --no-ff <nome-da-branch> -m "merge: <descrição>"

# 2. Push para origin/main → dispara deploy automático no Vercel
git push origin main

# 3. Apagar branch local
git branch -d <nome-da-branch>

# 4. Apagar branch remota (se tiver sido publicada)
git push origin --delete <nome-da-branch>

# 5. Apagar TODAS as outras feature branches locais e remotas que sobraram
git branch | grep -v "main" | xargs -r git branch -d
git fetch --prune   # limpa referências remotas mortas no local
```

**Confirmar ao cliente:** "Branch `<nome>` mergeada na `main`, push feito (Vercel vai fazer deploy), branches apagadas."

### 2. Discutir antes de implementar (decisões subjetivas/de layout)
- **Propor com números concretos e o porquê**; confirmar a direção antes de codar.
- Oferecer opções (leve / médio / pesado) quando couber.
- O cliente tem opinião forte e corrige — respeitar e iterar, não defender o que fiz.
  Ex.: reverteu a inversão da porta do banheiro (privacidade do box + acesso à pia);
  trocou um biombo sólido por uma **estante vazada** como divisória.

### 3. Verificar SEMPRE no preview antes de commitar
- Rodar o preview, recarregar, **checar console (erros)** + screenshot **2D e 3D**.
- O 3D é extrudado do 2D (pipeline GEO) — conferir paredes/vãos/móveis e **z-fight**.
- **Nunca** pedir pro cliente conferir manualmente — mostrar a prova (screenshot).
- Screenshot do mapa 2D às vezes trava (tiles de satélite). **Reiniciar o preview server resolve.**
  O canvas 3D não depende de tiles.

### 4. Raciocínio bioclimático (lat −29,96°, hemisfério sul, RS — Zona Bioclim. 3)
- **Sol vem sempre do NORTE** ao meio-dia: verão alto ~83°, inverno baixo ~37°.
- **Norte = fachada nobre** → estar/jantar/cozinha (pega sol de inverno). Beiral norte ~0,9 m
  auto-regula (sombreia verão, admite inverno). **Não fazer beiral resolver o oeste** (sol baixo).
- **Sul** = frio + vento minuano → usos de baixa permanência (banheiro, serviço, hall).
- **Oeste** = sol da tarde quente + ofuscamento, difícil sombrear → evitar TV/longa permanência.
- **Leste** = sol da manhã suave → bom p/ quarto.
- **Canto sudoeste** (oeste+sul) = pior da casa → hall/entrada/storage, nunca estar.
- Estratégias: ventilação cruzada + admitir sol de inverno + sombrear no verão.

### 5. Conformidade Caixa (FGTS/SFH) — checar a CADA mudança de cômodo
- Casa ≥ 36 m² (serviço externa) / **39 m² (interna)**. A PCI declara a área de serviço **interna** → vale o mínimo de **39 m²**.
  Hoje **46,57 m² construída / 40,38 m² útil** (projeto oficial) ✓, folga de só **1,38 m²**: nada no V1 pode reduzir a área útil.
- **PCI assinada (2026-12-11)**: construção 46,57 m², permeável 453,43 m², laje + telha de fibrocimento com platibanda,
  esquadrias externas de alumínio, internas de madeira, 1 vaga descoberta, fossa/filtro/sumidouro, **calçada de proteção de 0,50 m
  em todo o perímetro**. Compromisso de executar o V1 conforme o projeto aprovado, sem alteração.
- Dormitório: **menor dimensão ≥ 2,40 m**; casal ~8 m². Janela de quarto **≥ 1,50 m²** de abertura.
- Área de serviço coberta com tanque (atendido). Exige PCI assinada por eng./arq.
- **O V1 existe para a Caixa; o projeto real é o V3** (decisão do cliente, 2026-12-17). Em V1/V2 o quarto é 100% dormitório
  (entra na planta aprovada como quarto). No V3 sai a parede entre ele e a cozinha (a cozinha cresce, com a mesa de 6 lugares
  sob a viga), a lavanderia antiga vira despensa e a lavanderia de verdade é uma extensão colada na parede leste
  (ver "V3 — cozinha grande, despensa e lavanderia nova"). Por isso o quarto fica colado na cozinha — proposital.

### 6. Regras de código (detalhes nas seções abaixo)
- **Fonte única 2D→3D:** mexeu no `buildLayers` (2D) → o 3D acompanha ao reabrir. **Base comum
  propaga V1/V2/V3.** Mudou cota/posição/novo tipo `FURN3D`? **Atualizar este CLAUDE.md junto.**
- **Herança de versões:** mudança no V2 (garagem etc.) → aplicar no bloco `v2 || v3`. Mudança
  só do V3 → bloco `v3`. Nunca aplicar em só uma versão quando a funcionalidade existe em versões superiores.
- Após editar JS: **Ctrl+Shift+R** (Leaflet e Three cacheiam).
- Z-fight: hierarquia de `polygonOffset` — `matEmbase` (sem offset) > `matWall` (factor:1/units:4) > `lajeMat` (factor:2/units:8). Colunas sempre vencem paredes, paredes sempre vencem vigas/laje.

---

## Como rodar

```bash
npx serve -p 3131 . --single
```

Acesso: http://localhost:3131  
Config em `.claude/launch.json`.

> **`--single` é obrigatório:** o app usa rotas resolvidas no cliente (`/v2` → V2,
> `/v3` → V3, `/v1.1` → V1.1, e as **etapas da obra** `/v0.1`…`/v0.4`, `/v1.2`…`/v1.4`,
> `/v2.1`…`/v2.3` (ver "Etapas da obra"), `/` ou qualquer outra → V1). Sem o modo SPA, o `serve` devolve **404**
> em `/v2` e `/v3` (só `/` funciona). Na Vercel isso é tratado pelo rewrite catch-all
> do `vercel.json`.

> **Importante:** o Leaflet cacheia os mapas em `maps[v]`. Após editar o JS, fazer **Ctrl+Shift+R** (hard refresh) para ver as mudanças. O mesmo vale para o 3D (Three.js).

---

## Documentos reais da obra — `docs/reais/`

Pasta **só local** para consulta durante o desenvolvimento (matrícula, planta da arquiteta,
orçamentos, exigências da Caixa, fotos da visita). Não é funcionalidade da app.

- **Fora do git** (`.gitignore`) e **fora do deploy** (`.vercelignore` já exclui `docs/`).
  Nunca copiar o conteúdo sensível (CPF, dados do financiamento) para arquivos versionados.
- **Quando a tarefa depender de um dado real** (medida, área, recuo, norma), olhar aqui antes
  de assumir. Se um documento contradisser este CLAUDE.md, apontar a divergência ao cliente.

---

## Retrato da geometria — `tools/geo-*`

Prova objetiva de que uma mudança alterou só o que devia. Exporta 2D, GEO e 3D (inclusive o
`box3d` manual) de V1, V1.1, V2, V3 e do 2º piso, e compara com o retrato de referência
`tools/geo-baseline/pre-v1-oficial/` (mesmo estado da tag `pre-v1-oficial`).

```bash
node tools/geo-sink.mjs
```

Com o preview aberto, rodar na página `await (await import('/tools/geo-snapshot.js')).run('check-1')`:

```bash
node tools/geo-diff.mjs pre-v1-oficial check-1
```

- **Refatoração:** o resultado tem que ser `idênticos`. Qualquer diferença é regressão.
- **Migração:** a diferença tem que ser exatamente a esperada para a etapa.
- `check*` fica fora do git. Precisão: ~1 mm. Não cobre o CSS, a ficha de Medidas nem a
  pixelagem do render; para isso, screenshot.
- `import()` fica em cache na página: recarregar antes de rodar de novo se o script mudar.

---

## PWA (app instalável)

- `manifest.webmanifest` + `icons/` (192, 512, maskable 512, apple-touch 180, favicon 32) +
  `sw.js` na raiz. Ícones gerados por `python tools/gen_icons.py` (Pillow; `tools/` fora do deploy).
- **`sw.js`**: navegação = rede primeiro, reserva `"/"` (todas as rotas SPA são a mesma
  index.html); arquivos do site = cache primeiro + atualização em 2º plano (nunca o `sw.js`);
  libs unpkg/Google Fonts = cache primeiro. Tiles ESRI **não** são cacheados (offline abre sem satélite).
- **Mudou a lista de pré-cache (ex.: nova lib CDN no `<head>`) ou a estratégia → subir `CACHE`**
  (`casa-v1` → `casa-v2`); o `activate` apaga o antigo. Nova lib CDN → adicionar em `CDN` também.
- Registro só **fora de localhost** (dev sem cache). Testar local: `http://localhost:3131/?sw=1`
  e depois desregistrar (DevTools → Application → Service workers).
- `vercel.json`: `no-cache` no `/sw.js`, `application/manifest+json` no manifest.
  Header usa `env(safe-area-inset-*)` + `viewport-fit=cover` (tela cheia no iPhone).


**Arquivo único:** `index.html` — toda a lógica, estilos e conteúdo numa página só, sem build step, sem dependências locais.

**Dependências externas (CDN):**
- Leaflet.js 1.9.4 — mapas 2D
- Three.js r128 + OrbitControls + RoomEnvironment + **BufferGeometryUtils** + **Sky** — cena 3D
- ESRI World Imagery — tiles de satélite (sem API key)
- Google Fonts — JetBrains Mono + Inter

**Estrutura da página:**
- Header sticky → tabs V1 / V2 / V3
- Section nav sticky → Planta 2D / Planta 3D / **Medidas**
- 9 painéis (`p-v1-2d`, `p-v1-3d`, `p-v1-med`, `p-v2-2d`, `p-v2-3d`, `p-v2-med`, `p-v3-2d`, `p-v3-3d`, `p-v3-med`) — só um visível por vez
- **A aba Detalhes foi removida** (V1, V2, V3) — todo o CSS/JS de detalhes editáveis também foi removido
- **Marcadores de engenharia removidos do 2D**: colunas vermelhas (`col()`), esperas V3 (roxo), ferragens/consolo V2 (azul/âmbar), junta de dilatação. A estrutura 3D (vigas, colunas embutidas) permanece intacta.

---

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

## Pipeline 2D → 3D (fonte única)

O 3D **não é modelado à mão** — é extrudado automaticamente do mesmo `buildLayers` que desenha o 2D.  
**Regra: mexeu no 2D → o 3D acompanha sozinho ao reabrir a aba.**

### Como funciona

1. Quando `GEO !== null`, os helpers registram em `GEO` o que desenham (metros do lote).
2. `captureModel(v)` faz `GEO = []`, roda `buildLayers(v)` e devolve o modelo.
3. `buildBuilding3D(v)` extruda o modelo:
   - **paredes** (`k:'wall'`) → caixas até `CEIL3D=2,70 m`, **recortando vãos** (cheio + peitoril + verga + vidro).
   - **vãos** (`k:'opening'`):
     - `type:'window'` → vidro fixo entre peitoril e verga (padrão 1,0→2,1; customizável via `opts.sill`/`opts.head` no `win()`) + batente + peitoril saliente + **grade de caixilho** (montantes + travessas, ~0,55 m por pano, cor `matFrame`). Mesmo formato de grade no 2º piso (`winGrid`) — estilo único em todas as janelas (V1/V2/V3).
     - `type:'door'` → abertura vazia + batente + folha de madeira abrindo pelo swing do `doorArc`.
     - `type:'glassdoor'` → abertura vazia + batente + soleira. O vão é preenchido por um `rect{m3d:'slidingdoor4'}` (porta de correr 4 painéis, frame preto, divisória horizontal) ou por `doorArc{glass:true}` (folhas de vidro abatíveis — não usado na sala norte desde a troca para correr).
   - **móveis** (`k:'solid'`) → modelo realista por tipo via `FURN3D[m3d]`, ou volume de massa se sem tipo.

### Tags nos `opts` da chamada 2D

| Tag | Efeito |
|---|---|
| `h3d: n` | Altura em metros (padrão 0,45 m) |
| `z3d: n` | Base acima do piso em metros (padrão 0) |
| `no3d: true` | Não gerar volume 3D |
| `m3d: 'tipo'` | Usa builder dedicado em `FURN3D` |
| `fase3d: 'gar'` | Móvel da garagem/núcleo: no 3D só aparece com a garagem pronta (`PH.gPronto`), não nas etapas da obra. `rect` e `circ` repassam |
| `rot3d: graus` | Gira o modelo 3D do móvel (anti-horário visto de cima; 180 = cabeceira ao sul). Hoje só o 2º piso (`f2Moveis`) aplica. `rect` e `circ` repassam `rot3d` e `acab3d` ao GEO |

### Tipos de móveis (`FURN3D`)

| Tipo | Móvel |
|---|---|
| `rug` | Tapete plano fosco (respeita `z3d`); `acab3d: 'la'` = lã de trama grossa (`texLa`) com borda |
| `monitores` | 2 monitores de 27" num pedestal duplo, tela p/ **norte**, + teclado e mouse. Rect = área sobre a mesa (`s.n` = fundo), base em `z3d` (tampo 0,76) |
| `cadeiraEscr` | Cadeira de escritório (usar com `circ`): base estrela de 5 rodízios, coluna a gás, assento, encosto no lado **norte** (olha p/ o sul) e braços. Cor em `s.color`; `rot3d` gira (270 = olha p/ oeste) |
| `tv` | TV fina, tela desligada com reflexo. Altura 16:9 a partir da largura (`dn`), base em `z3d` (padrão 0,80). Sala: 55" (1,23 m) |
| `cortina` | Cortina de linho aberta (maço franzido): plano ondulado do piso a `h3d`, ondas ao longo de mE, trilho embutido no forro. Marcada `foto: 'tecido'` |
| `arandela` | Arandela (usar com `circ`: centro da cúpula, `r`, `z3d`, `h3d`): espelho e braço de latão saindo da parede + cúpula de linho com difusor quente. `acab3d` = lado da parede: `'O'` (padrão), `'L'`, `'S'`, `'N'` |
| `luzEspelho` | Barra de luz neutra cromada sobre o espelho do banho, costas na parede **leste** (sobre o azulejo). `z3d` = base |
| `painelTV` | Painel ripado de madeira mel do piso ao teto (ripas de 4 cm, vão de 2 cm, chapa escura atrás), face p/ leste |
| `rackTV` | Rack de madeira mel sobre 4 pés, 3 portas de palhinha (`texPalhinha`) com puxador de latão, frente p/ leste |
| `armEntrada` | Armário de entrada do hall, costas na parede sul, frente p/ **norte**, madeira mel até o teto: sapateira **aberta** ripada (0→0,60, o sapato respira), 4 gavetas (0,60→1,00), nicho **aberto** de casacos (1,00→2,10) com 5 ganchos de latão a 1,75, maleiro fechado (2,10→teto). Puxadores redondos de latão |
| `espelho` | Espelho de corpo inteiro, costas na parede **leste** (face p/ oeste): moldura fina de latão + vidro espelhado. `z3d` = base (0,30), `h3d` = altura (1,70). `acab3d: 'bisote'` = colado sobre o azulejo, sem moldura, borda bisotada (banho) |
| `portaChaves` | Porta-chaves de parede, costas na parede **oeste** (face p/ leste): plaquinha de madeira mel, 4 ganchinhos de latão e prateleirinha de 6 cm no topo. `z3d` = base |
| `toalheiro` | Toalheiro de barra cromado com toalha pendurada, costas na parede **oeste** (face p/ leste), sobre o azulejo. `z3d` = altura da barra |
| `poltrona` | Poltrona de braços estofada sobre pés de madeira, encosto na ponta **sul** (`s.n`, olha p/ o norte), almofada de apoio. Cor em `s.color` |
| `puff` | Puff de apoio dos pés: bloco estofado sobre pés baixos. `h3d` = altura (0,42). Cor em `s.color` |
| `rede` | Rede de dormir de algodão cru com listras terracota e mostarda, paralela à parede **leste** (`s.e + s.de` = face da parede): rect = de gancho a gancho em mN, linha da rede a 0,45 da parede, suportes de parede (barra + mão-francesa) e punhos de corda em leque. `z3d` = altura dos ganchos (1,85) |
| `mesaLateral` | Mesa lateral redonda com abajur de linho (usar com `circ`: `r` = raio do tampo, `h3d` = altura do tampo) |
| `roupeiro` | Roupeiro de closet até o teto: portas de giro de ~0,50 (rodapé → 2,18) + maleiro (2,20 → teto), puxadores verticais de latão. `acab3d` = lado da frente (`'N'`/`'S'`/`'O'`/`'L'`) + opcional `e<i>` = porta i com espelho de corpo inteiro (ex.: `'O e1'`); `correr` = folhas de correr do rodapé ao teto (~0,95) em 2 trilhos, o espelho ocupa a folha inteira |
| `moduloSofa` | Módulo de sofá modular (módulos soltos que se reorganizam): base recuada escura, estrado e assento baixos e fundos; `acab3d` = lados com encosto (`'N'`, `'S'`, `'L'`, `'O'`, combinados) ou `''` = pufe. Cor em `s.color` (padrão `COR_INT.sofa`) |
| `criado` | Criado-mudo de madeira mel sobre 4 pés, costas na parede **sul** (frente p/ norte): gaveta em cima e porta fechada embaixo, puxadores de latão. `h3d` = altura do tampo |
| `cabeceiraEst` | Cabeceira estofada de parede, costas na parede **sul**: gomos verticais de linho areia (~0,20) sobre base fina. `z3d` = base, `h3d` = altura, `dn` = espessura |
| `bancoSapateira` | Banco do closet, costas na parede **norte** (frente p/ sul): caixa na cor do armário, assento estofado de linho areia e sapateira aberta ripada embaixo (2 prateleiras). `h3d` = altura do assento |
| `boxSuite` | Box até o teto encostado na parede sul (com misturador, ducha de mão em barra deslizante e nicho embutido com prateleira de pedra na parede oeste, dentro do box): frente norte (fixo a oeste + folha de correr a leste) + lateral fixa a leste, perfis e ducha no metal do banho (`acab3d: 'cobre'`). `parede` = de parede a parede (sem lateral); `inv` = folha de correr a oeste; `viga` = lateral só até o fundo da viga do teto (2,25) |
| `revest` | Revestimento de parede: painel de 8 mm em porcelanato off-white fosco 60 × 30 deitado, rejunte aparente (`texPorcelanato`), UV em tamanho real, `polygonOffset` negativo (vence a parede coplanar). **Passar `h3d`** (sem ele o rect vale 0,45); `z3d`/`h3d` para recortes de vãos |
| `acessVaso` | Porta-papel + ducha higiênica de parede, costas na parede **oeste**, no metal do banho (`acab3d: 'cobre'`) |
| `rack` | Rack baixo + pés + ranhura |
| `bicicletas` | 2 bicicletas deitadas na parede **sul** (frente p/ norte), em alturas e posições desencontradas, presas pelo quadro em ganchos; ~0,50 de fundo com o guidão. `s.n` = face da parede |
| `wallbox` | Carregador de carro elétrico de parede, costas na parede **leste** (frente p/ oeste): caixa branca, frente escura com anel de LED verde, cabo enrolado num suporte ao lado e eletroduto até o piso. `z3d` = base (1,10) |
| `balizador` | Balizador de escada embutido (0,12 × 0,07), luz quente rebatida p/ baixo. `acab3d` = lado p/ onde a luz olha (`'L'`, `'O'`, `'N'`, `'S'`); `z3d` = base |
| `estanteMetal` | Estante de aço aberta (depósito): 4 montantes de cantoneira e prateleiras a cada ~0,40 até `h3d` |
| `pisoExt` | Piso externo da varanda (V3): placa fina de porcelanato cimentício 60 × 60 greige antiderrapante (`texPisoExt`, UV em tamanho real). `h3d` = espessura (0,012) |
| `cadeiraExt` | Cadeira de área externa: estrutura de teca, assento e encosto estofados em tecido náutico cru; encosto na ponta **sul** (`s.n`, olha p/ o norte) |
| `mesaExt` | Mesinha redonda de área externa (usar com `circ`): tampo de madeira sobre 3 pés. `h3d` = altura do tampo (0,50) |
| `vasoExt` | Vaso grande de cerâmica grafite com uma oliveira pequena (usar com `circ`: `r` = boca, `h3d` = altura do vaso) |
| `arandelaExt` | Arandela externa quente (`LUZ.quente`): lanterna de metal preto com vidro jateado aceso, costas na parede **sul** (`s.n`). `z3d` = base, `h3d` = altura |
| `bananeira` | Touceira de bananeira (usar com `circ` + `ext3d`/`extZ3d: grade(e)` p/ assentar no terreno em declive): 4 pseudocaules de 2,2 a 3,4 m, folhas largas arqueadas, folhas secas penduradas e um cacho com o coração |
| `movel` | Móvel planejado genérico (despensa, lavanderia): caixa + portas de ~0,45 + puxadores de inox. `acab3d` = lado da frente (`'N'`, `'S'`, `'O'`, `'L'`). Alto (> 1,5 m) = 2 fileiras de portas; baixo no piso = rodapé + tampo de pedra; aéreo (`z3d` > 1) = puxador embaixo |
| `fornoBancada` | Forno elétrico de bancada solto, frente p/ **norte**: corpo grafite, porta de vidro escuro com puxador, botões à direita. Base em `z3d` (tampo) |
| `microondas` | Micro-ondas solto, frente p/ **norte**: corpo claro, visor escuro, painel à direita. Base em `z3d` |
| `varalTeto` | Varal de teto suspenso: 4 varões de alumínio ao longo de mN, 2 suportes pendurados por cordas no forro; `z3d` = altura dos varões |
| `colunaLimpeza` | Coluna de limpeza frente p/ **norte**: porta alta estreita (vassouras, aspirador) + 2 portas empilhadas (balde/panos, produtos) + maleiro no topo |
| `cafeteira` | Cafeteira de bancada frente p/ **sul**: base e torre pretas, jarra de vidro. Base em `z3d` |
| `airfryer` | Air fryer frente p/ **sul**: corpo preto arredondado, gaveta com puxador. Base em `z3d` |
| `freezer` | Freezer vertical inox, porta única com puxador vertical e grade de ventilação; frente por `acab3d` (padrão `'S'`) |
| `coffee` | Mesa de centro + pernas baixas |
| `sofa` | Base + encosto + braços + 3 almofadas, tons derivados de `s.color`; `acab3d: 'manta'` põe a manta no braço norte |
| `bed` | Estrado + colchão + cabeceira + 2 travesseiros + edredom (GAP=7cm da parede) |
| `wardrobe` | Guarda-roupa + portas + puxadores |
| `fridge` | Geladeira inox + fenda freezer + 2 puxadores |
| `stove` | Fogão + forno + porta + puxador + cooktop |
| `sink` | Pia + 2 cubas + torneira (sem saliência lateral) |
| `dishwasher` | Lava-louças de embutir sob a bancada, frente p/ **sul**: corpo + porta inox + faixa de comando + puxador + tampo contínuo. |
| `counter` | Bancada segmentada: abre vãos p/ `stove`, `sink` e `dishwasher` via `model`. **Recebe `model` como 3º arg.** Recortes são **clampados ao próprio vão** (ignora fogão/pia fora do range da bancada — necessário p/ a península não vazar segmentos). |
| `lavatory` | Lavatório + cuba + torneira. `acab3d: 'pedra'` = bloco monolítico de granito branco salpicado (`texGranito`), suspenso, sem gabinete: cuba esculpida deslocada p/ o sul, rodabanca, torneira de parede com 2 registros cromados e prateleira de pedra embaixo (toalhas); costas na parede **leste** (banho do térreo). Somam-se `duas` (2 cubas), `offwhite` (pedra off-white lisa) e `cobre` (metais de cobre fosco) |
| `shower` | Box: base + 2 vidros sem sombra + ducha. `acab3d: 'teto'` = box de parede a parede **até o teto** (2,69): painel fixo a leste + folha de correr a oeste, perfis e ducha de teto cromados (banho do térreo) |
| `toilet` | Vaso: bacia + assento + caixa acoplada. `acab3d: 'reto'` = linhas retas, base fechada até o piso (sifão escondido), caixa acoplada retangular e botão duplo cromado; frente p/ oeste (banho do térreo); `'reto cobre'` = botão de cobre |
| `table` | Mesa de jantar + 4 pernas |
| `chair` | Cadeira: assento cilíndrico + pernas + encosto voltado para fora da mesa |
| `stool` | Banqueta alta de balcão: assento de madeira estofado + 4 pés metálicos abertos + apoio de pés. Usar com `circ` (`r` = raio do assento, `h3d` = altura do assento, padrão 0,70). |
| `balcao` | Balcão **vazado**: tampo (cor `s.color`) + laterais finas nas pontas N e S; embaixo fica livre (joelhos, banquetas guardadas). Usa `h3d` como altura do tampo. `fecha3d: 'O'` fecha a face oeste até o piso. Balcão de refeições atrás do sofá e balanço da península (V1/V2/V3). |
| `torre` | Torre quente de embutir (forno + micro-ondas), frente p/ **sul** (`acab3d: 'N'` = p/ norte). Usada no canto sudeste da cozinha do V3. |
| `tank` | Tanque: pé + cuba |
| `shelf` | Estante vazada divisória: montantes + 5 prateleiras + livros coloridos + folhagens |
| `benchcorner` | Canto alemão: banco em **L** (assento 0→0,45 + encosto 0,45→0,85). Driver = **bbox do L** (rect transparente no 2D); encostos na face **N + L** (mN/mE altos). Bancos visíveis no 2D são `rect{no3d:true}` separados. |
| `plafon` | Plafon de rattan rente ao teto (usar com `circ`: `r`, `z3d` = base, `h3d` = altura): tambor trançado + difusor quente + canopla de latão. **Hoje sem uso** (saiu pela regra de iluminação) |
| `luzTeto` | Luz de teto de embutir (usar com `circ`: `r`; `z3d` = forro mais baixo, ex.: sob a escada): aro branco rente ao forro + difusor. `acab3d` = `'fria'` (limpeza, padrão) ou `'neutra'` (banheiros e closet); cores em `LUZ` |
| `wallcab` | Armário **aéreo**, frente p/ **SUL** (costas na parede norte). Carcaça + porta + fenda central + puxadores na base. Usa `z3d` (base) + `h3d`. |
| `wallcabW` | Armário **aéreo**, frente p/ **OESTE** (costas na parede leste, mE=s.e+s.de). `wallcab` espelhado — usado na coluna da geladeira. |
| `wardrobeE` | Guarda-roupa com portas voltadas p/ **LESTE** (costas na parede oeste). Espelho do `wardrobe` — usado no quarto (parede oeste mE=28,5). |
| `hood` | **Coifa**: canopy inox + boca de sucção escura + duto até o teto (z local **2,70**). Usa `z3d` como base (~1,55). Monta acima de uma janela-fita. |
| `washer` | — (removido — ponto daquela posição virou tapete/capacho) |
| `car` | **Carro** (referência de escala no piso da frente, V2+): carroceria + cabine de vidro + teto + 4 rodas (cilindros eixo N-S) + faróis/lanternas. `dn`=largura (~1,8 m), `de`=comprimento (~4,5 m); **frente aponta p/ LESTE** (+mE). `s.color` = cor da lataria. Assenta na base do piso (CPA=0,15 = topo do acesso GCPA). Não é parte da casa — só dimensiona o pátio/manobra. **Só no V2** (gate `if (v==='v2')` dentro do bloco da garagem): o V3 é render final, sem carros. |

> **Atenção:** `counter` e `chair` recebem `(g, s, model)` — precisam do array model completo. O dispatch já passa: `FURN3D[s.m3d](g, s, model)`.

### Iluminação e sol

- **Sombras** PCFSoft 2048², tone mapping ACESFilmic, saída sRGB.
- **Environment** RoomEnvironment + PMREM → reflexos suaves nos materiais Standard.
- `setSun3D(S, hora, mês)` = posição solar **real** para lat −29,96° (declinação por dia do ano + ângulo horário → vetor ENU mapeado pra cena).
- HUD inferior: slider 5h–19h + seletor de mês + relógio com elevação (`14:30 ☀29°`).
- **Céu físico** (`skyBackground`, chamado pelo `setSun3D`):
  - `THREE.Sky` (Preetham) com a direção do sol, renderizado num cubo de 256² (`CubeCamera`) só quando
    o sol muda e usado como `scene.background`. **Não é geometria**: não entra no SAO, no "Exportar p/ IA"
    nem no `far`.
  - O cubo é gravado em `LinearEncoding` e depois marcado `sRGBEncoding`, porque o shader do Sky já
    aplica a própria gama (senão sai branco-acinzentado).
  - Exposição própria `CEU_EXPOSICAO` = 0,35 (a cena usa 0,92), subindo até 4× com o sol baixo,
    para o pôr do sol ficar laranja.
  - Parâmetros em `CEU`. Sem `THREE.Sky`, volta a cor lisa.
- Bússola (canto sup. esq.) que gira com a câmera; N em vermelho.
- Vidros (`matGlass`, box/shower/glassdoor) têm `castShadow=false` → luz passa.

### Chão 3D

- **Satélite dos vizinhos:** plano de ~140 m com tiles ESRI (z18, maxNativeZoom), composto num canvas via `loadSatelliteTexture()`. Singleton `satGroundMat`. Fallback verde se CORS falhar. **Rebaixado p/ y=−1,05** (`satGroup.position.y`) — abaixo do ponto mais baixo da grama em declive, p/ o plano de contexto nunca ocultar o lote. É só backdrop; a leitura do lote/casa fica correta.
- **Grama no lote (inclinada):** plano de 2 triângulos (não mais axis-aligned) seguindo `grade(mE)` — frente (mE=0) em y=0, fundos (mE=40) em y=−1,0. `side: DoubleSide`. Textura procedural nítida.
- **Saia de terra (skirt):** quads verticais nas bordas frente/sul/norte do lote, do topo `grade(mE)` até a base `−1,05`, fechando o vão até o satélite rebaixado (evita "lote flutuando"). `matSoil` marrom.
- **Piso interno:** slabs `matFloor` em `CPA−0,025 → CPA` (sobem com a CPA=0,50).
- **Contorno âmbar** do lote acompanha o declive: `grade(mE)+0,02` (frente ≈0,02, fundos ≈−0,98).

### Declive do terreno — datum, CPA e perfil oficial

- **Datum 0 = calçada** (testada, mE=0). O solo segue o **perfil oficial** `PERFIL` (A01):
  `[[0, 0], [FACE.O, −0,30], [FACE.L, −0,50], [40, −0,80]]`; `grade(mE)` interpola entre os pontos.
  O fundo (−0,80) é decisão do cliente. Grama, saias e contorno seguem os trechos.
- **`CPA = 0,30`** — piso acabado 30 cm acima da calçada. **Garagem no mesmo nível** (`GCPA = 0,30`),
  sem degrau entre garagem e casa no V2/V3.
- **Escadas externas** (tabela `ESCADAS`): entrada (oeste, 4 espelhos de 0,15), porta de vidro
  (norte, 4 espelhos) e fundos (leste, 5 espelhos de 0,16); piso 0,30.
- **Calçada de proteção** (PCI: concreto de 0,50 em todo o perímetro): fonte única `calcadaTrechos(v)` (2D + 3D), medidas
  em `CALCADA` (largura 0,50, espessura 0,08, 2 cm acima do solo, seguindo o declive com quebra nos pontos do `PERFIL`).
  V1/V1.1: volta inteira + **patamar de 0,90** no pé das escadas de entrada e da porta de vidro (nivelado na chegada, nunca
  abaixo da grama). V2: só sul, leste e o norte depois da escada leste da plataforma (a garagem encosta no oeste).
  V3: igual, mas contornando a lavanderia nova e o patamar (`LAVX`). V3.1: o norte e o leste a partir do gourmet ficam sob o
  terraço e o gourmet. A escada dos fundos desce direto na grama.
- Embasamento e baldrame descem da `CPA` até `baseBot(e,de) = grade(e+de)` (nunca flutuam).
- **Aterro do canto sul removido** na migração (o projeto oficial não o mostra).
- As cotas de afastamento (`_dimLine3D`, Y=0,12) são planas de propósito (leitura tipo CAD).

### Cobertura

> **V1/V2 = laje plana + telhado embutido (caimento sul) + caixa d'água; V3 = telhado solar
> de uma água** (`SOLAR = rv === 'v3'`, ver "Telhado solar do V3" abaixo). O texto desta seção
> descreve a **laje plana** (V1/V2). No V3 o grupo `roof` recebe os *sheds* de telha metálica +
> usina FV no lugar da laje/platibanda.
>
> **Valores da casa (V1/V2) vêm das tabelas `COB`, `CAIXA_DAGUA` e `TOPO_LAJE`** (A01): laje 0,10,
> platibanda 0,85 × 0,15, beiral 0,60, caimento 0,10; caixa d'água sobre o banho (provisório, C8),
> topo 5,50. Os números soltos abaixo (fascia, `RH_S/RH_N`, `CX_*`, prumada SW) são do layout
> antigo e servem só para entender a lógica; **a tabela vence**.

Laje plana de concreto (não telhado de duas águas) — **V3 recebe 2º pavimento sobre ela**.  
Grupo `roof` = **fascia do beiral** (banda de 25 cm pendurada sob a laje, `fbb=CEIL3D+CPA−0,25
→ fbt=CEIL3D+CPA+0,16`, `BT=0,08`, faces sul/norte/leste) + laje (`CEIL3D+CPA → +0,16`) +
platibanda/mureta em **4 lados** (`pb=CEIL3D+CPA+0,16 → pbTop+0,42`, `tt=0,12`). Começa oculta.  
A **fascia + platibanda** fecham o beiral num plano vertical limpo: a platibanda esconde o
topo da casa/laje e a fascia é o **acabamento inferior (pingadeira)** que protege a parede da
chuva.

**Telhado embutido + caixa d'água (só na laje plana, V1/V2 — bloco `else` do `if (SOLAR)`):**
- **Telhado embutido, caimento p/ o sul:** **telha de fibrocimento ondulada** (PCI/Memorial; `rslab`, `name:'telha'`,
  material `matTelha` com `map = texTelha()` — ondas cinza que correm no sentido do caimento,
  `repeat.set(10,3)`) ACIMA da laje de forro (topo `slabTop = CEIL3D+CPA+0,16 ≈ 3,16`), **encaixada
  dentro do anel da platibanda**. Cotas: sul `RH_S = slabTop+0,06 ≈ 3,22` (baixa, acima da laje) →
  norte `RH_N = pbTop−0,10 ≈ 3,48` (alta, sob o topo da mureta `pbTop≈3,58`) → queda ~4%
  (`RPITCH=atan((RH_N−RH_S)/RD)`, `rotation.x=+RPITCH` = norte alto/sul baixo). **Recuada até a face
  INTERNA das platibandas** (`RGAP=0,015`): `tS=n0+tt+RGAP`, `tN=n1−tt−RGAP`, `tE=e1−tt−RGAP`, e
  `tW = hasGarage ? eW : eW+tt+RGAP` (oeste = junta no V2/V3, interno no V1) → **não atravessa as
  muretas** (sem z-fight na norte) e **cobre toda a laje interna** (sem cinza aparecendo).
  `BoxGeometry(tE−tW, 0,07, RD/cos(RPITCH))`, `RD=tN−tS`, centrada em `((tW+tE)/2, média, −(tS+tN)/2)`.
  **Cuidado:** a laje é `slabTop≈3,16` (NÃO 3,01) — a telha tem que ficar ACIMA disso, senão a
  metade sul fica enterrada na laje e o cinza aparece. **A telha é o que esconde os ferros de
  espera** (ver "Esperas") → visível só quando o ferro NÃO está à mostra.
- **Cubo da caixa d'água (centro):** casa de máquinas de concreto (`box3d`, `lajeMat`) no centro da
  laje (`CX_N=4,75`, `CX_E=27+OE`), base `CX_S=1,4` m, de `CEIL3D+CPA+0,16` (topo da laje) até
  `CX_TOP=4,4` (~1 m acima da platibanda). Abriga internamente o reservatório (~1000 L) elevado p/
  dar pressão. Ambos são filhos de `roof` (fase `PH.laje2`) → aparecem/somem com o botão "Laje".
- **`texTelha()`** (singleton `TEX3D.telha`, no keep-set do `disposeObject3D`): telha de
  fibrocimento ondulada procedural (base cinza `#a9aca8`, sem pintura).
- **Aba da prumada (canto SUDOESTE):** o **aba** (ressalto vertical de reboco `matWall` no canto SW
  da **fachada SUL**) é infra de concreto CONSTRUÍDA → renderizado no **bloco compartilhado
  V1/V2/V3** (mesmo `if (bv==='v1'||bv==='v2'||rv==='v3')` da caixa/aterro): persiste no V3 (não se
  demole concreto — vira pilastra da fachada). `box3d(1.65, 22.40+OE, 0.29, 0.32, −0.70, pbTopF)`
  (`pbTopF=CEIL3D+CPA+0,16+0,42≈3,58`): face oeste alinhada à face oeste da casa (mE 22,40), projeta
  ~0,25 m da face sul (1,90→1,65), do embasamento ao topo da platibanda, parando antes da janela da
  sala (mE 22,75). **O CANO e o dreno atrás dela ficam SÓ V1/V2** (`if (bv==='v1'||bv==='v2')`,
  obsoletos no V3): prumada `CylinderGeometry` Ø0,10 cinza escondida no bolsão (mN 1,74–1,84,
  y −0,30→3,05). Carimbados `_ph=PH.acab`.
- **Dreno pluvial até a rede pública (V1/V2, mesmo bloco):** do pé da prumada (canto SW) até a
  **frente do lote** (oeste, `mE=0` de cena = calçada), roteado em **"L" rente à DIVISA SUL**
  (`DIV_Z=−0,40` → mN≈0,40) p/ **NÃO passar sob a estrutura da garagem** (mN≥2 no V2): `P0=(22,58+OE,
  −0,30, −1,79)` [pé da prumada] → `P1=(22,58+OE, −0,33, DIV_Z)` [desce à divisa] → `P2=(0, −0,65,
  DIV_Z)` [corre até a frente]. Segmentos via helper `mkPipe(a,b)` (cilindro orientado por
  `quaternion.setFromUnitVectors((0,1,0), dir)`). O terreno cai da calçada (frente, ALTA, `grade(0)=0`)
  p/ os fundos → o dreno **desce em direção à rua** (caimento ~2%). Como o solo SOBE p/ a frente
  (`grade(casa)≈−0,43`), o trecho junto à casa fica **acima do solo (exposto)** e o resto enterra
  sob a grama — esse trecho é o **CANTO SUL** que o ATERRO cobre (a garagem já tem o seu aterro).
  `joelho` (esfera) no pé da prumada e na curva. **A prumada/aba SW e o dreno sul são SÓ V1/V2**
  (obsoletos no V3: o telhado do V3 cai p/ o NORTE, sem telha sul p/ drenar aqui).
- **Caixa de ligação + aterro — infra de SOLO compartilhada V1/V2/V3** (bloco `if (bv==='v1'||
  bv==='v2'||rv==='v3')`, logo após o bloco do dreno sul): a caixa/ligação pública persiste da obra
  do V1 e é **reusada pelo telhado solar do V3** (o coletor norte `drainV3` termina nela). **Caixa de
  ligação** (`box3d` 0,5×0,5, `−0,90→grade(0)+0,03`) na testada em mN 0,40, tampa rente ao solo;
  sempre visível no V3 (`_ph=PH.acab`; no V3 ph=7). No V1 segue o acabamento.
- **Aterro do canto sul:** removido na migração do V1 (o projeto oficial não o mostra; os ramais pluviais ficam enterrados).
Oeste = junta de dilatação → no **V1 standalone** tem **platibanda**, mas **sem fascia** (laje rente à parede). **Quando a garagem está anexada (V2/V3)** a borda oeste deixa de ser exposta — a laje da casa encontra a laje da garagem na junta e as duas leem como uma **superfície contínua**, então a platibanda oeste é **suprimida** (gate `if (!hasGarage)`, `hasGarage = rv∈{v2,v3}`).  
Toggle: botão "Laje: oculta/visível" via `set3DRoof(v, btn)`.

**Platibanda da garagem (V2 e V3):** platibanda no perímetro
**exposto** (sul/norte/oeste) + trecho leste-norte além da casa. Na junta com a casa
(leste, mN ≤ `n1`=7,5) fica **rente, sem platibanda** (lajes encostadas); só o trecho
norte exposto (mN `n1`→`gn1`) leva platibanda na leste, parando na boneca da coluna NE
(`ePN = GN1 − COL/2 − 0,12`). No **V3** a mesma laje é o teto do 2º piso.

**Junta casa↔garagem (V2/V3):** as duas lajes ficam no mesmo nível e se encontram **rente
na junta de dilatação, sem mureta e sem vão entre elas**. A borda oeste da casa vai até a
**linha da junta `GE1j = 22,5 − EW/2 − GAP = 22,37 + OE`** (= face leste da garagem) em
**todas as lajes**, encostando rente — sem beiral oeste, sem fresta, sem sobreposição:
- **Teto** (laje plana, **inclusive V1**): a borda oeste vai SEMPRE até a junta
  (`eW = 22,37 + OE`), **sem beiral nem platibanda oeste**. **O V1 não tem beiral oeste** —
  a laje termina rente à parede, p/ a expansão V2 (junta com a garagem) ser possível.
- **Laje 1** (intermediária, `floor2` V3): a laje da casa começa em `Egar`
  (= junta), sem beiral oeste.

### Telhado solar do V3 (uma água + usina FV)

No **V3** o topo da casa **não é laje plana** — é um **telhado de uma água (shed) caindo p/ o
NORTE** com módulos fotovoltaicos, no lugar da laje/platibanda. Duas águas **independentes**
(casa + garagem), respeitando a **mesma junta de dilatação** — nada emendado. Bioclimática
(lat −29,96°, hemisfério sul): água ao **norte** = sol; inclinação **~12°** (`PITCH`, realista
p/ telha metálica ~21%; o ~28° "ótimo solar" ficaria surreal, e 12° colhe ~92–95% e auto-limpa).

- **Flag:** `const SOLAR = (rv === 'v3')` em `buildBuilding3D`. Quando `SOLAR`, a casa e a
  garagem chamam `addShed(...)` em vez da laje plana + platibanda. V1/V2 seguem com laje plana.
- **Helpers (grupo `roof`):**
  - `tiltedSlab(mat, n0,e0,n1,e1, yEaveN, t)` — água = box fino girado `rotation.x = −PITCH`
    (eixo L-O); `yEaveN` = beiral norte (lado baixo); sul sobe `D·tan(PITCH)`.
  - `gableEnd(mE, wn0,wn1, yBot, yTopN0,yTopN1, thk, mat)` — empena/frontão trapezoidal
    (BufferGeometry) no plano `mE=cte`. Material `matGable = matWall.clone()` (DoubleSide).
  - `addShed(grp, n0,e0,n1,e1, yEaveN, wn0,wn1, we0,we1, o)` — água (`matMetalRoof`) + 2 empenas
    + fechamentos sul/norte + **grade de módulos FV** (`matPanel`), cada módulo girado `−PITCH`.
    `o.inset` (recuo das bordas, default 0,55; menor adensa), `o.panW0/panW1` (limites O/L da grade).
  - Casa: `addShed(roof, n0,e0,n1,e1, CEIL3D+CPA+0.16, 2.0,7.5, 22.5+OE,31.5+OE, { panW0: 24.5+OE })`
    — painéis começam 2 m a leste da junta p/ sair da sombra de fim de tarde da garagem (mais alta).
    Garagem: `addShed(roof, gn0,ge0,gn1,GE1j, GLAJE+0.16, GN0,GN1, GE0,GE1j, { inset: 0.45 })`
    (adensa a grade, garagem nunca sombreada) + **beiral leste** (`tiltedSlab` extra na junta GE1j).
  - **Sem platibanda na garagem quando `SOLAR`** (as empenas fecham o telhado; gate `if (!SOLAR)`).
- Os sheds ficam no grupo `roof` → `set3DFloor2` os ergue sobre o 2º piso e `set3DRoof` os
  alterna. Botão do V3 diz **"Telhado"** (`noun = (v==='v3') ? 'Telhado' : 'Laje'`).

### Calhas + dreno pluvial do telhado solar (V3) — grupo `drainV3`

Como os dois telhados do V3 caem p/ o **NORTE** (oposto ao caimento sul do V1), a água se
junta nos **beirais norte** — lado oposto à frente/rede pública (mE 0). Bloco `if (rv === 'v3')`
em `buildBuilding3D` (logo antes do 2º pavimento) monta o grupo **`drainV3`**:

- **Calhas** (U raso, `box3d`, `gutMat`) na borda norte de cada água, com as **mesmas bordas do `addShed`**
  (não números soltos): **garagem** mN `10,5 + COB.beiral` = 11,1 (mE do beiral oeste até o beiral leste sobre
  a junta) e **casa** mN `EIXO.N + BN_N` (mE `e0`→`e1`). Topo 3 cm acima da borda de baixo da telha. Caem p/ o
  oeste (esquemático, sem inclinação visível). Antes a da garagem ficava em mN 11,4 (beiral de 0,90 suposto) e
  flutuava 0,30 m à frente do telhado.
- **Prumadas** (`mkPipe3` Ø, cilindro): **garagem 2×Ø100** (`RP=0,05`) — **uma em cada coluna de
  canto NORTE**, descendo coladas à coluna (`gColN=10,5+RP`, face norte): `g1` no canto **NW**
  (lote mE 13,60) e `g2` no canto **NE/junta** (lote mE 22,27). **A coluna do meio NÃO leva cano.**
  Ambos caem em pilar cego (fora das janelas norte da garagem) e no recuo. **casa 1×Ø100** na
  **coluna de canto NW / junta**, **colada na face norte da parede** (`mN 7,65`, não mais flutuando
  em mN 8,4 à frente da janela do acesso / entrada). Cada prumada sai do **bocal no fundo da calha**, faz um
  **desvio a 45°** até a parede e desce (`prumada(e, n, pé, eaveN)`); joelho (esfera) nas dobras e no pé.
- **Coletor Ø150** (`RC=0,075`) rente à **divisa norte** (mN 11,9, `DZ=−11,9`): nós `N_h`(mE 16,9)→
  `N_g2`(16,77, junta)→`N_g1`(8,10, canto NW)→`N_c`(0,1, quina frente-norte)→`N_k`(0,1, mN 0,4). Laterais dos pés das
  prumadas sobem até o coletor. Invert **desce monotonicamente** (−0,55 → −0,88) = caimento contínuo
  p/ a frente; a cobertura (`grade−invert`) é **positiva em todos os nós** (0,13→0,88 m) → tubo
  sempre enterrado, nunca flutuando.
- **Caixa de ligação REUSADA do V1** (mesma posição frente-sul, mN 0,4; `box3d` `caixaMat3`): a água
  do V3 atravessa a frente (atrás do muro frontal) e cai na caixa/ligação pública existente — **1 só
  conexão no lote**. Só o trecho novo telhado→caixa é redimensionado (Ø150 vs Ø100 do V1).
- **Dimensionamento** (NBR 10844, i=150 mm/h): garagem ~270 L/min, casa ~190 L/min, total ~460 L/min.
  O Ø100 do V1 (~124 L/min) não carrega o V3 → coletor novo Ø150.
- **Cotas absolutas:** o telhado sobe p/ a cota do sobrado (`roof.position.y = CEIL3D+0,16`), então o
  `drainV3` (filho de `g`, ancorado ao solo) usa `EAVE_Y = (CEIL3D+CPA+0,16)+(CEIL3D+0,16) ≈ 6,02`.
  No V3 o telhado só é visível já elevado, então `EAVE_Y` é constante.
- **Visibilidade:** `drainV3.visible` acompanha o telhado — ligado em `set3DRoof` (`drain.visible =
  roof.visible`) e ocultado em `set3DFloor2` quando o 2º piso some (força o telhado a sumir junto).
- **Só V3** (gate `rv === 'v3'`) — não afeta V1/V2, que mantêm a prumada SW + dreno sul.

### Bugs resolvidos / armadilhas conhecidas

| Bug | Causa | Solução |
|---|---|---|
| Z-fight base de janelas | `win()` criava `rect('#fafafa')` capturado como sólido 3D | `no3d:true` no rect de fundo da janela |
| Porta parecendo fechada e aberta | Grade de caixilho gerada no vão fechado da glassdoor | Removida a grade do vão; ela existe só nas folhas |
| Z-fight piso × parede | Piso slab face externa coplanar com parede exterior | Piso insetado 1 cm das faces interiores |
| Paredes z-fight chão | Paredes começando em y=0 coplanar com topo do piso | `seg()` usa `z0adj=-0.01` quando `z0≤0` |
| Parede do depósito atravessando a fundação (V2/V3) | Paredes do depósito iam pelo pipeline GEO (sempre de z=0); piso da garagem é GCPA=0,15 → 15 cm de parede abaixo do piso, dentro do baldrame | `wall(..., {z0:0.15})` + pipeline usa `base=w.z0` nos `seg()` (assenta no piso) |
| Cabeceira dentro da parede | Cama terminava em mN=4,50 = face da parede | GAP=7 cm: cama vai até mN 4,43 |
| Vidro bloqueando luz | MeshStandard transparente ainda projeta sombra | `castShadow=false` em todos os vidros |
| Z-fight coluna×viga/parede | `matEmbase` (col.) e `matWall`/`lajeMat` têm faces coplanares (mesma mE, mN ou y=GLAJE) | `polygonOffset: true, factor:1, units:4` em `matWall` e `lajeMat` — colunas sempre vencem |

### Regra: `polygonOffset` — Z-fight entre materiais coplanares

Hierarquia de prioridade (quem aparece na frente quando faces são coplanares):

| Material | offset | Prioridade |
|---|---|---|
| `matEmbase` (colunas, baldrame) | nenhum | **1º — sempre vence** |
| `matWall` (paredes) | factor:1 / units:4 | 2º |
| `lajeMat` (vigas, laje, platibanda) | factor:2 / units:8 | 3º |

**Regra:** toda nova geometria deve herdar o offset do seu "tipo". Se criar novo material coplanar com `matEmbase`, adicione o offset de `matWall`. Vigas e laje nunca devem ter o mesmo offset de `matWall` (causa z-fight).

Situações cobertas:
- Face de coluna × face de parede (mesma mE ou mN) → coluna vence ✓
- Face de viga × face de parede (VW=EW=0,20 m, mesma posição) → parede vence ✓
- Topo de parede × topo de coluna (mesmo y=GLAJE) → coluna vence ✓

---

### Padrão V2 — garagem usa `{no3d:true}` + `box3d` manual (não pipeline GEO)

**Por quê não usar o pipeline GEO para as paredes da garagem?**  
O extrusor de paredes (`walls.forEach`) inicia em `z=0` e vai até `CEIL3D+CPA=2,85 m`.  
O piso da garagem é `GCPA=0,15 m` (igual a `CPA=0,15 m`). No V2 casa e garagem ficam no mesmo nível — sem degrau de transição.

**Padrão correto para paredes da garagem:**
```javascript
// 2D — visual apenas; NÃO registra no GEO
lys.push(wall(n1, e1, n2, e2, 0.20, { no3d: true }));

// 3D — box manual assentado no GCPA
g.add(box3d(n - 0.10, e,       0.20, len,  GCPA, GLAJE, matWall)); // parede E-O
g.add(box3d(n,       e - 0.10, len,  0.20, GCPA, GLAJE, matWall)); // parede N-S
```

**Cotas de referência da garagem:**
- `GCPA = 0.15` — piso da garagem (15 cm acima da calçada/datum; entrada quase plana para o carro)
- `GLAJE = CEIL3D + CPA = 2.85` — teto da garagem = teto da casa
- `EW = 0.20` — espessura de parede externa (centrada: ±0,10 m em torno da linha)
- **Declive:** colunas (12) e baldrame (`gbSides`) descem da `GCPA` até `baseBot(e,de)=grade(e+de)` — assentam no terreno em declive sem flutuar (a garagem fica na frente/oeste, terreno mais alto, ~0,3–0,5 m de base exposta). Mesmo `baseBot` da casa, em escopo na `buildBuilding3D`.

**Paredes da garagem — estado:**
| Parede | mN/mE | 2D (`wall`) | 3D (`box3d`) |
|---|---|---|---|
| Sul | mN=GN0=2,0 | ✅ `no3d:true` | ✅ `GCPA→GLAJE` |
| Norte | mN=GN1=10,5 | ❌ removida (estrutura aberta) | ❌ removida |
| Leste superior | mE=GE1=22, mN 7,5→10,5 | ❌ removida | ❌ removida |
| Leste inferior | mE=GE1=22, mN 2,0→7,0 | ✅ (parede da casa, base comum) | ✅ (pipeline GEO) |
| Oeste (portão) | mE=GE0=13 | ⬜ pendente | ⬜ pendente |

> A garagem é **estrutura aberta** (colunas + laje + baldrame de perímetro). Só a parede **sul** existe; norte e leste-superior foram removidas (tinham sido adicionadas por engano). O baldrame (`gbSides`) continua nos 4 lados como fundação.

---

### Renderização

`init3D(v)` cria cena/câmera/OrbitControls/luzes/HUD **uma vez** e reconstrói o prédio a cada abertura.  
`render()` chama `init3D` quando `sec === '3d'`.  
Fallback de dimensões (W=960, H=520) + `ResizeObserver` quando container ainda sem largura.

> **V1, V2 e V3** têm cena 3D ativa (`#scene3d-v1`, `#scene3d-v2`, `#scene3d-v3`). V2/V3 renderizam casa + garagem. **V3** tem 2 botões: `2º piso` (`set3DFloor2`) + `Laje` (`set3DRoof`) — ver seção "V3 — Sobrado (pilotis)".

---

## Passeio em 1ª pessoa (botão "Caminhar", V1/V2/V3)

Botão criado por `buildWalk3D` (anexado à `.scene3d-toolbar` de cada cena). Estado em `S.walk`.

- **Sem tabela de colisão:** usa a própria cena. `walkGround` = raio p/ baixo (terreno, pisos,
  degraus, laje do 2º piso); `walkBlocked` = raios horizontais a 0,45 / 1,0 / 1,65 m acima do pé
  (paredes, pilares, guarda-corpo, vidro, móveis). Degrau até `WALK.passo` = 0,40 m sobe sozinho →
  a escada da garagem (V3) e as escadas externas funcionam andando. Portas abertas = vão livre.
- **Malhas candidatas** (`walkCollect`): todas as malhas visíveis do `S.group` com a caixa no mundo;
  recalcula quando `w.geoDirty` (entrar no passeio, rebuild, `applyBuildPhase`). Malha com
  `userData.noWalk` é ignorada. Caixas > 30 m (grama) só contam como piso.
- **Ao entrar:** mostra teto/laje/telhado e o 2º piso (V3), esconde cotas (sprites/linhas) e os
  outros botões; câmera fov 70, near 0,05, olho a 1,60 m. **Ao sair:** restaura tudo.
- **Controles:** W A S D / setas, Shift corre, Q/E giram; arrastar no canvas olha; joystick
  (`.walk-joy`) no canto inferior direito; select "Ir para" com os lugares de `walkPlaces(v)`.
- **Loop:** no `animate`, com o passeio ligado `walkTick(S, dt)` substitui o `controls.update()`
  e liga `_dirty` só quando a câmera muda.
- **Luz interna à noite** (`nightLights`, chamado por `setSun3D` e pelo passeio): 6 `PointLight`
  quentes nos ambientes mais próximos de quem olha (`walkRooms`, mesmo nível primeiro). Só entram
  na cena com o sol abaixo de ~3° (adicionar/remover luz recompila shaders uma vez). O slider de
  horário vai até 22h.
- **Lugares novos:** acrescentar em `walkPlaces` (coordenadas renderizadas, `nivel: 1` = 2º piso).

## Exportar p/ IA (botão `.btn-ia`, V1/V2/V3)

Gera material de entrada para geração de imagem realista a partir da vista atual. Funciona na órbita
e no passeio, e o botão continua visível durante o passeio.
- **Código:** `buildExportIA3D` cria o botão e `exportIA3D(v, host, S)` faz a captura.
- **Captura** a 1920 px de largura, sem cotas (sprites e linhas), copiando o canvas logo após o
  `render`, sem `preserveDrawingBuffer`. Gera três imagens:
  - **render limpo**;
  - **profundidade linear**: `ShaderMaterial`, perto = branco, alcance de 10 m no passeio; vidro e
    transparentes somem;
  - **linhas**: `iaLinhas` aplica Sobel na profundidade e soma as dobras de normal, branco no preto.
- **Depois** restaura materiais, fundo, tamanho e aspecto do renderer e seta `_dirty`.
- **`iaPrompt`:** ambiente mais próximo pelo `walkPlaces`, mês e hora do slider, altura do sol
  (`S.elevDeg`), lente equivalente pelo `fov` e materiais. **Ao mudar acabamentos, atualizar o texto aqui.**
- **`iaPainel`:** painel com as três imagens, prompt editável, "Copiar prompt", "Baixar prompt" e "Baixar tudo".
- **Uso:** ChatGPT, Gemini ou apps de interiores recebem o render e o prompt. No ControlNet, a
  profundidade vai no controle "depth" e as linhas no "canny"/"MLSD".

## Modo foto (botão `.btn-foto`, V1/V2/V3)

Pós-processamento ligado só quando pedido, para o uso normal (e o celular) continuar leve. Continua
visível no passeio.
- **Libs:** `FOTO_LIBS` (r128 `examples/js`: `EffectComposer`, `RenderPass`, `ShaderPass`, `SAOPass`,
  `UnrealBloomPass`, `SMAAPass`, `RoundedBoxGeometry`, `GLTFLoader` e shaders). São carregadas no 1º uso (`loadFotoLibs`) e ficam também no `CDN` do `sw.js`.
- **`fotoComposer(S)`:** alvo `WebGLMultisampleRenderTarget` em meia precisão no WebGL2 (mantém o MSAA).
  Passes: `RenderPass` → `SAOPass` (oclusão de ambiente) → `UnrealBloomPass` (brilho suave) →
  `GammaCorrectionShader` → `SMAAPass` **só sem WebGL2** (sem MSAA no alvo).
  - **Bloom** (`FOTO_BLOOM`: força 0,2, raio 0,3, limiar 0,93): só o que já é quase branco brilha.
    Valores mais fortes lavam a cena à noite (paredes brancas perto das luzes).
  - Caminho WebGL1 testado bloqueando o contexto `webgl2` no navegador de teste (5 passes, sem erros).
  - O tone mapping ACES continua nos materiais: sem SAO, a imagem sai igual à normal (diferença ~1,7/255).
- **No `render()`:**
  - o fundo (`Color`) passa para linear antes de renderizar (senão a gama o clareia);
  - o raio do SAO é em pixels, então ele se ajusta à distância da câmera (`FOTO.saoKernelRadius` vale
    para ~2,5 m);
  - **a câmera vê até 150 m enquanto renderiza**: com o `far` de 500 a profundidade fica grossa e o SAO
    vira ruído manchado nas superfícies planas.
- **Ajuste:** os valores ficam em `FOTO` (intensidade 0,02, escala 6, raio 14, bias 0,6).
- O loop `animate` chama `S.foto.render()` no lugar de `renderer.render`; `resize3D` repassa o tamanho.
- O "Exportar p/ IA" continua usando o render normal (com as texturas, se o modo foto estiver ligado).
- **Texturas reais (`FOTO_TEX`, pasta `tex/`, 8 JPG de 512 px, ~225 KB):** CC0 do Poly Haven, só no modo foto.
  - Piso `marble_01` (cor, relevo e rugosidade), reboco `white_plaster_02` (só relevo), sofá `rough_linen`
    (só relevo), balcão de madeira `oak_veneer_01` (cor e relevo) e grama `sparse_grass` (só relevo:
    a cor da foto é marrom e fica o verde do lote).
  - `piso_cor` e `madeira_cor` foram clareados (média ~226/216/198 e ~196/158/110) a pedido do cliente, para
    ficarem perto do porcelanato claro e da madeira mel do modo normal.
  - Os materiais são marcados com `userData.foto` (`piso`, `parede`, `grama`, `tecido`, `madeira`).
    `applyFotoTex(S, on)` troca os mapas e guarda os originais em `userData.orig`. `uvMundo` reescreve as
    UVs em metros do mundo (`tam` por repetição) e guarda as originais. Ao desligar, tudo volta e a imagem
    fica idêntica à normal.
  - `init3D` reaplica as texturas no prédio reconstruído; `disposeObject3D` preserva `_fotoTexMap`.
  - Material novo que deva ganhar textura: marcar `userData.foto` com uma chave de `FOTO_TEX`.
  - Para trocar uma textura: baixar do Poly Haven (`api.polyhaven.com/files/<id>`), reduzir para 512 px
    e salvar em `tex/<chave>_cor|_relevo|_rug.jpg`.
  - **Ao trocar um JPG de `tex/`, subir `TEX_VER`** (vai como `?v=` na URL) **e o `CACHE` do `sw.js`**: o app
    instalado guarda as imagens (cache primeiro) e o celular continuaria mostrando a versão antiga.
- **Quinas arredondadas (`applyFotoQuinas`, `FOTO_QUINA` = 1,2 cm):**
  - Toda peça criada por `fbox` (móveis) recebe `userData.quina`. No modo foto, a caixa vira
    `RoundedBoxGeometry` do mesmo tamanho, com raio de no máximo 1/4 do lado menor (puxadores e pés finos).
  - A geometria original fica em `userData.geoOrig` e volta ao desligar.
  - Ordem: ao ligar, quinas antes das texturas (as UVs do mundo vão para a geometria nova); ao desligar,
    texturas antes.
  - Paredes, lajes e esquadrias (`box3d` direto) continuam retas.
- **Vidro com reflexo (`FOTO_TEX.vidro`, `VIDRO_FRAG`):**
  - Materiais marcados `userData.foto = 'vidro'`: `matGlass` (janelas), box do banho, porta de correr
    (`slidingdoor4`) e folhas de vidro.
  - No modo foto ficam quase brancos e lisos, com `envMap` = céu do slider (`S.ceu.rt.texture`), e a
    opacidade passa a depender do ângulo (Fresnel): 0,07 de frente e até 0,62 de lado.
  - Feito por `onBeforeCompile`, trocando a linha `gl_FragColor = vec4( outgoingLight, diffuseColor.a );`
    (o r128 não tem o trecho `output_fragment`), com `customProgramCacheKey` próprio.
  - Desligar restaura cor, opacidade, `envMap` e o shader.
- **Decoração da sala e cozinha (`DECOR_SALA`, `applyFotoDecor`, pasta `modelos/`, ~3,6 MB):**
  - Modelos glTF CC0 do Poly Haven, com texturas reduzidas para 512 px. Carregados pelo `GLTFLoader`
    só no modo foto (V1/V2/V3, térreo), no grupo `decorFoto`.
  - Peças escolhidas por critério de design (aprovadas pelo cliente):
    - 2 pendentes de vidro lapidado com latão (`proc: 'pendente'`) sobre o balcão de refeições (luz que
      delimita a zona de refeição);
    - planta `potted_plant_02` na varanda norte, ao lado da porta de vidro (o hall não comporta: a porta
      de entrada varre o canto);
    - almofadas `throw_pillows_01` no sofá, com a textura recolorida em verde-oliva;
    - vaso `ceramic_vase_02` na ponta norte do balcão;
    - planta `potted_plant_02` (altura 0,48) na ponta norte do rack da TV (no piso fecharia a passagem do hall);
    - suculenta `potted_plant_04` junto à janela da cozinha;
    - galeria de 5 quadros (`proc: 'quadro…'`, arte desenhada em canvas, `ARTE`) na parede sul da sala.
    - Poucas peças, porque o cliente evita objetos que juntam poeira.
  - Posição por tabela: `n`/`e` renderizados; `base`/`topo` acima do piso; `altura` (escala); `rot`;
    `parede: 'sul'` encosta a face fina na parede.
  - Os clones compartilham geometria e material com o modelo em cache (`_decorCache`), por isso levam
    `userData.semDispose`, e o `disposeObject3D` os ignora.
- **Plantas (`applyFotoPlantas`, pedido do cliente: plantas mais realistas)** — só no modo foto; o modo normal continua com os tufos:
  - Os tufos da área externa do V3.1 são fundidos por tipo e cor no grupo `plantasExt` e marcados `userData.fotoPlanta`
    com os centros em `userData.centros`. Tipos: `'arbusto'` (canteiro do muro norte), `'sebe'` (cerca viva sul),
    `'parede'` (trepadeiras do muro norte e da grade sul); a parreira do V3 usa `'teto'`.
  - `'arbusto'` some e os slots de `plantasExt.userData.slots` viram plantas reais instanciadas (`InstancedMesh` por variante
    do modelo): vinca `periwinkle_plant` e arbusto baixo `shrub_03` (Poly Haven, CC0, em `modelos/`, texturas de 512 com o
    recorte do `Alpha` no PNG da cor). Cada arquivo traz várias variantes lado a lado; o slot escolhe uma (`v`).
  - `'sebe'`, `'parede'` e `'teto'` trocam a geometria por **cartões de folha** (`cartoesFolha`: planos com folhas recortadas
    desenhadas em canvas, `texFolha`: `'sebe'` miúda e densa, `'miuda'` da trepadeira, `'uva'` lobada da parreira), `alphaTest`
    + `customDepthMaterial` para a sombra seguir as folhas. A cor do material original continua (a parreira muda com o mês:
    `parreiraEstacao` é chamada de novo ao ligar e desligar).
  - Ao desligar, a geometria e o material guardados (`geoOrig`/`matOrig`) voltam. Texturas de folha ficam no keep-set do `disposeObject3D`.
  - Não há modelo CC0 das espécies exatas (murta, podocarpo, camélia, jasmim); arbustos glTF esticados ficaram ralos, por isso a cerca viva é de cartões.
- **Tapete da sala** (V1/V2/V3, 2,0 × 1,6 de lã de trama grossa, `rug` com `acab3d: 'la'` → `texLa` + borda, layout
  normal, não só modo foto): do pé do rack até a frente do sofá, delimitando a sala.

---

## Performance 3D — padrões a NÃO regredir

Revisão de performance/corretude do 3D (contra as skills Three.js em `.claude/skills/`).
Ao mexer no 3D, respeitar estes padrões:

### Render sob demanda (`_dirty`)
O loop `animate` **só desenha quando `S._dirty` é true** (e o painel está visível —
`host.offsetParent !== null`). Antes desenhava ~880 draw calls/frame a 60fps para sempre,
inclusive em painéis ocultos.
- **Câmera:** o evento `'change'` do OrbitControls seta `_dirty` (cobre a inércia do damping).
- **REGRA:** qualquer coisa que mude a cena fora de um movimento de câmera **precisa setar
  `S._dirty = true`** (ou o `scenes3d[v]._dirty`), senão a mudança só aparece quando o
  usuário mexer a câmera. Já religados: `init3D` (rebuild), `setSun3D`, `applyBuildPhase`,
  `set3DRoof`, `set3DFloor2`, `set3DEsperas`, `resize3D` e o callback async do satélite.
  **Ao adicionar um novo botão/toggle/animação 3D, setar `_dirty` no fim dele.**
- `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))` — cap p/ telas hidpi.

### Dispose ao reconstruir (`disposeObject3D`)
`init3D` reconstrói o grupo a cada abertura e chama `disposeObject3D(grupoAntigo)` p/ liberar
GPU. **Preserva os singletons compartilhados** entre cenas: texturas `TEX3D.*` e
`satGroundMat` (+ seu mapa). **Ao criar um novo singleton de textura/material compartilhado
entre rebuilds, adicioná-lo ao keep-set do `disposeObject3D`** (senão vira textura quebrada).

### Materiais de móveis memoizados (`fmat`)
`fmat()` memoiza por assinatura num cache **por-build** (`_fmatCache`, resetado no início de
`buildBuilding3D`) → materiais idênticos de móveis são reusados (V1: 241 → 91 materiais).
**Não mutar um material de `fmat` depois de criado** (ele é compartilhado).

### Sombra do sol
`sun.shadow.camera.near/far = 50/125` cercam a distância fixa `R=90` do sol ao alvo (o
conteúdo cai entre ~55 e ~117 ao longo da luz em todo o slider 5h–19h). Shadow camera
ortográfico → precisão **linear** em `[near,far]`; não afrouxar sem re-medir. `d=16`
(meia-extensão) é tradeoff cobertura×resolução — não expandir sem motivo (borra tudo).

### Three.js r128 — APIs que MUDARAM no r160+ (skills assumem r160+)
As skills em `.claude/skills/` (`cloudai-x/threejs-skills`) foram auditadas contra **r160+**,
mas o projeto roda **r128**. Se copiar exemplo das skills, traduzir estas APIs:

| r128 (nosso) | r152+ / r160 (skills) |
|---|---|
| `renderer.outputEncoding = THREE.sRGBEncoding` | `renderer.outputColorSpace = THREE.SRGBColorSpace` |
| `texture.encoding = THREE.sRGBEncoding` | `texture.colorSpace = THREE.SRGBColorSpace` |
| `THREE.LinearEncoding` (default de textura) | `THREE.LinearSRGBColorSpace` / `NoColorSpace` |
| `BufferGeometryUtils.mergeBufferGeometries()` | `mergeGeometries()` |
| `import` de `examples/jsm/…` | idem (as skills usam `three/addons/…`) |

> **Encoding:** toda textura de **cor** (canvas/satélite) precisa de `encoding = sRGBEncoding`
> no r128, senão sai lavada (dupla conversão). Já aplicado em `canvasTex`, satélite e nos
> sprites de cota.

---

## Layout V1 — projeto oficial (migrado) ✅

Planta da arquiteta (prancha A01), migrada em camadas — estado e itens provisórios em
`docs/RECONCILIACAO-V1.md`. **A fonte é o código** (`FACE`, `EIXO`, `VAOS`, `JANELAS`, `ESCADAS`,
`PILARES`); as medidas abaixo são renderizadas (já com `OE`).

### Casa
- **Faces externas:** mN 2,00→7,75 × mE 17,00→25,10 = 5,75 × 8,10 m = **46,57 m² construída**,
  **40,38 m² útil**. Paredes de 0,15 (externas e internas).
- **Eixos:** sul 2,075 · longitudinal 4,725 · norte 7,675 (mN); oeste 17,075 · hall 18,375 ·
  banho 19,825 · serviço 21,275 · leste 25,025 (mE).

### Cômodos
| Cômodo | Faixa | Útil | Área |
|---|---|---|---|
| Hall | sul, mE 17,15→18,30 | 1,15 × 2,50 | — |
| Banho | sul, mE 18,45→19,75 | 1,30 × 2,50 | 3,25 m² |
| Lavanderia | sul, mE 19,90→21,20 | 1,30 × 2,50 | 3,25 m² |
| Dormitório (**cozinha no V3**) | sul, mE 21,35→24,95 | 3,60 × 2,50 | 9,00 m² (Caixa ✓) |
| Cozinha e sala de estar | norte, mN 4,80→7,60 | integradas | 24,88 m² |

### Portas (`VAOS`) e janelas (`JANELAS`)
- Entrada (oeste, 0,90) · banho (parede do hall, 0,60) · porta de vidro de correr (norte, 1,60,
  2 folhas) · fundos (leste, 0,80) · dormitório e lavanderia (parede longitudinal, 0,80 / 0,70).
- **V3:** saem a porta do dormitório (a parede some) e a da lavanderia para o hall; a despensa (antiga lavanderia) abre para a
  cozinha por porta de correr de 1 folha, 0,90, na parede leste (`VAOS.despCoz`). `VAOS.lavDespensa` ficou sem uso.
  A janela leste do dormitório (`id: 'dormL'`) fecha: fica dentro da lavanderia nova.
- Janelas: banho e lavanderia (sul, 0,80, peitoril 1,50) · dormitório (leste 1,40 e sul 1,40,
  peitoril 0,90) · sala (norte 1,20, peitoril 1,10) · cozinha (norte 1,20, peitoril 1,10, verga 1,60).

### Cozinha (V1/V2/V3) — planejados
- **Todos os armários altos e aéreos (cozinha, despensa, lavanderia) vão até o teto** (2,69, sob o forro de 6 mm): menos poeira em cima e mais espaço (decisão do cliente).
- **Bancada a 0,95 m** (sob medida: cotovelo do cliente ~1,10 m) na parede norte, do pilar à parede
  leste: cooktop de indução com coifa embutida + pia sob a janela.
- **Península** a oeste da bancada (mesma altura) com 3 banquetas (assento 0,65).
- **Parede leste:** geladeira junto da porta dos fundos (frente alinhada a 0,65), balcão em L com o
  canto. Sem armário sobre a porta dos fundos (decisão do cliente).
- **Aéreos de 1,65 até o teto (2,69, sob o forro), profundidade 0,35** (norte e leste sobre o balcão) → folga de 0,70 m sobre
  a bancada; sobre a geladeira também 0,35 (1,65 → teto), igual aos demais (decisão do cliente); por isso a geladeira tem no máximo 1,60. Ficam acima da janela da cozinha
  (verga 1,60) e o cliente prefere armário a prateleira (poeira).
- **Mesma sala e cozinha no V1/V2/V3** (decisão do cliente; o layout nasceu no V3): no V3 a despensa guarda o
  resto, a cozinha aberta fica com o essencial e todos ficam virados para a sala.
  - **Península de preparo** (que também serve de mesa): gabinete 0,45 + balanço de 0,25 para o oeste (`balcao`).
  - **Balcão de refeições vazado atrás do sofá** (0,44 × 1,75, h 0,95): quem come fica de frente para a TV.
    As 3 banquetas servem aos dois balcões e ficam guardadas embaixo dele. A face encostada no sofá é fechada
    até o piso (`fecha3d: 'O'`, decisão do cliente): sem vão nem quina viva entre os dois.
  - Sofá 0,25 m para oeste (TV a 1,95 m).
  - **Cooktop na parede norte** (saída do exaustor), 0,155 m para leste, deixando 0,275 de apoio depois do
    canto da península (mais o tampo do canto). A pia fica 0,15 m para leste, ainda sob a janela.
  - **Lava-louças de 60 cm** entre o cooktop e a pia (vão de 0,69), centrada pelo `LV_E`. Também no V1/V2 (vão 0,695).
  - Folgas: 1,00 entre o balcão e a península, 1,15 até a porta da despensa.
  - Variáveis `CK`/`PI`/`SF` em `buildLayers`.
  - **Lixeira sob a pia** (2 baldes: orgânico e reciclável): o gabinete da pia (`sink` com `acab3d`) tem 2 portas e uma
    **portinhola basculante** no alto da porta leste (empurra e joga sem abrir o armário). A ponta leste da bancada é canto
    cego (o balcão em L fica na frente), por isso a lixeira não vai lá.
  - **Cantinho do café** na ponta leste da bancada norte (fora da janela): cafeteira e air fryer, de uso diário (`cafeteira`,
    `airfryer`). Liquidificador, batedeira e similares ficam guardados na despensa (decisão do cliente).

### Acabamentos da sala, cozinha e hall (V1/V2/V3) — paleta do cliente
Referência: fotos de interiores enviadas pelo cliente (paleta quente e terrosa). Cores em `COR_INT` (topo do script).
- **Paredes internas:** cor por cômodo em `COR_COMODO` (decisão do cliente, 2026-12-03: tudo claro, teto branco, tons que ficam bem
  na luz quente). Sala, cozinha e hall = **linho** `#ede4d3` (`COR_INT.parede`, antes Areia do Deserto), em painéis finos de 6 mm sobre a face
  interna (mesma técnica do azulejo do banho; os vãos saem do próprio modelo, `openings`; marcados `foto: 'parede'`).
  Nos outros cômodos a cor vai na própria face interna das paredes e pilares, no bloco da fachada (`pinta`): zonas `Zt` (térreo) e
  `Zs` (2º piso) em coordenadas de código; a 1ª zona que contém o ponto a 12 cm da face vence.
  - Lavanderia **menta** `#dfe7da` · dormitório V1/V2 **rosa-chá** `#ead6cc` · despensa V3, vestíbulo, closet e corredor **off-white quente** `#f2ede4`
  - Estar/cinema do 2º **greige** `#ddd3c5` · suíte **rosa-argila** `#e7d1c3` · escritório **sálvia** `#dce0cc` · quarto 1 **rosa-chá** · quarto 2 **palha** `#efe3c6`
  - Banheiros (azulejo/porcelanato), garagem e depósito ficam brancos. Verde fora da sala (brigaria com o azulejo sálvia e a base mint;
    sob 2700 K o verde amarela, por isso só onde se usa de dia). As cores passam por `convertSRGBToLinear` (render ≈ amostra de tinta).
  - Cômodo novo ou parede que mudou de lugar: ajustar as zonas `Zt`/`Zs`.
  - Caixa de parede (`matWall`) que cruza o limite de 2 zonas é **cortada no eixo** antes da pintura (cada pedaço pega a cor do seu cômodo; o corte fica escondido dentro da parede transversal). Os pedaços são adicionados sem carimbo novo (mantêm o `ph`).
- **Faixa de azulejo Portobello Gouache Mer** (`texGouache`, verde-sálvia artesanal, peças de 10 cm, brilhante) de
  0,95 a 1,65 m: parede norte do pilar à leste (por baixo da janela da cozinha) e parede leste sobre o balcão em L.
- **Marcenaria** (`acab3d` nos `opts` do `rect`: `'coz'` = base mint + quartzo; `'pen'` = base mint + tampo de madeira):
  base **MDF Mint** (Duratex), aéreos claros (`COR_INT.aereo`), bancada em **quartzo creme**, **península com tampo
  único de madeira mel** (cobre o balanço; o `balcao` do balanço usa `acab3d: 'semTampo'`), puxadores redondos e
  **torneira gourmet de latão**. Peças sem `acab3d` (lavanderia, despensa, 2º piso) mantêm as cores neutras.
- **Luz na cozinha** (o cliente achou o trilho com spots "cara de estúdio"): **luz de limpeza fria de embutir** no centro do teto
  (`luzTeto`; antes um plafon de rattan, trocado pela regra de iluminação) + **spots redondos de embutir sob os aéreos** em luz neutra (Ø 6,4 cm, um a cada ~0,60 m, `acab3d: 'cozSpot'` no `wallcab`/`wallcabW`,
  helper `spotsSobAereo`) sobre a bancada norte e o balcão leste; sobre a geladeira, não. **Sem fita de LED** em lugar nenhum:
  o cliente acha que deixa a casa com cara de shopping ou consultório.
- **Sofá caramelo/conhaque** em tecido impermeável (`COR_INT.sofa`; o cliente não quer sofá claro por causa de
  manchas) com **manta areia** no braço norte (`acab3d: 'manta'`). Base, braços e almofadas derivam do `s.color`.
- **Modo foto:** almofadas `throw_pillows_01` recoloridas em **oliva**; **pendentes de vidro lapidado com latão** e **galeria de 5 quadros** com arte
  própria na paleta (parede sul da sala) — peças feitas no código (`decorProc`, `proc:` no `DECOR_SALA`).
- **Tetos e vigas internas em branco fosco** (`COR_INT.teto`, `matTeto`): forro fino de 6 mm sob a laje
  (`forroCasa`; no V1/V2 fica no `roof` e aparece com a laje, no V3 fica no `floor2` sob a laje 1; o 2º piso tem
  o seu sob a laje 2). As vigas do térreo trocam de concreto (`lajeMat`, fases de obra) para pintadas na casa
  pronta pelo mesmo `userData.pilar` dos pilares; as do 2º piso já são pintadas.
- **Canto da TV (parede oeste):** painel ripado de madeira mel do piso ao teto (2,0 m, centrado na TV), rack de madeira
  com portas de palhinha (1,80 × 0,40 × 0,55, sobre pés) e TV de 55" (mínimo pedido pelo cliente), base a 0,78. Sem fita de LED.
  Luz indireta: 2 arandelas de latão com cúpula de linho (base 1,42) presas no painel, uma de cada lado da TV.
- **Cortinas de linho cru** do forro ao piso na parede norte da sala (porta de vidro e janela), num trilho embutido, abertas
  em 3 maços: oeste da porta, entre a porta e a janela, leste da janela. A luminária de tripé saiu (o canto noroeste é da cortina).
- Fora por decisão do cliente: prateleira aberta com potes e estante de livros (juntam poeira).

### Fachada (V1/V2/V3, todas as etapas) — areia quente
- **Cor `COR_EXT.fachada` = `#e3d5bf`** (areia quente, escolha do cliente em 2026-12-03 entre areia / argila clara / terracota,
  depois de ver os esboços no 3D). Motivo: o cliente não quer casa cinza "sem graça" e as esquadrias são de alumínio branco,
  que precisam de uma parede um pouco mais escura que o branco para aparecer. Absortância ~0,35: fresca no sol de oeste e norte.
- **Só as faces externas** (`pintaFachada`, bloco no fim do `buildBuilding3D`): paredes (`matWall`) e pilares (`matPilar`) são
  caixas com um material por face (+x, −x, +y, −y, +z, −z). Cada face lateral testa um ponto 12 cm à frente contra o volume
  fechado do pavimento: térreo = casa + núcleo do vestíbulo/escada (no V2/V3); 2º piso = casa + garagem. A garagem aberta
  (pilotis) conta como fora. Dentro continua branco; topos das paredes também.
- Empenas do telhado solar (`matGable`): inteiras. Platibanda, volume da caixa d'água e bordas da laje (V1/V2, `lajeMat` no
  `roof`): pintadas só na casa pronta, pelo mesmo `userData.pilar` dos pilares (concreto nas etapas da obra).
- `applyFotoTex` aceita malhas com material por face (o relevo de reboco do modo foto vale nas duas cores).
- A cor sai convertida de sRGB para linear (`convertSRGBToLinear`), para o render ficar perto da amostra de tinta.

### Iluminação — regra do cliente (todos os ambientes, V1/V2/V3)
- **Limpeza:** luz de teto **direta, forte e fria** (6500 K, `LUZ.fria`), uma luminária lisa de embutir no forro por ambiente
  (`luzTeto`). Substituiu os plafons de rattan da cozinha e do hall.
- **Dia a dia:** luz **indireta e quente** (2700 K, `LUZ.quente`): arandelas, abajures, luminárias de chão. Sem fita de LED.
- **Exceções, luz neutra** (4000 K, `LUZ.neutra`, cor real): spots de preparo sob os aéreos da cozinha (`SPOT_LUZ`), teto e
  espelho dos banheiros, e o closet (ver a cor da roupa).
- **Luzes quentes já postas:** arandelas da sala (TV), do hall (parede leste, entre o armário e o espelho), da suíte e do
  quarto 1 e do quarto 2 (sobre os criados), do estar do 2º (parede da junta, sobre as pontas do sofá) e do escritório; abajur
  da mesa lateral da suíte. **Neutra:** barra sobre o espelho do banho do térreo (`luzEspelho`).
- Áreas de serviço (lavanderia, despensa, corredor) só têm a luz de teto. Os banheiros têm luz neutra sobre o espelho.

### Hall de entrada (V1/V2/V3)
- **Armário de entrada** (`armEntrada`, 1,14 × 0,40, até o teto) no canto sul, atrás da porta aberta (a folha para em mN 2,97;
  sobram 0,42 até a frente do armário). Sapateira aberta embaixo (pedido do cliente: uso diário e o sapato precisa respirar),
  gavetas no meio, casacos à vista em ganchos de latão (também aberto, pedido do cliente; 0,40 de fundo não comporta cabide)
  e maleiro fechado no topo. Capacho na frente da porta.
- **Espelho de corpo inteiro** (`espelho`, 0,50 × 1,70, base 0,30) na parede leste, de frente para a porta de entrada.
- **Luz própria:** luz de limpeza fria de embutir no centro do teto (`luzTeto`; antes era um plafon de rattan).
- **Porta-chaves** (`portaChaves`, 0,30 × 0,18, base 1,40) na parede oeste, logo ao norte da porta (lado da fechadura).
- Guarda-chuva fica na garagem (decisão do cliente).
- **No V3 o armário de entrada, o capacho e o porta-chaves saem do hall e vão para o vestíbulo** (ver abaixo): o hall fica com o espelho e a arandela.

### Banho do térreo (V1/V2/V3) — revisado (banho social, pouco usado para tomar banho)
- **Box até o teto** (`shower` com `acab3d: 'teto'`, pedido do cliente: o vapor não passa para o resto do banho), de parede a
  parede, 0,80 de fundo. Frente: fixo a leste (lado do vaso) + folha de correr a oeste (entrada pelo lado livre). A janela
  (peitoril 1,50) fica dentro do box e faz a exaustão do vapor.
- **Metais cromados** no banho (`CROMO`/`CROMO_M`): perfis do box, ducha, torneira e registros. Decisão do cliente: o cromado
  combina melhor com o retrô azul e branco que o latão (o latão continua na sala, cozinha e hall).
- **Regra do cliente para o banho: tudo pode molhar.** Lavar o banheiro inteiro com água, sem preocupação, é o mais
  importante. Nada de madeira, MDF ou gabinete: só pedra, louça, vidro e metal.
- **Bancada de pedra suspensa** (`lavatory` com `acab3d: 'pedra'`, 0,90 × 0,45, topo 0,90) na parede leste, conforme a foto de
  referência do cliente: bloco de 0,20 em **granito branco salpicado** (tipo Branco Dallas, polido; retrô anos 90/2000, `texGranito`), sem
  gabinete; **cuba esculpida** (0,46 × 0,31) deslocada para o sul, apoio ao norte, rodabanca de 8 cm; **torneira de parede**
  com 2 registros redondos cromados; **prateleira de pedra** de 6 cm embaixo (topo 0,32) para toalhas, com o piso livre embaixo.
- **Revestimento retrô** (referência do cliente): azulejo **branco brilhante** de 30 cm até o forro em todas as paredes
  (`texAzulejo`) e a **parede do fundo do box** (sul, com a janela) em **pastilha de vidro azul e branca** de 2,5 cm
  (`texPastilha`, 4 tons de azul + branco ao acaso), até o forro. Tudo lavável.
- **Vaso de linhas retas** (`toilet` com `acab3d: 'reto'`): base fechada até o piso, sem curvas para juntar sujeira, caixa
  acoplada retangular. O cliente **não quer vaso suspenso**.
- **Toalheiro de barra cromado simples** (`toalheiro`, 0,60, a 1,20) na parede oeste, na saída do box e de frente para a pia.
  Sem aquecimento: o banho é mais social (decisão do cliente).
- **Espelho bisotado** (`espelho` com `acab3d: 'bisote'`, 0,80 × 0,70, de 1,25 a 1,95) colado no azulejo sobre a bancada, sem moldura.

### Varanda norte (só V3) e quintal
- **Varanda (V3):** a plataforma 3 × 3 m da porta de vidro (existe no V2/V3, nível da garagem) ganha, **só no V3** (decisão do cliente),
  um **pergolado de madeira com parreira de uva** (opção bioclimática escolhida pelo cliente): 2 pilares 12 × 12 na ponta norte,
  viga norte e viga de apoio na parede (2,60 → 2,75), 7 caibros (2,75 → 2,90) com balanço de 0,20. Fica sob o beiral da laje 1
  (fundo a 3,00). 3D manual em `buildBuilding3D` (`rv === 'v3'`, `_ph = PH.acabS`); 2D tracejado no bloco da garagem.
  - **Folhagem pelo mês do slider** (`parreiraEstacao`, chamada por `setSun3D` e pelo `init3D`): grupo `parreira` com 4 lotes de
    tufos (`userData.folhas`); `PARREIRA_FOLHA` = fração por mês (cheia nov–mar, 3/4 em abr e out, 1/4 em mai e set, galhos nus
    jun–ago); amarelada em abr/mai, verde-claro em set/out; cachos de uva (`userData.uvas`) em jan/fev. Os filhos do grupo não
    têm carimbo `ph`, então o `applyBuildPhase` não mexe na estação.
  - **Móveis** (`fase3d: 'gar'`): piso cimentício (`pisoExt`), oliveira no vaso a oeste da porta (`vasoExt`), 2 cadeiras olhando
    p/ o norte com mesinha entre elas (`cadeiraExt`, `mesaExt`; 1,80 livre da porta até a escada) e arandela quente entre a porta e
    a janela da sala (`arandelaExt`). Sem balizador (a escada leste não tem parede; a arandela ilumina).
- **Quintal (V1/V2/V3):** **3 bananeiras** (`bananeira`) na faixa permeável, a 1,7 m da cerca dos fundos (mE 38,3 do lote;
  mN 2,2 / 6,25 / 10,3). A sombra cai no próprio lote, longe da casa. Sobre a fossa, o filtro e o sumidouro: só grama (raiz estraga).
  Faixa entre a casa e a faixa permeável fica livre para a área gourmet (V4).

### V3.1 — área externa (herda o V3; o V3 fica igual)
Rota `/v3.1`, chave `v31`, `isV3(v)` = v3 ou v31 (tudo do V3 vale no V3.1). Cotas na tabela **`EXT31`** (coordenadas
renderizadas, com `OE`; `z` = piso acabado em relação à calçada). 2D em `ext31Layers()` (chamado no bloco da varanda),
3D manual em `ext31Build3D(g)` (fim do bloco da varanda) + muros no bloco dos muros (`rv === 'v31'`).
- **Pisos seguindo o declive** (decisão do cliente: nada de piso alto com degrau nas bordas): casa/varanda +0,30 →
  **terraço norte 0,00** (mN 7,75→11,75 × mE 20→25,1, aberto, roda de chimarrão com 5 `cadeiraExt` girados por `rot3d`) →
  **gourmet −0,30** (mN 4,40→11,75 × mE 25,1→30,2) → grama. Cada salto = 2 degraus de 0,15. Contrapiso desce até `grade`.
  Escada leste da varanda e dos fundos terminam no nível novo (`extStairs(..., baseY)`).
- **Gourmet coberto** (só ele; o cliente não quer toldo): pilares e vigas de madeira, forro de madeira, telha sanduíche
  (2,40 → 2,55), coberto até mN 10,60. Churrasqueira de alvenaria na borda leste (boca p/ oeste, chaminé 0,90 acima do
  telhado), bancada com pia (`movel`), mesa de 8 (`table` + `chair`), rede entre os pilares do norte. Fica ao norte da janela
  leste da despensa e fora do sumidouro (o pilar SE foi puxado p/ mE 29,30).
- **Muro norte 1,80** (`EXT31.muroN`; V1.1–V3 continuam com 2,00): canteiro elevado de 0,45 ao pé (mN 11,75→12,35);
  trepadeira em cabos atrás do terraço, ripado de madeira atrás do gourmet. Objetivo do cliente: não parecer "pátio de cadeia".
- **Divisa sul real** (`EXT31.sul`): muro baixo 1,10 + grade 0,80 (existente; o vizinho é levemente mais baixo e tem janelas
  para o lote). Sem muro novo: **cerca viva** — murta no chão a 0,6 m do muro (mE 8,5→19), podocarpo em jardineira (23→27,2,
  frente às janelas), camélia em jardineira (27,7→31,2, onde o esgoto passa perto) e no chão (31,8→36,6), trepadeira na grade.
  **Corredor sul livre** p/ a mangueira do limpa-fossa e a infra. O declive N-S não é modelado (o perfil é só L-O).
- **Quintal:** varal giratório no gramado (`EXT31.varal`) e pisantes do degrau do gourmet até ele. Faixa permeável e sumidouro
  ficam sem construção.

### V3 — cozinha grande, despensa e lavanderia nova (projeto real, decisão do cliente em 2026-12-17)
O que está abaixo em "Lavanderia e despensa" sobre a lavanderia em C e a despensa no dormitório é o V3 **antigo** (substituído).
- **Parede cozinha × dormitório sai** (V3 e V3.1): a longitudinal para na face da despensa (`EIXO.SERV + ESP.int/2`); a viga
  continua aparente. No 2º piso a parede suíte × banho/closet sobre ela vira drywall (`dw: 1` em `F2_PAREDES`, etapa V2.3).
- **Cozinha, opção B** (cozinha e sala = 34,42 m²; esboços com as opções A/B/C comparadas):
  - **Mesa de 6 lugares** 1,40 × 0,80 no sentido norte-sul, centrada sob a viga (mE 22,70→23,50 × mN 4,15→5,55), 2 cadeiras de
    cada lado e 1 em cada cabeceira; pendente no centro (modo foto, `decorSala(v)`). Passagens com todos sentados: 0,70 a oeste,
    0,80 a leste, 0,75 até o apoio sul, 0,80 até a bancada norte.
  - **Parede norte:** cooktop (0,55 de apoio a oeste), lava-louças colada na pia, pia sob a janela: 0,97 de preparo entre o
    cooktop e a pia e 0,93 até o canto (`CK`/`PI`/`LV_E` com ramo V3).
  - **Canto leste:** bancada em L de 1,20 + o canto (mN 5,80→7,00), aéreo até o teto com spots. Sem geladeira ali.
  - **Parede sul (antigo dormitório):** geladeira grande 0,75 × 0,70 até 1,90 no canto sudoeste, junto da despensa (o cliente
    quer poder pôr uma maior), com armário em cima; bancada de apoio sob a janela (topo 0,90 = peitoril) com cafeteira e air
    fryer, azulejo Gouache em cima; **torre quente** (forno + micro, `torre` `'N'`) no canto sudeste. Frentes p/ o norte via `rot3d: 180`.
  - Sem península nem balcão atrás do sofá; o tapete da sala continua.
- **Despensa** (antiga lavanderia, 1,30 × 2,50): armário de mantimentos 0,35 até o teto na parede oeste; freezer vertical
  (porta p/ o sul) + alto no canto ao norte, com aéreo; bancada baixa sob a janela sul; armário raso de 0,30 ao sul da porta.
- **Lavanderia nova** (tabela `LAVX`, 2,80 × 2,40 por fora, 2,65 × 2,10 = 5,57 m² por dentro; `lavExt2D` + 3D manual):
  - colada na parede leste, ao sul da porta dos fundos (mN 2,00→4,40 × mE 25,10→27,90); 2,20 m livres até a fossa, redes fora;
  - parede sul: tanque, lavadora, secadora (na parede externa: vapor) e **coluna de limpeza**, aéreos até o teto;
    parede leste: bancada de dobrar com a janela em cima (peitoril 1,10); parede norte: **tábua de passar rebatível**; varal de teto;
  - **porta na parede norte**: quem sai da cozinha pela porta leste e vira à direita entra;
  - **patamar** no nível do piso (mN 4,40→5,80 × mE 25,10→26,30); a escada dos fundos sai dele (`LAVX.patamar.e1`).
    No V3 uma laje o cobre (com pilarete de aço); no V3.1 o telhado do gourmet cobre e a escada desce 4 degraus até ele;
  - laje de 0,12 no nível da laje da casa; calçada contorna a extensão (`calcadaTrechos`); pintura menta por dentro (zona `lav`),
    areia por fora (volume do térreo em `pintaFachada`); esgoto do tanque e das máquinas desce até a rede sul (2D, hidráulica).
- As etapas V2.1–V2.3 (base v3) já mostram a cozinha nova e a lavanderia (carimbos de fase da casa).

### Lavanderia e despensa
- **V1/V2:** lavanderia com tanque e máquina; dormitório mobiliado (cama, guarda-roupa).
- **V3 antigo (substituído), lavanderia em C:** lavadora (sul) e secadora (norte) frente a frente, cuba no meio (oeste),
  tampo de pedra 0,90. Mesmo critério da despensa (uso, clima, poeira):
  - **armários fechados** sob a pedra, dos dois lados da cuba (sabão, amaciante, panos; sem prateleira aberta);
  - **aéreo fechado** na parede oeste (interna), de 1,55 até o teto, começando 0,28 depois da parede sul para não tapar a janela;
  - **varal de teto suspenso** (`varalTeto`, 4 varões de 1,20 em suportes pendurados) sobre o corredor entre as máquinas,
    junto da janela, recolhido a 2,30. Saíram o varal de parede (pingava na pedra) e a prateleira alta aberta;
  - a parede sul fica sem armário: a janela pequena é a única ventilação da lavanderia. **Tábua de passar rebatível** na parede norte, sobre a pedra
  da secadora (fechada: 0,50 × 0,10, de 0,95 a 2,25), pedido do cliente.
- **V3 antigo (substituído), despensa — por zonas de uso e de clima** (decisão do cliente: o sul é frio e úmido, ruim p/ comida):
  - **Norte** (parede interna, encosta na cozinha, seca e morna): só comida, **despenseiro de mantimentos de 2,6 m**
    (0,60 de fundo, até o teto).
  - **Sul** (fria e úmida, só o que aguenta): **freezer vertical** 0,70 × 0,60 × 1,70 no canto sudoeste, porta p/ norte
    (rende melhor no frio), com aéreo em cima; **bancada** de 2,19 m sob a janela (topo 0,90 = peitoril) com cestos de
    roupa suja embaixo e, **em cima, forno elétrico de bancada e micro-ondas soltos, lado a lado na frente da janela**
    (`fornoBancada` 0,55 e `microondas` 0,50; decisão do cliente: a janela é fraca, só luz e brisa, e canto é ruim de
    tirar e pôr coisas, por isso a torre saiu); **coluna de limpeza** 0,60 × 0,60 até o teto no canto sudeste (`colunaLimpeza`),
    dividida por uso: porta alta e estreita (0,32, até 2,10) para vassoura, rodo, mop e aspirador em pé com tomada interna;
    ao lado, balde e panos embaixo e produtos de limpeza acima de 1,07 (longe de criança); maleiro no topo (estoque raro).
  - **Leste** (sol da manhã): armário baixo de estoque sob a janela (água, bebidas); o tampo dele serve para dobrar roupa.
  - **Oeste:** livre, sem aéreo (decisão do cliente). Aéreo só sobre a porta da cozinha (parede norte) e sobre o freezer.
  - **Aéreo de panelas e potes** na parede sul, sobre a bancada inteira (2,19 × 0,35, de 1,55 até o teto, 30 cm acima do forno):
    tapa o alto da janela sul, a faixa de 0,90 a 1,55 continua aberta (pedido do cliente). Parede leste sem aéreo. Corredor livre de 1,30 m.
  - Builders genéricos `movel` (frente por `acab3d`: `'N'`/`'S'`/`'O'`/`'L'`) e `freezer`.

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

## Cotas 3D (dimLine3D)

Funções adicionadas após `buildBuilding3D`:

```javascript
_makeLabel3D(txt, hexColor)   // sprite canvas sempre voltado para a câmera
_dimLine3D(g, n1,e1, n2,e2, txt, hexColor)  // linha dashed + ticks + label, Y=0.12m
buildDims3D(g)                // chamada no final de buildBuilding3D(v)
```

Cotas renderizadas (mesmas do 2D):
- Afastamentos V1 (branco): frente 19m, fundo 13,5m, sul 2m, norte 5,0m
- Totais do lote (âmbar): 40m (mN=13,5) e 12,5m (mE=41,5)

---

## Bússola — padronização 2D/3D

Ambas usam `.scene3d-compass` (58×58px, `rgba(15,23,42,0.78)`, `border-radius:50%`) com labels:
- N vermelho (classe `.n`), L verde `#4ade80`, S cinza `#64748b`, O âmbar `#f59e0b`
- Posições px: N[29,9], L[47,29], S[29,47], O[11,29]
- 3D: rose rotaciona com câmera via `updateCompass3D()` usando `pos = { N, L, S, O }`

---

## Véu branco no 3D

Plano `MeshBasicMaterial` branco (`opacity:0.35`, `depthWrite:false`) adicionado ao `satGroup` em `y=0.002` — fica entre o satélite (y=−0.03) e a grama (y=−0.025). Mesmo efeito do `L.rectangle fillOpacity:0.35` do 2D.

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

## Financiamento — referência

O V1 é compatível com **Caixa FGTS/SFH** (construção em terreno próprio):
- 40,38 m² útil / 46,57 m² construída > mínimo de 36 m² ✓ (projeto oficial da arquiteta)
- 1 quarto suficiente no SFH
- Área de serviço coberta com tanque — **requisito Caixa atendido** ✓
- Exige PCI assinada por engenheiro/arquiteto antes da liberação do crédito

---

## Estado atual das versões

| Versão | 2D | 3D | Medidas |
|---|---|---|---|
| **V1** | ✅ Completo | ✅ Completo (cotas 3D + declive/aterro + **esperas p/ V3**, botão revelar) | ✅ Completo |
| **V2** | 🔶 Garagem parcial (paredes sul ✅, portão ⬜, cotas ⬜) | ✅ Casa + garagem (colunas/vigas/laje/escada ✅; portão ⬜) + **esperas p/ V3** | ✅ Preenchida (garagem + depósito + escada) |
| **V3** | 🔶 Sobrado — botão alterna térreo ↔ 2º piso (laje + paredes ext. em L) ✅; interno do 2º ⬜ | 🔶 Cena ativa: térreo + 2º piso togglável + **telhado solar (uma água + usina FV)** que sobe sobre o 2º ✅; interno do 2º ⬜ | ⬜ Placeholder |
| **Etapas** (V0.1–V0.4, V1.2–V1.4, V2.1–V2.3) | versão base | ✅ **Etapas da obra** no menu de versões — a versão base revelada até a etapa | versão base |

---

## Etapas da obra (menu de versões) — linha do tempo V0.1 → V3

O menu de versões (`#version-select`) lista as 4 versões completas e as etapas da obra entre
elas (pedido do cliente; substituiu o antigo slider 🏗 do V1):

| Etapa | Rota | Base | Fase | O que aparece |
|---|---|---|---|---|
| V0.1 | `/v0.1` | v1 | 1 | fundação |
| V0.2 | `/v0.2` | v1 | 3 | + colunas e vigas da casa |
| V0.3 | `/v0.3` | v1 | 4 | + laje |
| V0.4 | `/v0.4` | v1 | 5 | + paredes |
| **V1** | `/` | v1 | 99 | casa completa |
| **V1.1** | `/v1.1` | v11 | 99 | + muros |
| V1.2 | `/v1.2` | v2 | 9 | + fundação da garagem |
| V1.3 | `/v1.3` | v2 | 10 | + colunas e vigas da garagem |
| V1.4 | `/v1.4` | v2 | 11 | + laje da garagem, escada e núcleo |
| **V2** | `/v2` | v2 | 99 | garagem completa |
| V2.1 | `/v2.1` | v3 | 12 | + colunas e vigas do 2º piso |
| V2.2 | `/v2.2` | v3 | 13 | + paredes estruturais (alvenaria) |
| V2.3 | `/v2.3` | v3 | 14 | + drywall |
| **V3** | `/v3` | v3 | 99 | sobrado completo |
| **V3.1** | `/v3.1` | v31 | 99 | + área externa (terraços, gourmet, muros, cerca viva) |

- **Fonte única:** tabela `ETAPAS` (chave → `base`, `fase`, `rota`). `ver` = versão base (painéis,
  cenas e mapas são só das 4 versões); `etapa` = chave do menu; `buildPhase` = fase. `faseDe(v)`
  dá a fase que vale p/ a cena `v` (99 = `FASE_TODA` se a cena não é a base da etapa).
  `setVersion(k)` troca a etapa (abre no 3D se for intermediária); boot e `popstate` usam
  `etapaFromPath()`. O 2D e as Medidas de uma etapa mostram a versão base.
- **Carimbo:** dentro de `buildBuilding3D`, `g.add` (e o `add` de `roof` e `floor2`, via
  `stampAdd`) grava `userData.ph = _ph`. Escala única em `PH`: casa 1–7 (fundação, colunas,
  vigas, laje, paredes, esquadrias, acabamento), muros 8, garagem 9–11, 2º piso 12–15
  (colunas e vigas, alvenaria, drywall, esquadrias/acabamento/laje 2/telhado); carros do V2 = 50
  (só na garagem pronta). Paredes do 2º piso: `t < 0,15` = drywall. Cotas sem carimbo.
- **`applyBuildPhase(v)`**: oculta o que tem `ph > fase` nos filhos de `S.group`, `roof` e
  `floor2`. Numa etapa: laje/telhado (`roof`) visível da fase 4 até a garagem pronta (não no V3),
  2º piso visível, `laje2` e `drainV3` ocultos. Na versão completa os botões mandam (laje
  começa oculta, também ao voltar de uma etapa). Pilares trocam concreto → reboco na fase 5.
- **Ao adicionar geometria 3D:** setar `_ph` com a chave `PH` da etapa em que ela é construída
  (ou ela herda o `_ph` anterior). Nova etapa = nova entrada em `ETAPAS` + `<option>` no menu.

### Esperas (arranques do sobrado V3) — V1/V2

Para o V3 (sobrado) ser possível, os pilares do térreo deixam **ferros de espera**
(arranques) projetados acima da laje, dando continuidade estrutural ao pilar do 2º pav.
(`col2c`/`col2`, que começam em `fz0=3,01`). Construídos só no **V1/V2**; no **V3** não
existem — ficam **embutidos** no pilar de cima.

- **Casa:** 12 pilares, no **V1 e V2** (`bv` v1/v2).
- **Garagem:** 12 pilares, **só no V2** (no V3 a garagem vira pilotis e os arranques ficam
  embutidos no `col2`). Total no V2 = **24 esperas** (96 grupos de barra). **Bonecas removidas**
  — é a telha embutida que esconde o ferro (ver abaixo); `esperasCaps` fica um grupo **vazio**
  (mantido só p/ os guards de visibilidade `if (espB && espC)`).
- **Helper único** `addEspera(cn, e3)` (`cn`=centro mN, `e3`=centro mE já com OE): a casa
  chama no bloco do `roof`; a garagem chama no bloco `if (v==='v2'||…)` (consts `GE0/GEMc/
  GE1c/GN0/GNM/GN1/COL` em escopo). `box3d` dos pilares da garagem é por **canto** → centro
  = `n+COL/2, e+COL/2`. `null` quando a versão não tem esperas.

- **Restrição Caixa:** o V1 é financiado e a Caixa **não aceita ferro de obra aparente**.
  Solução real: o ferro fica escondido **sob a telha embutida** (casa com cara de pronta); o
  botão **"Esperas: revelar"** **tira a telha** e expõe o ferro (`esperasBars`) — "na hora
  certa" de puxar o andar. (Antes havia uma "boneca" de concreto por pilar; foi removida
  porque a telha já cobre o ferro e a boneca furava o caimento no lado sul baixo.)
- **Geometria** (`esperasBars`, irmão do `roof`): por pilar, 4 barras nos cantos (±0,07,
  Ø~24, sobem 0,45 m do topo do pilar `CEIL3D+CPA=2,85`) com dobra no topo. Posições = mesmo
  grid das colunas (mE 22,5/25,5/28,5/31,5 × mN 2/4,5/7,5, `+OE`).
- **Visibilidade** (`applyBuildPhase`/`set3DEsperas`/`set3DRoof`): o ferro (`esperasBars`)
  aparece nas **fases de obra** (`ph 4–6`) ou quando **revelado**; `esperasCaps` sempre oculto
  (vazio). A **telha** (`name:'telha'`, filha de `roof`) aparece **só quando o ferro NÃO está à
  mostra** (`telha.visible = !esperasBars.visible`) — assim o ferro nunca atravessa a telha:
  no acabamento não-revelado a telha cobre tudo; ao revelar (ou durante a obra) a telha some e o
  ferro fica exposto sobre a laje, dentro da platibanda. `set3DEsperas` **não** mexe mais na laje
  (só na telha). Flag `S.espRevealed` (por cena). Botão em V1/V11/V2.

---

## Muro frontal da V1.1 (esboço Rev. B) — 3 módulos

O fechamento da testada (mE=0, frente/oeste) é a **fachada em 3 módulos** do esboço do
cliente, aplicada a partir da **V1.1** (herdada por V2/V3). Vista da rua = **norte à
esquerda**. Fonte única: `frontWallsFences2D()` (2D) + bloco `if (rv==='v11'||…)` do muro
frontal em `buildBuilding3D` (3D). O muro é 3D **manual** (`box3d`, não passa pelo GEO), fica
em `mE=0` **sem OE** (ancorado ao lote), base no datum `grade(0)=0`, altura `WH=2,0 m`,
espessura `WT=0,15 m`. Fase `_ph=PH.muro` (só aparece no acabamento).

| Módulo | mN | Larg. | Conteúdo |
|---|---|---|---|
| 1 · Portão veicular (NORTE) | 7,0 → 12,5 | ~5,5 m | portão **basculante ("de subir")**, ripado de madeira (`matGate` + frisos horizontais); pilares nas pontas (mN 7,0 e 12,3, encosta na divisa) + verga superior |
| 2 · Pórtico social (CENTRO) | 5,0 → 7,0 | 2,0 m | pórtico de concreto **recuado `RC=0,55 m`** (jambas mN 5,0/6,85 até 2,30 + verga 2,30→2,55); porta pedestre de madeira 0,70 m no fundo do recuo + nicho de correios/smart lock |
| 3 · Muro misto (SUL) | 0 → 5,0 | 5,0 m | base de pedra (`matStone`, 0→0,90) + ripado de madeira (`matWoodM`, 0,90→2,0) + jardineira (caixa + touceiras `matPlant`); **ponto técnico** no canto sul: poste trifásico (interior do lote, ~4,6 m), medidores na face, portinhola limpa-fossa |

- **Orientação (importante):** todos os detalhes da fachada — jardineira/touceiras,
  medidores, correios/smart lock, portinhola e **frisos** — ficam na face **OESTE (rua, mE<0)**,
  não na face do lote. O **poste trifásico** é a exceção: fica **no interior do lote** (mE>0),
  como no esboço. O pórtico é recuado (`RC=0,55 m`): a porta afasta-se da rua, alcova abre p/ oeste.
- **Frisos consistentes:** helper `addFrisos(n0, len, zBot, zTop, faceE, mat)` desenha o ripado
  horizontal na face **oeste** de um trecho — mesmo estilo em **portão + porta pedestre + muro
  misto** (o cliente pediu ripado igual nos três).
- **Materiais** (`fmat`, por-build): `matConc` (pórtico/pilares), `matStone`, `matWoodM`,
  `matGate`, `matTech` (poste/metal), `matMeter` (medidores/nichos), `matPlant`.
- **Muros de divisa norte E sul** (alvenaria, iguais): norte (mN 12,35→12,5, mE 0→40) e sul
  (mN 0→0,15, mE 0→40), ambos com colunas a cada 5 m (salientes p/ dentro do lote) seguindo o
  declive. **A cerca sul de madeira foi substituída por muro igual ao norte.** Mantida só a
  **cerca dos fundos** (mE 40, ripado de madeira).
- **Ficha de Medidas V1.1** ("Fechamento do lote"): 3 cards de módulo + muros de divisa N+S + cerca dos fundos.
- **Refinos possíveis** (simplificado a pedido do cliente): mais contraste pedra×madeira.

---

## Próximos passos

### V2 — Pendências
- Portão oeste da garagem (mE=GE0=13,5; abertura ~5 m; tipo glassdoor ou aço)
- Cotas 2D/3D da garagem (`dimLine` + `buildDims3D` parametrizado por versão)

**Garagem já implementada:** `GN0=2,0 / GN1=10,5 / GE0=13,5 / GE1=22,5` → 8,5×9,0 m = 76,5 m²  
Estrutura, escada em U, vestíbulo e depósito: ver "Garagem V2/V3 — opção I" abaixo (V2 e V3 iguais no térreo).

### V3 — Sobrado (pilotis)

**Etapa 1 (feita):** 2º pavimento = **só laje + paredes externas**, em **DUAS estruturas
independentes** (como o térreo): **garagem** (mN 2→10,5 × mE 13,5→GE1j) + **casa**
(mN 2→7,5 × mE 22,5→31,5), separadas pela **MESMA junta de dilatação do V2** (GE1j =
22,5 − EW/2 − GAP = **22,37**; isopor 3 cm até a face oeste da casa em 22,40). NÃO
extrapola o terreno (canto NE/pátio fora). Garagem vira **pilotis**. Sem divisórias internas.

**Padrão das paredes (alinhamento):** face externa de cada parede do 2º piso = face da
estrutura do térreo abaixo. Casa segue a face das **paredes** (centradas → linha∓EW/2);
garagem segue a face das **colunas** (na própria linha). Mesmo padrão da parede do depósito.

**Estrutura da casa para o sobrado:** a casa do V1 (projeto da arquiteta, A01) **já foi dimensionada para receber o 2º piso**: laje, vigas, pilares e fundação. Confiar no projeto dela e não questionar de novo (decisão do cliente). O que ainda vai para o engenheiro é só o que muda na garagem (vão da escada, pilares e vigas novos) e os rebaixos dos banheiros do 2º piso.

**Duas coberturas (nomenclatura):** **laje 1** = intermediária (teto do térreo + chão do 2º
piso), tem o **vão da escada** p/ subir; **laje 2** = teto do 2º piso, concreto de 10 cm (`fz1 → fz1+COB.laje`)
nas duas estruturas (casa e garagem, separadas pela junta), no subgrupo `laje2` do `floor2`
(com o forro do 2º): **some e aparece junto com o botão "Telhado"** (`set3DRoof`; o passeio liga), p/ ver o 2º piso de cima. Por cima dela fica o
**telhado solar de uma água + usina FV** (grupo `roof`, `SOLAR`), com vão ventilado (ver "Telhado solar do V3").
A laje 2 isola o calor e o barulho de chuva da telha metálica (decisão do cliente: antes o 2º piso via a
telha por dentro).

- **2D:** botão `Piso: térreo ↔ 2º pav.` (`.map-floortoggle`) chama `setV3Floor(btn)`,
  que troca `map._overlay` entre `buildLayers('v3')` (térreo) e `buildFloor2Layers()`.
  A visão do 2º piso mostra: 2 lajes (garagem + casa) + **faixa âmbar da junta "isopor
  3cm"** + 8 paredes externas + **escada + plataforma norte + cotas** (contexto). Consts
  `F2_GE1j`, `F2_WALLS` (8 centerlines), `F2_SLAB_GAR`/`F2_SLAB_CASA`. Escada e plataforma
  vêm de **`stair2D()` / `northPlat2D()`** (fonte única — usadas também no térreo V2/V3).
- **3D:** grupo `floor2` (em `buildBuilding3D`, só `v==='v3'`) = **2 estruturas** (helpers
  locais `addWall`/`addSlab`): garagem (laje 1 c/ vão recortado + 4 paredes, leste = junta
  GE1j) e casa (laje 1 sólida + 4 paredes, oeste = junta em 22,40). Gap físico de 3 cm
  entre elas. **Cobertura do 2º pav** = grupo `roof` (casa + garagem separados pela junta) =
  **telhado solar** no V3 (`SOLAR`, ver seção própria). `set3DFloor2(v, btn)` mostra/oculta o
  2º piso **e** reposiciona o `roof` (`roof.position.y = visível ? CEIL3D+0,16 : 0`) — sobe
  sobre o 2º piso ou volta ao térreo.
- **Botões 3D:** `2º piso: oculto/visível` (`set3DFloor2`) + `Telhado: oculto/visível`
  (`set3DRoof`, só alterna `roof.visible`; rótulo "Laje" no V1/V2, "Telhado" no V3). No **V2**
  a laje da garagem mantém o vão da escada.

**Garagem V2/V3 — opção I (estrutura, térreo):** fonte única nas tabelas do topo do script
(código, sem OE; nomes = esboço estrutural do artifact "Segundo piso do sobrado").
- **Pilares `GPIL`** (canto SO, seção `GCOL`=0,20): linhas N-S em mE 13,6 / 16,6 / 20,25 / 22,37
  (centros) × E-O em mN 2,1 / 6,85 / 10,4 → G1–G11 (sem G6), mais **E1–E4** nos cantos da escada
  (mN 4,2 e 7,65). `sobe` = continua no 2º piso (hoje todos sobem; E1 aparente no estar, na ponta do guarda-corpo). Laje 1 em **6 painéis**
  (vãos 3,0 / 3,65 / 2,1 m). Saíram a linha mN 3,40 e o G6. **Não pôr pilar no meio das vagas** além do G5.
- **Vigas** `GVIGA_EO`/`GVIGA_NS` (laje 1 e teto do 2º) + `GVIGA_VAO` (E1–E2, E3–E4: na laje 1 bordejam o vão; no teto do 2º amarram os pilares da escada).
  A viga mN 6,85 para na linha 20,25.
- **Escada em U `ESC`** (18 espelhos, pisos 0,28): 1º lance a leste (junto da junta) sobe p/ o
  norte a partir do vestíbulo, patamar ao norte, 2º lance a oeste sobe p/ o sul e chega no estar
  do 2º. Parede entre os lances sobe até o guarda-corpo do 2º. Vão na laje 1 = quadro inteiro.
- **Núcleo `VEST`** (V2 e V3): vestíbulo entre a porta da casa e o pé da escada; paredes de 0,20
  sob as vigas (oeste na linha 20,25 com a porta p/ a garagem; norte em mN 7,65 atrás do patamar, **face alinhada à fachada norte da casa**);
  **depósito** sob o 2º lance e o patamar, **porta pela garagem** (parede oeste do núcleo, logo ao norte
  do E1, 0,70 × 2,00 por causa do lance de cima; `VEST.dep`); a parede vestíbulo × depósito é cega. 3D manual (`box3d`), 2D `no3d`.
- Esperas do V2 = pilares com `sobe`.

**Garagem, vestíbulo e depósito — móveis** (revisados em 2026-12-02; bloco da garagem em `buildLayers`, `fase3d: 'gar'`):
- **Garagem (V2/V3):** 2 vagas, uma de cada lado do G5; sem freezer. Parede sul: **bicicletas deitadas** entre G1 e G2
  (`bicicletas`, 2,70 × 0,50) e **armário fechado até o teto** de G2 até 0,95 antes da porta do vestíbulo (`movel` `'N'`,
  2,40 × 0,60; ferramentas, mangueira, produtos do carro, guarda-chuva; a porta do vestíbulo abre p/ a garagem). Parede leste
  (oeste do núcleo, entre a porta do depósito e o E3): **carregador de carro elétrico** (`wallbox`, base 1,10; circuito próprio).
  4 luzes frias de teto, uma por painel sobre as vagas.
- **Vestíbulo:** luz fria no teto (V2/V3). **No V3 é parte da casa** (pedido do cliente: quem desce do 2º piso não pisa na
  garagem, o lado sujo): tapete do lado de dentro da porta da garagem, **armário de entrada** (`armEntrada`, sai do hall) na
  parede sul, canto leste, e **porta-chaves** na parede oeste, entre o canto sul e a porta.
- **Escada:** **balizadores quentes** (`balizador`) a 0,30 do degrau, um a cada 3 degraus: parede entre os lances (face leste
  no 1º lance, oeste no 2º) e parede norte do patamar.
- **Depósito:** estantes de aço abertas de 0,30 (`estanteMetal`) na parede entre os lances, 1,80 ao sul e 1,15 onde o lance
  baixa (corredor de 0,60); fundo sob o patamar (~1,25) livre p/ malas; luz fria sob o degrau mais alto (`luzTeto` com `z3d` 2,33).

**Estrutura do 2º piso (no grupo `floor2`):** **garagem** = pilares `GPIL` com `sobe` (todos: E2 e E4
substituem o G6 na junta; E1 e E3 apoiam a viga da linha 20,25, onde chega a viga G4–G5 — sem eles
ela ficaria com 8,30 m sem apoio) + grelha `GVIGA_EO`/`GVIGA_NS` no teto; **casa** = pilares e vigas
da arquiteta (`PILARES`, `VIGAS_EO/NS`). Vigas no teto do 2º (VH 0,45, VW 0,20) sob a laje 2.
Pórticos independentes pela junta. Helpers locais `col2`/`beamEW`/`beamNS`.

**Layout do 2º piso — opção I** (decisão do cliente, 2026-11-25, depois de comparar as opções A–I no
artifact "Segundo piso do sobrado"). Coordenadas de código:
- **Estar em L (cinema / video game, 25 m²)**: faixa sul mE 19,25→25,3 × mN 2,0→4,75, cruzando a junta
  pela passagem `F2_JUNTA_VAO` (mN 2,2→4,1, entre G3 e E2, 2,25 de altura), + braço norte na casa
  (mE 22,5→25,3). A escada chega aqui. **Layout C (escolha do cliente, depois de comparar ~14 esboços):** TV 75" na parede da
  suíte (braço norte) sobre painel ripado e rack de palhinha; **sofá modular em L** de módulos soltos (`moduloSofa`; vira um
  "ninho" para ver filme) encostado na parede da junta, com a ponta sob a janela norte, a ≈2,3 m da TV; **2 poltronas leves juntas
  no leste** (de costas p/ a parede sul, com mesa lateral), para puxar quando vem mais gente. **Pilar solto P9** (0,25 × 0,15, na
  linha da parede suíte × banho, que não entra no estar) fica junto da ponta sul do sofá, fora da visão: TV na parede sul foi
  descartada porque ele tapava a tela. Caminho da escada à suíte: passagem da junta → entre o sofá e o rack → porta da suíte.
- **Suíte** (casa, norte, 15,6 m²): porta na ponta norte da parede oeste (`EIXO.BANHO`), cama na parede
  sul. **Quarto → closet → banho** (o cliente não quer banheiro abrindo direto no quarto): closet a
  leste (mE 28,1→30,6), banho da suíte a oeste, sobre a lavanderia (aproveita o encanamento).
- **Garagem:** escritório no canto sudoeste (14,7 m²); banheiro (sul, 2,55 × 2,90; a rouparia saiu a
  pedido do cliente: a parede subiu p/ mN 5,15 e o **roupeiro abre direto p/ o corredor**); corredor mN 5,80→6,75 com guarda-corpo no vão; **quarto 1**
  (noroeste, 15 m²) e **quarto 2 em L** (nordeste, 16,1 m², porta no extremo oeste p/ liberar parede).
- **Paredes:** alvenaria de 0,20 sobre as vigas (mN 6,85; linha 20,25 e mN 7,65 em volta do vão);
  drywall de 0,10 no resto; parede entre os quartos = drywall acústico (sem viga embaixo).
- **Janelas** (`F2_WINDOWS`/`F2G_WINDOWS`): grandes ao norte (peitoril 0,40 → 2,25) e na suíte a leste;
  **mínimo 1,50 m de largura** (pedido do cliente), médias com peitoril 0,90 → 2,20, banheiros 1,40 → 2,20;
  só o banho da suíte fica abaixo: 2 janelas no box, 1,20 (entre P8 e P6) e 1,10 (entre P6 e a parede do closet). Os pilares G8/G11/G10 dividem ou deslocam janelas (quarto 2 norte em 2 panos).
  **Estilo padrão** = grade de caixilho (`winGrid` no `winWall`), cor `matFrame`, igual ao térreo. **Peitoril < 0,60 → vidro fixo laminado
  até 1,10** (proteção contra queda, NBR 14718) com travessa, folhas de correr acima; `folhas` = nº de folhas (padrão 2). `veneziana: true` = veneziana integrada de alumínio branco por fora do vidro, aberta, com as folhas de palheta recolhidas sobre os panos das pontas (do vidro fixo à verga; hoje só a janela leste da suíte).
- **Móveis** em `f2Moveis()` (fonte única 2D + 3D, base no piso do 2º; `rot3d` gira o modelo).
- **Suíte:** cama **king** 1,93 × 2,03 (a maior possível, pedido do cliente) com a cabeceira na parede sul (lado do
  banho e do closet, longe do barulho do cinema); o pé para em mN 6,84, fora do giro da porta. **Cabeceira estofada** de linho areia
  (`cabeceiraEst`, 2,93 × 1,20, de 0,20 a 1,40) de ponta a ponta atrás da cama e dos criados, com as arandelas presas nela (abafa o
  banho e o closet atrás e aquece a parede sul); **criados-mudos** de madeira mel com gaveta e porta fechada (`criado`); **tapete de lã**
  2,80 × 1,40 sob os 2/3 de baixo da cama, até o pé. **Sem TV** (o cinema é ao lado; decisão do cliente). **Cortinas blackout** com face de
  linho areia, do forro ao piso, nas 2 janelas (norte e leste), abertas em maços nas pontas (`cortina`; as do leste com `rot3d: 90`).
  **Rede junto da janela leste** (`rede`, pedido do cliente em 2026-12-03: deitar e sentir a brisa de leste do 2º piso; substituiu a
  poltrona + puff do canto do cuidado): ganchos a 1,85 em suportes de parede de 0,45 presos nos pilares P2 e P1 (2,95 entre eixos,
  concreto = ancoragem segura), paralela à janela; mesa lateral com abajur (`mesaLateral`) a oeste, no meio da rede. No 2D a rede é um fuso de pano com listras e punhos de corda em leque até os ganchos.
  **Janela leste alargada para 2,40** (mN 5,00 → 7,40, o máximo entre P2 e P1; antes 1,80), 4 folhas de correr com tela e
  veneziana integrada (`folhas: 4`). O vento dominante da região é de leste/sudeste: entra pela leste e sai pela norte (ventilação cruzada);
  à tarde, a hora da rede, o leste está na sombra.
- **Closet** (2,30 × 2,50, sem janela; revisado a pedido do cliente: antes a porta da suíte batia no roupeiro leste e
  sobrava um canto vazio): roupeiros fechados até o teto em L nas **paredes sul (1,70, frente p/ norte) e leste inteiras
  (1,90, frente p/ oeste)**, com **módulo de canto de porta em L** (abre o canto todo; no 3D é a caixa cheia do canto).
  ~5 m de armário (antes 3,56). **Portas de correr do rodapé ao teto**, 2 folhas grandes (~0,85–0,95) por parede em 2 trilhos
  (`acab3d: '… correr'`; pedido do cliente). **A folha sul do roupeiro leste é inteira de espelho** (~0,92 × 2,5; pedido do cliente: no
  próprio armário, e grande). **Banco estofado com sapateira aberta embaixo** na parede norte, a oeste da porta (`bancoSapateira`, 0,83 × 0,45,
  assento a 0,46; pedido do cliente: sentar para calçar). **A porta da suíte abre para a suíte.** Parede oeste livre (porta do
  banho) e 1,40 livres no meio.
- **Banho da suíte** (2,65 × 2,50) — mesmas regras do banho de baixo (tudo pode molhar; só pedra, louça, vidro e metal), mas
  **neutro**: porcelanato off-white fosco 60 × 30 deitado até o teto nas 4 paredes e nos pilares aparentes (`revest`) e **metais de cobre escovado fosco**
  (`COBRE`/`COBRE_M`, `metalBanho`; pedido do cliente: nada dourado nem brilhante). **Box até o teto na metade oeste** da parede sul
  (`boxSuite` `'cobre inv viga'`, 1,30 × 1,00, da parede oeste ao pilar P6; a lateral de vidro para sob a viga do teto) com a janela oeste dentro (exaustão do vapor); folha de correr a oeste. **Vaso na metade leste**, na parede sul, virado para o norte e sob a janela leste (`rot3d: 270`; centro a 0,60 do pilar e da parede do closet, 1,38 livre até a bancada; pedido do cliente: antes o box ocupava a parede inteira e o vaso ficava espremido entre o box e a bancada). As 2 janelas do sul (1,20 e 1,10, peitoril 1,40 → 2,20) ventilam o box e o vaso. **Luz de teto:** a viga N-S do teto (P5–P6, 0,20 × 0,45) divide o forro ao meio, então são 2 luzes neutras de embutir, uma de cada lado: no box (blindada p/ área molhada, ao lado da ducha) e no centro do lado do vaso.
  Por causa dele a **porta do closet subiu para mN 3,25–3,95** (antes 2,85–3,55, caía dentro do box). **Vaso de linhas retas**
  (`toilet` `'reto cobre'`). **Bancada de pedra off-white suspensa com 2 cubas** na parede norte, **de parede a parede**
  (2,65 × 0,45, pedido do cliente; a pedra é recortada em volta do pilar P5; `lavatory` `'pedra duas offwhite cobre'`, `rot3d: 90`),
  **2 espelhos bisotados**, cada um ocupando todo o trecho de parede de um lado do pilar P5 (1,28 e 1,18 × 0,70; o pilar fica
  aparente entre eles, decisão do cliente) e uma barra de luz
  neutra sobre cada cuba. **Toalheiro** de cobre na parede oeste, na saída do box (barra a 1,20); porta-papel e ducha higiênica na parede leste, ao lado do vaso (`acessVaso`, `rot3d: 180`). Dentro do box: misturador, ducha de mão em barra, nicho embutido e **prateleiras de pedra no canto do pilar P6** (0,19 × 0,09, a 1,10 e 1,40; pedido do cliente). Os pilares P5/P6 avançam 0,10 da parede porque a parede de baixo (lavanderia × despensa) não sobe; ficam aparentes (decisão do cliente).
- **Escritório de trabalho e de jogo** (garagem, sudoeste, layout E2, escolha do cliente): mesa 1,95 × 0,70 com 2 monitores
  (`monitores`) e cadeira de escritório (`cadeiraEscr`) sob a janela sul (luz difusa, de frente para o rosto na videochamada);
  sofá 2,10 encostado na parede oeste olhando p/ leste (`sofa` com `rot3d: 180`), TV de 65" na parede leste sobre rack de
  palhinha, a ≈2,2 m; armário fechado até o teto na parede norte (console, controles, papelada); **cortina blackout** na janela
  oeste (o sol da tarde refletiria na TV), maços atrás das pontas do sofá.
- **Quarto 1** (garagem, noroeste; uso genérico, ainda sem finalidade: filho, hóspede ou escritório extra): cama de casal com a
  cabeceira na parede sul, criados e arandelas; **guarda-roupa de correr até o teto na parede leste inteira** depois do giro da porta
  (2,65 × 0,60, `roupeiro` `'O correr'`; antes portas de abrir com só 0,67 livre na frente), com ≈1,0 m livre até a cama;
  escrivaninha 1,12 × 0,55 no canto noroeste olhando p/ oeste (luz da janela norte de lado); blackout nas 2 janelas (oeste num maço só,
  ao sul, para não ficar atrás da escrivaninha).
- **Quarto 2** (garagem, nordeste, em L; também genérico): **guarda-roupa de correr até o teto na parede oeste** (a de drywall com
  o quarto 1: a roupa ajuda a isolar o som entre os quartos), 2,15 × 0,60, parando antes da janela norte; cama de casal com a
  **cabeceira na parede sul do braço** (alvenaria sobre a viga), criados dos dois lados e arandelas; escrivaninha 1,20 × 0,55 sob a
  janela norte oeste com cadeira; cômoda baixa no recanto da entrada; blackout nas 3 janelas (o pano oeste do norte num maço só, a oeste).
- **Banheiro dos quartos** (atende os 2 quartos, o escritório e as visitas do estar): mesmas regras dos outros banhos (tudo pode
  molhar), **neutro como o da suíte** (porcelanato off-white até o teto, pedra off-white) mas com **metais cromados** (menos
  manutenção; banho de filhos e hóspedes). Box até o teto 1,60 × 0,90 no canto sudoeste (`boxSuite` `'inv'`) com a janela sul
  inteira dentro (janela deslocada p/ mE 16,75→18,25 para terminar na lateral do box); vaso reto no canto sudeste virado p/ o norte;
  bancada suspensa de 1 cuba (1,20) na parede oeste com espelho bisotado e luz neutra; toalheiro na saída do box; porta no canto
  nordeste abrindo p/ dentro. **Roupeiro do corredor** 1,70 × 0,60 até o teto, portas de correr, costas na parede do banheiro.
- Rebaixos: banheiro dos quartos (aparece no teto da garagem) e banho da suíte. Vão para o engenheiro
  junto com a estrutura nova da garagem.

---

## Desejos do cliente (a discutir antes de implementar)

- [x] **2º piso do V3:** redesenhado (opção I, 2026-11-25).
- [ ] **V4: área gourmet nos fundos** do lote (nova versão, herda o V3).
- [ ] **Paisagismo dos fundos:** plantas no quintal e **bananeiras na faixa permeável**.

## Pendências conhecidas

- [ ] `@media print` para memorial imprimível
- [ ] Acabamentos por fase (piso, esquadrias, cobertura)
- [ ] V2: portão oeste da garagem (mE=GE0=13,5+OE; abertura ~5 m; tipo glassdoor ou aço)
- [ ] V2: cotas 2D/3D da garagem (`dimLine` + `buildDims3D` parametrizado por versão)
- [ ] V3: desenhar 2º pavimento no 2D + ativar cena 3D + ficha medidas V3
- [ ] V3: medidas tab — substituir placeholder
