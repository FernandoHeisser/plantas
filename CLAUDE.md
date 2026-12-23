# CLAUDE.md

Guia para o Claude Code neste repositório. Preferências gerais (idioma, fluxo de git, verificação)
estão no `~/.claude/CLAUDE.md` global; aqui ficam só as regras **deste** projeto + índice para `docs/`.

---

## Metodologia de trabalho — LER E SEGUIR EM TODA SESSÃO

Esta é a forma de trabalho que produziu resultados aprovados pelo cliente. Replicar.

### 1. Incremental, com commits granulares e fluxo de deploy
- Feature branch antes do primeiro commit (`feat/janela-quarto`, `fix/zfight-laje`); nunca direto na `main`.
- **Uma mudança lógica = um commit** (pt-BR + `Co-Authored-By`): o cliente reverte só o que não gostou.
  Ele pediu explicitamente "faz um de cada vez".
- Cliente disse **"concluído"** → skill `/concluir` (merge `--no-ff`, push na `main` = deploy Vercel,
  apagar branches local/remota, `git fetch --prune`). Confirmar: "Branch `<nome>` mergeada na `main`,
  push feito (Vercel vai fazer deploy), branches apagadas."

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

### 6. Regras de código (detalhes no índice de docs abaixo)
- **Fonte única 2D→3D:** mexeu no `buildLayers` (2D) → o 3D acompanha ao reabrir. **Base comum
  propaga V1/V2/V3.** Mudou cota/posição/novo tipo `FURN3D`? **Atualizar o doc correspondente em `docs/` junto.**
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
  de assumir. Se um documento contradisser este CLAUDE.md ou os docs, apontar a divergência ao cliente.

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


## Regras que não podem regredir (resumo — detalhes nos docs)
- **`OE = −5,5`** desloca casa/garagem p/ oeste; os helpers 2D somam `OE` na entrada (2D + GEO + 3D
  acompanham). Geometria 3D manual (`box3d`) soma `OE` explicitamente. Cotas derivam do `OE`.
  → [docs/ARQUITETURA-2D.md](docs/ARQUITETURA-2D.md)
- **Planta = tabelas** no topo do script (`FACE`, `EIXO`, `ESP`, `PAREDES_TERREO`, `VAOS`, `JANELAS`,
  `ESCADAS`, `PILARES`, `PERFIL`, `COB`…). Não reintroduzir número solto em `buildLayers`/`buildBuilding3D`.
- **Herança:** base comum → V1/V2/V3; bloco `v2 || v3` → V2 e V3; bloco `v3` → só V3. Conferir as versões.
- **3D é extrudado do 2D** (`GEO` → `buildBuilding3D`). Novo móvel = tipo em `FURN3D` (`counter`/`chair`
  recebem `model`). Garagem e muro usam `box3d` manual, fora do GEO. → [docs/ARQUITETURA-3D.md](docs/ARQUITETURA-3D.md)
- **Render sob demanda:** qualquer mudança de cena fora da câmera **precisa setar `S._dirty = true`**.
- **Singletons de textura/material** compartilhados entre rebuilds entram no keep-set do `disposeObject3D`.
  Material de `fmat()` é compartilhado: não mutar depois de criado.
- **Three.js r128:** textura de cor precisa `encoding = sRGBEncoding`; traduzir APIs r160+ das skills
  (tabela em ARQUITETURA-3D). Lib nova de CDN (ex.: modo foto) → também no `CDN` do `sw.js` + subir `CACHE`.
- **Etapas da obra:** nova geometria 3D → setar `_ph` antes da seção.
- **Acabamentos mudaram** → atualizar o texto do `iaPrompt` (Exportar p/ IA) e o doc de interiores.
- **Revisão de cômodo com o cliente** → registrar em [docs/COMODOS.md](docs/COMODOS.md).

## Índice de documentação (ler sob demanda)
| Arquivo | Quando ler |
|---|---|
| [docs/ARQUITETURA-2D.md](docs/ARQUITETURA-2D.md) | Coordenadas do lote, `OE`, tabelas da planta, helpers (`rect`, `wall`, `win`, `doorArc`, `cut`…), `buildLayers`, herança, layout da página, overlays/zoom do mapa, cor do terreno, bússola, classes CSS |
| [docs/ARQUITETURA-3D.md](docs/ARQUITETURA-3D.md) | Pipeline 2D→3D, tags `h3d/z3d/m3d`, `FURN3D`, sol/sombra, chão/declive/CPA, cobertura, telhado solar e calhas do V3, z-fight/`polygonOffset`, garagem `box3d`, passeio 1ª pessoa, Exportar p/ IA, modo foto, performance, cotas 3D, etapas da obra e esperas |
| [docs/LAYOUT-V1.md](docs/LAYOUT-V1.md) | Cômodos, portas, janelas do V1; cozinha, acabamentos, fachada, iluminação, hall, banho, varanda norte, V3.1, lavanderia/despensa; muro frontal da V1.1 |
| [docs/V2-V3.md](docs/V2-V3.md) | Pendências V2, sobrado V3 (estrutura, lajes, layout e cômodos do 2º piso) |
| [docs/COMODOS.md](docs/COMODOS.md) | Quais cômodos já foram revisados com o cliente |
| [docs/RECONCILIACAO-V1.md](docs/RECONCILIACAO-V1.md) · [docs/RECONCILIACAO-V2-V3.md](docs/RECONCILIACAO-V2-V3.md) | Estado da migração para o projeto oficial |
| [docs/SUSTENTABILIDADE.md](docs/SUSTENTABILIDADE.md) | Saneamento, cisterna, aquecimento |
| [docs/PERGUNTAS-V1.md](docs/PERGUNTAS-V1.md) · [docs/PROGRESSO.md](docs/PROGRESSO.md) · [docs/MELHORIAS-PASSEIO.md](docs/MELHORIAS-PASSEIO.md) | Perguntas à arquiteta, progresso, melhorias do passeio |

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
