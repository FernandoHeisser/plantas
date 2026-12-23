# Layout V1 (projeto oficial), interiores, acabamentos, iluminação, varanda/V3.1 e muro frontal da V1.1

> Movido do `CLAUDE.md` (2026-12-21) para não carregar em toda sessão. Ler quando a tarefa tocar neste assunto. Mudou o código descrito aqui → atualizar este arquivo junto.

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


## Muro frontal da V1.1: portão de correr + muro verde (2026-12-23)

Substitui o esboço Rev. B (basculante, pórtico e muro misto). Vale na **V1.1** e é herdado por V2/V3/V3.1. Vista da
rua = **norte à esquerda**. Fonte única: tabela `MURO_F` (cotas) → `frontWallsFences2D()` (2D) + bloco do muro em
`buildBuilding3D` (3D manual, `box3d`, fora do GEO, **sem OE**). Fase `_ph = PH.muro`.

| Trecho | mN | Conteúdo |
|---|---|---|
| Portão (NORTE) | 7,20 → 12,20 | vão livre de **5,00 m, sem viga em cima**. Folha única 5,15 × 2,10 em alumínio grafite, ripada em relevo **sem frestas**, atrás do muro (mE 0,55); corre 5,10 m **para o sul** |
| Muro verde (CENTRO) | 2,00 → 7,20 | muro recuado 0,35 m; canteiro na frente, **dentro do lote**, com trepadeira e folhagem baixa no pé. Guarda a folha aberta |
| Canto técnico (SUL) | 0 → 2,00 | muro liso areia na testada: poste, medidor de luz, relógio de água, portinhola do limpa-fossa e **caixa de encomendas e cartas** (`MURO_F.caixa`) |

**Decisões do cliente (não regredir):**
- Nada de portão que sobe (limita a altura e pode cair). Eletrônico, corre para **um lado só**, sempre à **esquerda**:
  há um poste na calçada perto do centro (`posteRua`, a ~7,25 m da divisa norte, estimado por foto, ±0,5 m; falta medir) e o canto direito é das instalações.
- Vão de 5 m: 4 m foi recusado por ser apertado para manobrar.
- Porta de pedestre **embutida na folha** (0,80 × 1,90, uso raro), por isso a altura de 2,10 m. Precisa de sensor que
  trave o motor com a porta aberta.
- **Sem furos nem frestas** (dão a sensação de alguém espiando): cobogó, tijolo vazado e gradil foram descartados.
- **Caixa de encomendas do maior tamanho possível** (1,00 × 1,15 × 0,75 por fora, base a 0,60 para a mangueira passar embaixo),
  com fenda de cartas, entrega pela rua e retirada por dentro. Por travar sozinha e caber uma criança, precisa de abertura
  de emergência por dentro. **Sem interfone** no canto direito: não há porta desse lado.
- Não pode parecer prisão nem pedir troca frequente: sem madeira natural; ferragens inox ou galvanizadas.

**Muro norte verde** (`MURO_F.norte`): só nos 8 m do pátio (mE 0,75 → 8,0), canteiro de 0,40 em 3 lances que acompanham
o piso, trepadeira até o topo. O resto do muro fica liso; na V3.1 continua a trepadeira do terraço e o ripado do gourmet.
Muros de divisa pintados de areia (`COR_EXT.fachada`).

- **Plantas:** unha-de-gato nos dois (gruda sozinha, aceita sombra). No pé: liríope/agapanto na frente (sol da tarde),
  samambaia/clorofito no norte (sombra). Mudas a cada 40–50 cm. Poda 3 a 4 vezes por ano, longe do trilho.
- **3D da vegetação:** `verdeMuro3D(g)` (tufos fundidos por cor, em moitas de volume irregular; tipo `'frente'` = face oeste,
  `'parede'` = face sul/norte). No modo foto a trepadeira vira cartões de folha (`corFoto`) e o canteiro vira plantas reais
  (slots do grupo `plantasMuro`, mesmos modelos do terraço da V3.1).
- **Muros de divisa N e S:** alvenaria, colunas a cada 5 m para dentro do lote, seguindo o declive. Fundos: cerca de madeira.
- **A conferir:** largura do rebaixo do meio-fio e altura máxima de muro na prefeitura; posição real do poste.

---


