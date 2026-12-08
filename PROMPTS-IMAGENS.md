# IMPULSO — Prompts para geração de imagens

Os prompts estão em **inglês** porque os geradores (Midjourney, ChatGPT/DALL·E, Adobe Firefly, Leonardo) entendem melhor assim. As explicações estão em português.

**Lista de imagens**

| Grupo | Quantidade |
|---|---|
| Hero | 2 composições (cada uma em 2 arquivos) |
| Categorias | 6 imagens |
| Foto institucional | 1 imagem |
| Produtos | 49 variantes de cor × 4 vistas = 196 imagens |

---

## 0. Regras gerais (leia antes de gerar)

### 0.1 Bloco de estilo da marca

Cole este bloco **no final de todos os prompts**:

```
IMPULSO brand visual identity: premium urban sports brand, basketball culture meets streetwear,
color palette royal blue #1265B8, deep navy #13244A, black #080808, white, teal accent #36B5A4,
clean minimal composition, high-end commercial photography, sharp focus, realistic fabric texture,
natural color grading, no watermark
```

### 0.2 Negative prompt

Use o campo de negative prompt da ferramenta. No Midjourney, use `--no ...`.

```
real brand logos, Nike swoosh, Adidas stripes, Jordan logo, Puma, Under Armour, NBA logo, club crests,
FIFA, CBF, text errors, misspelled words, extra letters, watermark, signature, extra fingers,
deformed hands, mannequin, plastic look, cartoon, illustration, 3d render, blurry, low resolution
```

### 0.3 Marca nos produtos

Os geradores erram letras com frequência. Para que a marca saia certa:

- **Logo:** peça apenas *"a small minimal brand mark made of two parallel slanted stripes"* (é o símbolo que o site usa nas ilustrações).
- **Texto "IMPULSO" e números:** o prompt já pede o texto. Se sair errado, corrija depois em um editor (Photoshop, Canva, Photopea) ou use o recurso de edição/inpainting do gerador.
- **Logo oficial:** se você tiver o logo em arquivo, aplique-o na edição final.

### 0.4 Consistência entre as 4 vistas do mesmo produto

O mais difícil é manter o **mesmo produto** em frente, costas, detalhe e uso. Gere a **frente primeiro** e use essa imagem como referência para as outras três:

- **Midjourney:** use a frente como imagem de referência (`--cref` para modelo/personagem e `--sref` para estilo). Mantenha o mesmo `--seed`.
- **ChatGPT / DALL·E:** envie a imagem da frente e peça *"same exact product, same colors and details, now shown from the back"*.
- **Firefly / Leonardo:** use "Reference image" / "Image guidance" com a frente.

A regra do projeto é **nunca usar imagens diferentes para representar a mesma variante**. Confira cor, gola, faixas e número antes de aprovar.

### 0.5 Tamanhos

| Uso | Proporção | Tamanho recomendado | Fundo |
|---|---|---|---|
| Produto (vistas 1 a 3) | 1:1.08 (vertical leve) | 1500 × 1620 px | cinza-claro liso `#F2F3F4` |
| Produto (vista 4 – em uso) | 1:1.08 | 1500 × 1620 px | cena real |
| Hero (foto) | 4:5 (vertical) | 1472 × 1844 px | céu / pista |
| Hero (peça que sai da seção) | — | PNG com fundo transparente | transparente |
| Categorias | 4:3 (horizontal) | 1600 × 1190 px | cena real |
| Foto institucional (corredor) | 8:9 (vertical) | 1184 × 1328 px | cena real |

Nas vistas de estúdio, deixe **margem de ~12% em volta do produto**: o site recorta levemente as bordas (`object-fit: cover`).

### 0.6 Nomes e pastas dos arquivos

```
assets/<pasta>/<slug>-<id-da-cor>-1.jpg   → vista 1
assets/<pasta>/<slug>-<id-da-cor>-2.jpg   → vista 2
assets/<pasta>/<slug>-<id-da-cor>-3.jpg   → vista 3
assets/<pasta>/<slug>-<id-da-cor>-4.jpg   → vista 4 (em uso)
```

Pastas: `camisas-times`, `camisetas`, `shorts`, `calcados`, `corrida` (produtos da modalidade corrida) e `acessorios`. Exemplo: `assets/camisas-times/camisa-listrada-classica-torcedor-azul-branco-1.jpg`. Os ids estão na seção 4 e em `js/data/products.js`.

---

## 1. Hero — carrossel

O site mostra a foto na metade direita do hero, e o tênis "sai" da seção azul e invade a seção branca de baixo. Por isso cada slide precisa de **dois arquivos**:

1. **Foto principal (4:5):** a cena inteira, recortada na altura da borda inferior do hero.
2. **Peça que transborda (PNG transparente):** só a parte do tênis/sola que passa para baixo da borda.

**Jeito mais fácil:**

1. Gere a imagem em **5:7** (um pouco mais alta que 4:5), com o tênis encostando na borda de baixo.
2. Corte os 80% de cima: essa é a foto 4:5.
3. Nos 20% de baixo, remova o fundo e deixe só o tênis (remove.bg, Photoshop "Remover fundo" ou Canva). Esse é o PNG.

Se preferir, me mande a imagem gerada que eu faço o corte e o encaixe no código.

### 1.1 Slide 1 — Basquete ("JOGUE SEM LIMITES.")

Arquivos atuais: `assets/hero/basquete-jogador.jpg` (foto, 686×860) e `assets/hero/basquete-sola.png` (sola recortada, 686×150, transparente). Já aplicados no site.

```
Extreme low-angle worm's-eye view sports photograph of a young athletic basketball player
in mid-air jumping toward the hoop, shot from directly below, dramatic forced perspective:
his right foot is extremely close to the camera so the black rubber outsole of his basketball
sneaker fills the lower-left part of the frame, huge and slightly out of focus, herringbone
traction pattern visible, white crew sock; he holds a teal (#36A3A8) basketball with
"IMPULSO" printed on it in his left hand, wearing a deep navy (#13244A) sleeveless basketball
jersey with teal trim and subtle teal player graphics, matching navy shorts with teal hem,
curly dark hair, determined expression looking up at the rim; clear saturated royal blue sky
(#1A66BE) with a few soft white clouds, glass backboard and orange rim partially visible on
the right edge, top of an urban concrete building in the lower right corner,
bright midday sunlight, crisp shadows, high-energy freeze-frame of maximum jump height,
vertical composition, subject on the right two-thirds, clean sky on the left edge
blending into solid blue, 3D depth, cinematic commercial sports campaign
--ar 5:7
```

O **lado esquerdo da imagem precisa ser céu limpo**: ele se funde com o fundo azul do site, onde fica o título.

### 1.2 Slide 2 — Corrida ("SUPERE SEUS LIMITES.")

Arquivos atuais: `assets/hero/corrida-corredora.jpg` (foto, 686×860) e `assets/hero/corrida-tenis.png` (tênis recortado, 686×150, transparente). Já aplicados no site. A composição original está em `assets/originais/hero-campanha.png`.

```
Low-angle dynamic sports photograph of a young athletic runner sprinting straight toward the
camera on an outdoor athletics track at sunrise, forced perspective: the leading foot is
extremely close to the lens so a royal blue (#0874CF) running shoe with a thick white foam
midsole and teal (#36B5A4) accents fills the lower part of the frame, sharp and detailed,
the runner's body behind it slightly motion-blurred conveying speed, frozen at the moment of
impact; runner wears a black lightweight running tank and short black running shorts with
teal details; background: deep blue sky (#0A2A63 at the top) fading into a warm cyan and
golden glow at the horizon around 60% of the image height, stadium floodlights and a soft
city skyline silhouette on the horizon, white lane lines converging in perspective,
cinematic backlight with rim light on the athlete, sense of freedom and speed, 3D depth,
vertical composition, subject on the right, darker clean sky on the left edge,
premium running brand campaign
--ar 5:7
```

O **horizonte deve ficar a cerca de 60% da altura** da imagem: é onde o degradê de fundo do site muda de cor, e assim a foto se funde com ele.

---

## 2. Imagens das categorias (cards da página inicial)

Formato **4:3**. Os cards exibem o nome da categoria em branco no canto inferior esquerdo, então **deixe esse canto mais escuro e sem detalhes importantes**.

**Camisas de Times** → `assets/categorias/camisas-de-times.jpg`

```
Back view of a young soccer player standing in an amateur football pitch at golden hour,
wearing a royal blue and white vertical striped soccer jersey with "IMPULSO" and the number 10
printed on the back, stadium floodlights and warm haze in the background, shallow depth of
field, darker lower-left area, cinematic sports photography --ar 4:3
```

**Camisetas** → `assets/categorias/camisetas.jpg`

```
Back view of a basketball player on an outdoor urban court wearing a deep navy basketball
tank top with teal graphic patterns, "IMPULSO" and number 8 on the back, chain-link fence and
city buildings blurred behind, late afternoon light, darker lower-left area --ar 4:3
```

**Shorts** → `assets/categorias/shorts.jpg`

```
Close-up crop from waist to knees of a basketball player wearing loose basketball shorts with
a teal and dark green camouflage pattern, white t-shirt, holding a teal basketball against his
hip, outdoor court, natural light, darker lower-left area --ar 4:3
```

**Calçados** → `assets/categorias/calcados.jpg`

```
Low close-up of a royal blue and teal mid-top basketball sneaker with white midsole stepping on
an outdoor blue basketball court, navy crew sock, dramatic side light, court lines visible,
shallow depth of field, darker lower-left area --ar 4:3
```

**Corrida** → `assets/categorias/corrida.jpg`

```
Runner in motion on a city waterfront path at sunrise, side view, mid-stride with both feet
off the ground, black running tank and shorts with teal details, royal blue running shoes,
warm backlight, motion blur in the background, darker lower-left area --ar 4:3
```

**Acessórios** → `assets/categorias/acessorios.jpg`

```
Flat lay on a dark blue basketball court surface: teal basketball with "IMPULSO" print,
navy crew basketball socks with teal stripes, black running cap, royal blue stainless steel
water bottle, neatly arranged with generous spacing, top-down view, soft daylight,
darker lower-left area --ar 4:3
```

Depois de trocar as imagens, atualize o campo `image` de cada categoria em `js/data/products.js`, ou me peça que eu atualizo.

---

## 3. Foto institucional ("O esporte não começa no placar.")

Arquivo atual: `assets/institucional/corredor-orla-por-do-sol.jpg` (1184×1328, já aplicado; a marca que aparecia nos tênis foi removida). Para trocar, use uma foto vertical na proporção **8:9**. O prompt abaixo é o da versão anterior: se for usá-lo, troque `--ar 8:7` por `--ar 8:9`.

```
Young female basketball player with voluminous curly red hair standing on an outdoor urban
basketball court, wearing an oversized black cotton t-shirt with a small teal "IMPULSO"
print on the chest, spinning an off-white basketball on her index finger, confident relaxed
look at the camera, chain-link fence, hoop and city apartment buildings behind,
late afternoon natural light, authentic documentary style --ar 8:7
```

---

## 4. Produtos

### 4.1 Como montar o prompt

Junte as partes nesta ordem:

```
[TEMPLATE DA VISTA] + [DESCRIÇÃO DA VARIANTE] + [BLOCO DE ESTILO 0.1]
```

Os templates (seção 4.2) têm o marcador `{PRODUCT}`. Substitua-o pela descrição da variante (seção 4.3).

Exemplo completo (p001, Azul/Branco, vista 1):

```
Professional e-commerce studio product photo of a short-sleeve soccer jersey
regular fit, V-neck with ribbed collar, vertical stripes alternating royal blue
(#1265B8) and white, small embroidered shield crest on the left chest, small brand mark of
two slanted stripes on the right chest, white cuffs, front view, ghost mannequin
(invisible mannequin) effect showing natural 3D shape, centered, generous margin,
seamless light gray background #F2F3F4, soft even studio lighting, subtle contact shadow
below, ultra sharp fabric detail. IMPULSO brand visual identity: premium urban sports brand,
... --ar 25:27
```

### 4.2 Templates por tipo de produto

`--ar 25:27` equivale à proporção 1:1.08. Em ferramentas sem esse parâmetro, peça uma imagem quadrada levemente vertical (1500 × 1620 px).

#### A) Camisas, camisetas e regatas (p001 a p011)

| Vista | Template |
|---|---|
| 1 – Frente | `Professional e-commerce studio product photo of {PRODUCT}, front view, ghost mannequin (invisible mannequin) effect showing natural 3D shape, centered, generous margin, seamless light gray background #F2F3F4, soft even studio lighting, subtle contact shadow below, ultra sharp fabric detail --ar 25:27` |
| 2 – Costas | `Professional e-commerce studio product photo of the same {PRODUCT}, back view, ghost mannequin effect, centered, generous margin, seamless light gray background #F2F3F4, soft even studio lighting --ar 25:27` |
| 3 – Detalhe | `Macro close-up detail photo of {PRODUCT}: collar, crest/print and fabric texture, shallow depth of field, seamless light gray background #F2F3F4, studio lighting --ar 25:27` |
| 4 – Em uso | `Lifestyle sports photo of a young Brazilian athlete wearing {PRODUCT}, {SCENE}, natural light, authentic candid moment, product clearly visible and in focus --ar 25:27` |

#### B) Shorts (p012 a p015)

| Vista | Template |
|---|---|
| 1 – Frente | `Professional e-commerce studio product photo of {PRODUCT}, front view, ghost mannequin effect, centered, generous margin, seamless light gray background #F2F3F4, soft studio lighting --ar 25:27` |
| 2 – Costas | `Same {PRODUCT}, back view, ghost mannequin effect, seamless light gray background #F2F3F4 --ar 25:27` |
| 3 – Detalhe | `Macro close-up of {PRODUCT}: waistband, drawstring, side panel and fabric texture, light gray background #F2F3F4 --ar 25:27` |
| 4 – Em uso | `Lifestyle photo of a young athlete wearing {PRODUCT}, framed from waist to knees, {SCENE}, natural light --ar 25:27` |

#### C) Tênis (p016 a p020)

| Vista | Template |
|---|---|
| 1 – Lateral externa | `Professional e-commerce studio photo of a single {PRODUCT}, lateral side profile view, toe pointing right, centered, generous margin, seamless light gray background #F2F3F4, soft studio light, subtle reflection and contact shadow --ar 25:27` |
| 2 – Lateral interna | `Same single {PRODUCT}, medial (inner) side profile view, toe pointing left, light gray background #F2F3F4 --ar 25:27` |
| 3 – Solado | `Same {PRODUCT}, outsole bottom view showing the full traction pattern, shoe slightly rotated, light gray background #F2F3F4 --ar 25:27` |
| 4 – Em uso | `Low-angle lifestyle photo of an athlete's feet wearing {PRODUCT}, {SCENE}, dynamic motion, shallow depth of field --ar 25:27` |

#### D) Acessórios (p021 a p025)

| Vista | Template |
|---|---|
| 1 – Frente | `Professional e-commerce studio photo of {PRODUCT}, front view, centered, generous margin, seamless light gray background #F2F3F4, soft studio light --ar 25:27` |
| 2 – Costas / par / lateral | ver a observação de cada produto |
| 3 – Detalhe | `Macro close-up of {PRODUCT} showing material texture and brand mark, light gray background #F2F3F4 --ar 25:27` |
| 4 – Em uso | `Lifestyle photo of an athlete using {PRODUCT}, {SCENE}, natural light --ar 25:27` |

#### Cenas para a vista 4 (`{SCENE}`)

| Modalidade | `{SCENE}` |
|---|---|
| Basquete | `on an outdoor urban basketball court with a chain-link fence and city buildings, late afternoon sun` |
| Futebol | `on an amateur grass football pitch at golden hour, floodlights in the background` |
| Corrida | `running on a city park path at sunrise, motion blur in the background` |
| Lifestyle | `on an urban street with concrete walls and soft overcast light, streetwear styling` |

### 4.3 Descrições das variantes (`{PRODUCT}`)

Os códigos de cor (#...) ajudam o gerador. Mantenha-os no prompt.

#### CAMISAS DE TIMES — cena: Futebol

**p001 · Camisa Listrada Clássica — Torcedor**
- `azul-branco`: `a short-sleeve soccer jersey, regular fit, V-neck with ribbed collar, vertical stripes alternating royal blue (#1265B8) and white, small embroidered shield crest on the left chest, small brand mark of two slanted stripes on the right chest, white cuffs; back: "IMPULSO" above a large number 10 on a solid blue panel`
- `preto-verde`: `a short-sleeve soccer jersey, regular fit, V-neck with ribbed collar, vertical stripes alternating black and teal (#36B5A4), small embroidered shield crest on the left chest, small brand mark on the right chest, teal cuffs; back: "IMPULSO" above a large number 10`

**p002 · Camisa Listrada Clássica — Jogador**
- `azul-branco`: `a slim-fit authentic player version soccer jersey, lightweight micro-perforated fabric, V-neck, vertical royal blue (#1265B8) and white stripes, heat-pressed shield crest on the left chest, silicone gripper hem; back: "IMPULSO" and number 10`

**p003 · Camisa Faixa Diagonal — Torcedor**
- `branca-azul`: `a short-sleeve white soccer jersey with a bold royal blue (#1265B8) diagonal sash running from the right shoulder to the left hip, crew neck, small shield crest on the left chest; back: "IMPULSO" and number 7`
- `verde-preto`: `a short-sleeve teal (#36B5A4) soccer jersey with a bold black diagonal sash from the right shoulder to the left hip, crew neck, small shield crest; back: "IMPULSO" and number 7`

**p004 · Camisa Retrô Gola Polo — Torcedor**
- `vinho`: `a retro-style burgundy (#7A1F33) soccer jersey in piqué fabric, off-white polo collar with a two-button placket, off-white ribbed cuffs, small embroidered crest on the left chest; back: "IMPULSO" and number 9`
- `marinho`: `a retro-style navy blue (#14213D) soccer jersey in piqué fabric, teal (#36B5A4) polo collar with a two-button placket, teal ribbed cuffs, small embroidered crest; back: "IMPULSO" and number 9`

**p005 · Camisa de Treino Futebol**
- `verde-agua`: `a plain teal (#36B5A4) soccer training jersey with dark green-black (#0B2E2B) mesh side panels, V-neck, small brand mark on the chest, no number`
- `preta`: `a plain black soccer training jersey with teal (#36B5A4) mesh side panels, V-neck, small brand mark on the chest, no number`

#### CAMISETAS E REGATAS

**p006 · Regata de Basquete Impulso Pro #8** — cena: Basquete
- `marinho-verde`: `a deep navy (#13244A) basketball tank top jersey in breathable mesh, deep armholes, teal (#36B5A4) piping on the neck and armholes, teal side panels with subtle abstract player graphics, "IMPULSO" wordmark across the chest and a large teal-outlined number 8; back: "IMPULSO" and number 8`
- `branca-azul`: `a white basketball tank top jersey in breathable mesh, royal blue (#1265B8) piping on the neck and armholes, blue side panels, "IMPULSO" wordmark across the chest and a blue-outlined number 8; back: "IMPULSO" and number 8`

**p007 · Regata Reversível de Treino** — cena: Basquete
- `azul-branca`: `a reversible basketball practice tank top, royal blue (#1265B8) on the outside with the white inside visible at the armholes, light mesh fabric, small brand mark, no number`
- `preta-verde`: `a reversible basketball practice tank top, black on the outside with the teal (#36B5A4) inside visible at the armholes, light mesh fabric, small brand mark, no number`

**p008 · Camiseta Oversized Impulso** — cena: Lifestyle
- `preta`: `an oversized heavyweight black cotton t-shirt with dropped shoulders, "IMPULSO" wordmark screen-printed in teal (#36B5A4) across the chest, small two-stripe brand mark below it`
- `branca`: `an oversized heavyweight white cotton t-shirt with dropped shoulders, "IMPULSO" wordmark screen-printed in royal blue (#1265B8) across the chest`
- `verde-agua`: `an oversized heavyweight teal (#36B5A4) cotton t-shirt with dropped shoulders, "IMPULSO" wordmark screen-printed in dark green-black across the chest`

**p009 · Camiseta Dry de Treino** — cena: Basquete
- `azul`: `a regular-fit royal blue (#1265B8) quick-dry training t-shirt, smooth technical fabric, small reflective white two-stripe brand mark on the chest`
- `cinza`: `a regular-fit heather gray (#9EA3A8) quick-dry training t-shirt, small black two-stripe brand mark on the chest`

**p010 · Camiseta de Corrida Run Leve** — cena: Corrida
- `azul-royal`: `an ultralight royal blue (#0874CF) running t-shirt with perforated ventilation zones on the back, flat seams, small reflective details and a white brand mark`
- `verde-agua`: `an ultralight teal (#36B5A4) running t-shirt with perforated ventilation zones on the back, flat seams, small reflective details and a white brand mark`

**p011 · Camiseta Manga Longa Run UV** — cena: Corrida
- `preta`: `a black long-sleeve running top with UV protection fabric, thumbholes at the cuffs, teal (#36B5A4) brand mark, reflective details`
- `branca`: `a white long-sleeve running top with UV protection fabric, thumbholes at the cuffs, royal blue (#0874CF) brand mark, reflective details`

#### SHORTS

**p012 · Short de Basquete Pro** — cena: Basquete
- `marinho-verde`: `long below-the-knee deep navy (#13244A) basketball shorts in mesh, wide elastic waistband with teal drawstring, teal (#36B5A4) side stripes, side pockets, small brand mark on the leg`
- `preto-branco`: `long below-the-knee black basketball shorts in mesh, wide elastic waistband with white drawstring, white side stripes, side pockets, small brand mark`

**p013 · Short Camuflado Street** — cena: Lifestyle
- `camo-verde`: `loose basketball-style shorts with an exclusive camouflage pattern in teal shades (#3D8F88, #1F5C58 and light aqua), elastic waistband, side pockets`
- `camo-azul`: `loose basketball-style shorts with an exclusive camouflage pattern in blue shades (#2C5D9C, #173763 and light blue), elastic waistband, side pockets`

**p014 · Short de Corrida 5"** — cena: Corrida
- `preto`: `black 5-inch running shorts with a built-in compression liner, split sides, zippered back pocket, teal (#36B5A4) reflective details`
- `azul-royal`: `royal blue (#0874CF) 5-inch running shorts with a built-in compression liner, split sides, zippered back pocket, white reflective details`

**p015 · Short de Futebol Treino** — cena: Futebol
- `branco`: `white mid-thigh soccer training shorts, elastic waistband with drawstring, small royal blue brand mark on the leg`
- `preto`: `black mid-thigh soccer training shorts, elastic waistband with drawstring, small white brand mark on the leg`

#### CALÇADOS

**p016 · Tênis de Basquete Impulso Elevate** (cano médio) — cena: Basquete
- `azul-verde`: `a mid-top basketball sneaker, royal blue (#1462C4) knit upper with lateral support overlays, two slanted teal (#36B5A4) speed stripes on the side, padded collar, white cushioned midsole, black herringbone rubber outsole`
- `preto-branco`: `a mid-top basketball sneaker, black knit upper with support overlays, two slanted white speed stripes on the side, padded collar, white midsole, black herringbone outsole`

**p017 · Tênis de Basquete Impulso Court Low** (cano baixo) — cena: Basquete
- `branco-azul`: `a low-top basketball sneaker, white lightweight knit upper, two slanted royal blue (#1265B8) speed stripes on the side, white midsole, black rubber outsole`
- `verde-preto`: `a low-top basketball sneaker, teal (#36B5A4) lightweight knit upper, two slanted black speed stripes, white midsole, black rubber outsole`

**p018 · Tênis de Corrida Impulso Run Flow** (amortecimento máximo) — cena: Corrida
- `azul-royal`: `a max-cushion road running shoe, royal blue (#0874CF) engineered mesh upper, thick high-stack white foam midsole with a rocker shape, two slanted teal speed stripes, reflective heel tab`
- `verde-agua`: `a max-cushion road running shoe, teal (#36B5A4) engineered mesh upper, thick high-stack black foam midsole, two slanted black speed stripes`

**p019 · Tênis de Corrida Impulso Run Daily** — cena: Corrida
- `preto-verde`: `an everyday running shoe, black mesh upper, padded tongue, two slanted teal (#36B5A4) speed stripes, white foam midsole, teal outsole`
- `cinza-azul`: `an everyday running shoe, light gray (#A7ADB3) mesh upper, two slanted royal blue (#1265B8) speed stripes, white foam midsole, blue outsole`

**p020 · Tênis de Corrida Impulso Run Pace** (performance) — cena: Corrida
- `branco-verde`: `a lightweight racing running shoe, white translucent mesh upper, two slanted teal (#36B5A4) speed stripes, teal foam midsole with a visible propulsion plate, thin dark teal outsole`

#### ACESSÓRIOS

**p021 · Meia Cano Alto Impulso** — vista 2: `the pair of socks laid flat side by side` — cena: Basquete
- `marinho`: `a deep navy (#13244A) crew-length basketball sock with two teal (#36B5A4) stripes at the top, cushioned heel and toe, small teal brand mark on the leg`
- `branca`: `a white crew-length basketball sock with two royal blue (#1265B8) stripes at the top, cushioned heel and toe, small blue brand mark`

**p022 · Meia de Corrida Cano Curto** — vista 2: `the pair laid flat side by side` — cena: Corrida
- `preta`: `a black low-cut running sock with a heel tab, seamless toe, teal (#36B5A4) brand mark`
- `verde-agua`: `a teal (#36B5A4) low-cut running sock with a heel tab, seamless toe, white brand mark`

**p023 · Bola de Basquete Impulso Tamanho 7** — vista 2: `the ball rotated showing the seams from another angle` — cena: Basquete
- `verde-agua`: `an official size 7 basketball in teal (#36A3A8) pebbled composite leather with dark seams and "IMPULSO" printed in white`
- `branca`: `an official size 7 basketball in off-white cream (#ECE7DF) pebbled leather with navy (#13244A) seams and "IMPULSO" printed in navy`

**p024 · Boné Impulso Run** — no template D, use na vista 1 `side profile view` (no lugar de "front view"), na vista 2 `front view` e na vista 3 `back view showing the adjustable strap` — cena: Corrida
- `preto`: `a lightweight black running cap with a flexible curved brim, perforated panels, teal (#36B5A4) brand mark on the front, reflective detail`
- `branco`: `a lightweight white running cap with a flexible curved brim, perforated panels, royal blue (#0874CF) brand mark on the front`

**p025 · Garrafa Térmica Impulso 750 ml** — vista 2: `back view showing "750 ml" printed`, vista 3: `close-up of the lid with carry handle` — cena: Corrida
- `azul`: `a 750 ml double-wall stainless steel water bottle, matte royal blue (#1265B8) powder coat, black lid with carry handle, "IMPULSO" printed vertically in white`
- `preta`: `a 750 ml double-wall stainless steel water bottle, matte black powder coat, black lid with carry handle, "IMPULSO" printed vertically in teal (#36B5A4)`

---

## 5. Como ligar as imagens no site

Em `js/data/products.js`, adicione `images` em cada cor, na ordem das vistas:

```js
{ id: 'azul-branco', name: 'Azul / Branco', hex: '#1265b8', secondary: '#ffffff',
  images: [
    'assets/camisas-times/camisa-listrada-classica-torcedor-azul-branco-1.jpg',  // frente
    'assets/camisas-times/camisa-listrada-classica-torcedor-azul-branco-2.jpg',  // costas
    'assets/camisas-times/camisa-listrada-classica-torcedor-azul-branco-3.jpg',  // detalhe
    'assets/camisas-times/camisa-listrada-classica-torcedor-azul-branco-4.jpg',  // em uso
  ],
  stock: st('PP:4 P:10 M:14 G:9 GG:5 XG:2') },
```

As cores sem `images` continuam usando as ilustrações automáticas, então dá para trocar aos poucos.

### Checklist antes de publicar cada imagem

- [ ] Mesma cor e mesmos detalhes nas 4 vistas da variante
- [ ] Texto "IMPULSO" e números escritos corretamente
- [ ] Nenhuma logo de outra marca (inclusive em tênis e bolas)
- [ ] Mãos e rostos sem deformações nas fotos "em uso"
- [ ] Fundo cinza-claro uniforme nas vistas de estúdio
- [ ] Imagem exportada em JPG (qualidade ~85) com até ~400 KB, para o site continuar rápido
