# Product card creation at LoadUp: As-Is analysis and To-Be with Claude

**Goal:** Create product cards faster and with fewer errors. Claude generates and validates the text, and a person makes the final decision.

> **Note:** Part 1 (sections 1–3) is the As-Is analysis: process, baseline audit and KPIs. Part 2 (section 4) is the To-Be process with Claude, two pilots, results and next improvements.

| Item | Details |
| --- | --- |
| *Type* | Business analysis case study in e-commerce content operations |
| *Store* | [LoadUp](https://loadup.com.ua), an online store in Ukraine that sells electronics, accessories, and gaming products |
| *Scope* | 9 live product cards in the Pop culture and gaming category |
| *My role* | Author of this study. Previously a project manager and business analyst at LoadUp |
| *Data* | Public product pages, desktop and mobile, audited on December 18, 2026 |
| *Tools* | Claude for analysis, the audit, card generation and validation; BPMN for process models; dashboards for As-Is and To-Be KPIs |

## 1. Problem

Creating a single product card at LoadUp takes **25 minutes on the site** (text and card fields) plus **7 minutes in 1C** (the ERP). Photos take another 10–20 minutes, depending on how many there are and how complex. The work passes through four roles. Even so, the published cards are inconsistent and contain factual errors: brand and model don't match, descriptions are copied from other products, and attributes contradict the title.

The goal of the study is to cut creation time and error rate without lowering findability (views), by moving text generation and validation to Claude and keeping a human in the loop for decisions.

**KPIs**

| KPI | How it is measured |
| --- | --- |
| Card creation time | Minutes per card, logged separately for the site and for 1C |
| Correctness | Share of failed checks per card against the quality checklist |
| Views / findability | Proxy before launch: SEO fields and mobile layout checks. After launch: page views per card |

## 2. As-Is process

### 2.1 Roles

| Role | Responsibility in the process |
| --- | --- |
| **Category managers** | Register new products: correct name, supplier link, source content |
| **Content managers** | Build the card: check the name, collect and retouch media, write the description, fill the card from templates |
| **SEO** | Give title and description recommendations; review the draft |
| **Warehouse** | Review the draft against the physical product; fill in the checklist |

### 2.2 BPMN diagram (simplified)

```mermaid
flowchart LR
  classDef event fill:#fff,stroke:#333,stroke-width:2px;
  classDef endEvent fill:#fff,stroke:#333,stroke-width:4px;
  classDef task fill:#eef3ff,stroke:#3b5bdb,color:#111;
  classDef manual fill:#ffe8cc,stroke:#e8590c,color:#111;
  classDef gateway fill:#fff9db,stroke:#f08c00,color:#111;
  classDef data fill:#d0ebff,stroke:#1971c2,color:#111;

  subgraph CM["Category managers"]
    S((New products<br/>arrive)):::event --> C1[Fill in correct product name<br/>+ supplier link + content]:::task
  end

  subgraph CT["Content managers"]
    D1[/Products to list<br/>→ checklist/]:::data
    subgraph BUILD["Card creation"]
      K1[Check product name with AI<br/>and on Rozetka, Allo]:::task --> K2[Collect HQ photos<br/>and video]:::task
      K2 --> K3[Retouch photos, add brand,<br/>create infographics]:::manual
      K3 --> K4[Write description]:::task
      K4 --> K5[Check description on<br/>authoritative sites]:::task
      K5 --> K6[Fill card from templates]:::task
    end
    V1[Draft review:<br/>content]:::task
    G{All OK?}:::gateway
    E(((Card published))):::endEvent
  end

  subgraph SEO["SEO"]
    R1[Title<br/>recommendations]:::task
    R2[Description<br/>recommendations]:::task
    V3[Draft review:<br/>SEO]:::task
    F2[Fill in checklist:<br/>SEO]:::task
  end

  subgraph WH["Warehouse"]
    V2[Draft review:<br/>warehouse]:::task --> W1[Check product matches<br/>checklist description]:::task
    F1[Fill in checklist:<br/>warehouse]:::task
  end

  C1 --> D1 --> K1
  R1 -.-> K1
  R2 -.-> K4
  K6 --> V1
  V1 -- handover for review --> V2
  V1 --> V3
  W1 --> G
  V3 --> G
  G -- Yes --> F1
  G -- Yes --> F2
  F1 --> E
  F2 --> E
  G -- No --> K1
```

*Dashed arrows are SEO input to content steps. The orange task (retouching) is the most manual step. The "Card creation" group and the three draft reviews form the "card validation" stage of the original diagram. Entry into 1C (category, subcategory, price and other fields) is a separate step that is not shown in the original diagram.*

### 2.3 Process steps

| # | Step | Role | Notes |
| --- | --- | --- | --- |
| 1 | New products arrive | Category managers | Start event |
| 2 | Fill in the correct product name, supplier link and content | Category managers | Creates the "products to list" checklist |
| 3 | Check the product name with AI and on authoritative sites (Rozetka, Allo) | Content managers | Uses SEO title recommendations |
| 4 | Collect HQ photos and video | Content managers | |
| 5 | Retouch photos, add the brand, create infographics | Content managers | Fully manual |
| 6 | Write the description | Content managers | Uses SEO description recommendations. In practice copied from the partner's site |
| 7 | Check the description on authoritative sites | Content managers | |
| 8 | Fill in the card from templates | Content managers | Categories copied from the source, checked against competitors' websites |
| 9 | Draft review: content, then handover | Content managers | |
| 10 | Draft review: warehouse, and check that the product matches the checklist | Warehouse | Runs in parallel with step 11 |
| 11 | Draft review: SEO | SEO | |
| 12 | Gateway "All OK?" | — | **No** → back to step 3, the whole card is reworked |
| 13 | Fill in the checklist (warehouse and SEO) | Warehouse, SEO | |
| 14 | Card published | — | End event. 1C entry happens separately (7 min) |

### 2.4 Pain points

1. **Validation comes last.** Errors are found only after the card is fully built, and a single "No" sends the card back to step 3.
2. **Descriptions are not written from a fact base.** Text is copied from partner sites, and categories are copied from the source and only checked against competitors' websites, so another product's details leak in. The audit found these errors in live cards.
3. **Three reviewers, no shared standard.** Content, SEO and warehouse each review the draft, but the 9 cards use three different description templates (new, old, free-form).
4. **Manual media work.** Retouching, branding and infographics are done by hand for every card.
5. **Double data entry.** The same product data is typed into the site and into 1C.

## 3. As-Is baseline (audit of 9 live cards)

![As-Is audit dashboard: compliance, critical errors, weakest blocks and most frequent failures](docs/as-is-dashboard.png)

*Dashboard of the As-Is audit. HTML version: [`docs/as-is-dashboard.html`](docs/as-is-dashboard.html) (download and open in a browser, or publish with GitHub Pages).*

### 3.1 Method: a 26-point checklist with sources

Each card was checked against a **quality checklist of 26 points in six blocks**. Every point is backed by an external source: Google Merchant Center, Google Search Central, Ukrainian consumer and language regulation, WCAG, or marketplace photo rules. Where no external rule exists, the point is marked as a **LoadUp standard**, an internal rule of the store.

- **21 text points** (T, I, S, D, A and P6) can be checked from the page text and code. In the To-Be process they are validated automatically.
- **5 photo points** (P1–P5) are checked visually.
- **D5** (age limit and hazard) applies only to toys. The 6 non-toy cards are scored on 25 points, the 3 building sets on 26, which gives **228 checks** in total.
- Grammar (D7) and the photos were assessed manually.

Severity: **Critical** means the buyer gets false information, so the card must not be published. **Major** means the card is truthful but incomplete or hard to find, so it is fixed before publishing. **Minor** covers style and tidiness and is fixed in batches.

| Code | Check | Severity | Source |
| --- | --- | --- | --- |
| T1 | Title formula: type + brand + model + key attributes (colour, size, number of pieces) | Major | [Google Merchant Center: title structure](https://support.google.com/merchants/answer/7348545) |
| T2 | Brand and model/SKU present and identical in title, URL, description, attributes and photos | Critical | [Google: conflicting brand/GTIN values](https://support.google.com/merchants/answer/13693497) |
| T3 | Title no longer than 150 characters | Major | [Google: product data specification](https://support.google.com/merchants/answer/7052112) |
| T4 | Title in Ukrainian (other languages only as a duplicate), no hidden characters | Major | [State Consumer Service: language in online stores](https://dpss.gov.ua/news/znai-svoi-prava-obsluhovuvannia-ukrainskoiu-movoiu-pravo-kozhnoho-spozhyvacha) |
| T5 | Spelling, brand case, agreement of numerals | Minor | LoadUp standard |
| I1 | GTIN filled in; if the product has none, brand + manufacturer part number (MPN) | Major | [Google: GTIN](https://support.google.com/merchants/answer/188494), [Google: brand](https://support.google.com/merchants/answer/6324351) |
| S1 | Meta title contains type + brand + model | Minor | LoadUp standard |
| S2 | Unique meta description, not a store-wide template | Minor | LoadUp standard |
| S3 | URL matches the product: model, number of pieces, variant | Major | LoadUp standard |
| D1 | Facts in the description match the title and attributes | Critical | [Google: title and description must describe the product accurately](https://support.google.com/merchants/answer/7052112) |
| D2 | No traces of another product: other models, brands, alt text | Critical | LoadUp standard |
| D3 | Main specifications and package contents are listed | Major | [Law of Ukraine "On Consumer Protection"](https://iplex.com.ua/doc.php?code=1023-12) |
| D4 | Manufacturer or trademark and the warranty period are stated | Major | [Law of Ukraine "On Consumer Protection"](https://iplex.com.ua/doc.php?code=1023-12) |
| D5 | Toys (children under 14): age limit together with a specific hazard, e.g. "Not for children under 3: small parts" | Critical | [State Consumer Service: toy safety](https://dpss.gov.ua/news/znai-svoi-prava-na-shcho-zvernuty-uvahu-pry-vybori-dytiachoi-ihrashky) |
| D6 | Factual lead paragraph, no "Imagine…" openings | Minor | LoadUp standard (benchmark: prostomykolka.com.ua) |
| D7 | Grammar, vocabulary errors, machine translation (prompt 2 flags it, a person decides when in doubt) | Major | [State Consumer Service: language](https://dpss.gov.ua/news/znai-svoi-prava-obsluhovuvannia-ukrainskoiu-movoiu-pravo-kozhnoho-spozhyvacha) |
| A1 | Mandatory attributes of the subcategory are filled in | Major | Marketplace practice: parameters per category |
| A2 | Attribute values do not contradict the title and description | Critical | [Google: conflicting values](https://support.google.com/merchants/answer/13693497) |
| A3 | Values in Ukrainian ("Рожевий", not "Pink"), numbers with units | Major | [State Consumer Service: language](https://dpss.gov.ua/news/znai-svoi-prava-obsluhovuvannia-ukrainskoiu-movoiu-pravo-kozhnoho-spozhyvacha) |
| A4 | One parameter per field, no "Part type: Parts" or merged "Additional features" | Major | LoadUp standard: otherwise the filter does not work |
| P1 | Main photo on a light background, product recognisable at a glance | Critical | [Rozetka photo rules (Forbes Ukraine)](https://forbes.ua/ru/company/biznes-u-stili-chechotkina-yak-prodavati-na-naybilshomu-ukrainskomu-marketpleysi-rozetka-13052021-1474) |
| P2 | Every photo at least 500×500 px | Major | [Google: image requirements](https://support.google.com/merchants/answer/6324350) |
| P3 | No watermarks, promo text or store logo on the main photo | Major | [Google: image requirements](https://support.google.com/merchants/answer/6324350) |
| P4 | Photos match the variant: colour, model | Critical | LoadUp standard |
| P5 | At least 4 angles: overall, side/back, detail, in use or to scale | Minor | LoadUp standard |
| P6 | Every photo has alt text that describes the product | Minor | [WCAG 1.1.1 Non-text content](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content) |

*Not scored, recommendations only: "Buy" button on the first mobile screen, title up to 3 lines on mobile, unique alt per photo, manufacturer video, description of 150–350 words. Structured data (Product markup) is checked once for the whole site template, not per card.*

### 3.2 Headline numbers

| Metric | Value |
| --- | --- |
| Checks performed | 228 (6 cards × 25 + 3 building sets × 26) |
| Failed checks | **88** (38.6%) |
| Average compliance | **61.4%** (target: 90%) |
| Errors per card | **9.8** |
| Cards with at least one Critical error | **6 of 9** |
| Failures by severity | Critical 15 · Major 55 · Minor 18 |
| Creation time | 25 min on the site (text and card fields) + 7 min in 1C per card; photos +10–20 min |

### 3.3 Results per card

| Card | Template | Points | Failed | Critical | Compliance |
| --- | --- | ---: | ---: | ---: | ---: |
| GameSir X5 Lite | New | 25 | 6 | 0 | 76.0% |
| Honcam A3705 | New | 25 | 6 | 0 | 76.0% |
| Mould King 18001 | New | 26 | 8 | 1 | 69.2% |
| Mineworld "Creeper Mine" | New | 26 | 8 | 5 | 69.2% |
| GravaStar Mercury M1 Pro | Free-form | 25 | 9 | 0 | 64.0% |
| Attack Shark X3 | New | 25 | 9 | 1 | 64.0% |
| JS Toys "Flowers in a dome" | Old | 26 | 13 | 3 | 50.0% |
| 4-in-1 laptop sleeve | Old | 25 | 14 | 3 | 44.0% |
| Gojo Satoru night lamp | Old | 25 | 15 | 2 | 40.0% |

Cards on the old template average 14.0 errors, against 7.4 on the new one.

### 3.4 Failures by block

| Block | Failed / checked | Fail rate |
| --- | ---: | ---: |
| Identifiers | 5 / 9 | 56% |
| Attributes | 19 / 36 | 53% |
| Description | 28 / 57 | 49% |
| Title | 16 / 45 | 36% |
| Photos | 14 / 54 | 26% |
| SEO | 6 / 27 | 22% |

### 3.5 Most frequent failures

| Code | Check | Severity | Cards |
| --- | --- | --- | ---: |
| D4 | No manufacturer/brand or warranty period | Major | 9 / 9 |
| A1 | Mandatory subcategory attributes missing | Major | 9 / 9 |
| P3 | Watermark or store logo on the main photo | Major | 7 / 9 |
| D3 | No specifications or package contents | Major | 6 / 9 |
| T1 | Title does not follow the formula | Major | 5 / 9 |
| I1 | No GTIN, or no brand + MPN | Major | 5 / 9 |
| T5 | Spelling, brand case, numerals | Minor | 5 / 9 |

### 3.6 Critical errors found

| Card | Code | What is wrong |
| --- | --- | --- |
| Mineworld "Creeper Mine" | T2, D1, D2, P4 | Photos, alt text and FAQ belong to another brand and model ("My World", LB313 with 451 pieces) |
| Mineworld "Creeper Mine" | D5 | Age 6–12 is given, but there is no small-parts warning |
| JS Toys "Flowers in a dome" | T2, D1 | Model P1172 in the title, P1170 in the URL and description |
| JS Toys "Flowers in a dome" | D5 | No age limit and no small-parts warning |
| Mould King 18001 | D5 | "From 8 years" is given, but there is no small-parts warning |
| Gojo Satoru night lamp | T2, A2 | No brand or SKU; title says "USB 6 V", attributes say "battery" and "mains" |
| 4-in-1 laptop sleeve | T2, D1, A2 | No brand or SKU; title says 16", attributes say 14", 15"–16"; description says ABS plastic, attributes say TPU |
| Attack Shark X3 | P4 | Card for the white variant, but 5 of 6 photos show the black mouse |

These are the errors a buyer acts on: a wrong model, a wrong power supply, a wrong laptop size or a missing safety warning leads to returns, complaints or a regulatory risk.

### 3.7 Data

- [`data/as-is-audit-cards.csv`](data/as-is-audit-cards.csv): one row per card (points, failures by severity, compliance, photo count, description length, mobile layout)
- [`data/as-is-audit-checks.csv`](data/as-is-audit-checks.csv): one row per check per card (228 rows)

## 4. To-Be with Claude (Part 2)

**Result:** in chat mode a card takes **17–25 min instead of 32**, text checklist compliance rose from **58% to 97.5%**, and Critical errors fell from **13 to 0**. A person still makes every publishing decision.

![To-Be dashboard](docs/to-be-dashboard.png)

*Open [`docs/to-be-dashboard.html`](docs/to-be-dashboard.html) for the interactive version.*

### 4.1 Terms: pilots and runs

| Term | What it is | Cards |
| --- | --- | --- |
| **Pilot 1** | The 9 existing cards from the As-Is audit, written again with the To-Be flow, so the comparison is fair | 9 |
| **Run 1** | First pass of Pilot 1, before the business rules: 31 questions for a person | 9 |
| **Run 2** | Second pass of Pilot 1 with the optimization: Claude closes most questions itself by agreed business rules. 6 questions left, 3 cards stopped at step 0 | 9 |
| **Pilot 2** | 2 new cards written with the final prompts and checked by the owner: no errors | 2 |

### 4.2 To-Be process

![To-Be BPMN](docs/to-be/img/to-be-bpmn.png)

1. **Intake.** The purchaser adds brand, model, variant, exact supplier link, category and price. The storekeeper receives the product in 1C as before.
2. **Step 0, before any text.** Claude checks that the link works, that brand and model match, and the franchise status in the registry. A failed check returns the card to purchasing or the store owner.
3. **Prompt 1** writes the card from facts only, by source level (packaging, manufacturer, supplier). It closes routine questions by business rules and runs a 26-point self-check. The description follows a fixed structure: intro, 4–5 feature blocks with photos, who it is for, with SEO keys.
4. **Photos, in parallel.** The content manager retouches photos by hand against P1–P5. AI retouching is not piloted; it is in next improvements.
5. **Prompt 2** runs in a separate chat with its own skill set. It re-checks key facts against the manufacturer page, the supplier page and 2–3 competitor sites, then checks 21 text points, description structure (ST1–ST4) and SEO keys (K1–K4).
6. **Publishing.** The content manager copies the card to Horoshop. Every 5th card gets a full spot check by the warehouse manager. A card is published only with no Critical or Major errors and photos that pass P1–P5.

### 4.3 Time per card

| | As-Is | To-Be, chat mode now | To-Be, with API import |
| --- | --- | --- | --- |
| Text and card fields | 25 min on the site | Claude + check 0–5 min + transfer 5–8 min | Claude + check 0–5 min |
| 1C | 7 min | 7 min | 7 min |
| **Total** | **32 min** | **17–25 min** | **10–15 min** |
| Photos (separate line) | +10–20 min by hand | +10–20 min by hand | AI retouching (next improvement) |

### 4.4 Error catalog

The 26-point checklist grew to **34 codes**: 8 new codes check description structure (ST1–ST4) and SEO keys (K1–K4). The full catalog with severity is on the To-Be dashboard.

### 4.5 Cost

Estimate: Claude API about $0.3–0.5 per card (prompts 1–2 with web search), photo processing about $0.60 per card (Photoroom API). **Under $1.2 per card.**

### 4.6 Pilot limitations

- Times are estimates: As-Is by the owner, To-Be from the pilot. A 30-card timed test will confirm them.
- Small sample: 9 + 2 cards. Zero Critical errors in 30 cards would put the true rate below 10% with 95% confidence.
- The same model writes and checks. Prompt 2 runs in a separate chat with independent fact sources, and a person spot-checks every 5th card.
- Photos were not part of the pilot; they stay manual.
- Views are not measured: they need the cards live on the site.

### 4.7 Next improvements

1. **Test and measurement.** 30 new cards, timed per stage; the warehouse manager checks every card during the test.
2. **AI photo retouching** instead of manual work by the content manager.
3. **Web app and API import.** The card goes to Horoshop as JSON through `catalog/import`, as a hidden product: 17–25 → 10–15 min. Needs a paid tariff and field mapping from 2–3 exported products.
4. **1C import** instead of 7 min of manual entry.
5. **Google Shopping** free listings, which give a real views metric.

![Card import via API](docs/to-be/img/api-import-bpmn.png)

### 4.8 Documents and data

| File | What it holds |
| --- | --- |
| [`docs/to-be/to-be-process.md`](docs/to-be/to-be-process.md) | To-Be logic: process, sources, step 0, franchise registry, Claude Project setup, next improvements |
| [`docs/to-be/prompts.md`](docs/to-be/prompts.md) | Project instructions, prompt 1 and prompt 2, full texts |
| [`docs/to-be/pilot-1-existing-cards.md`](docs/to-be/pilot-1-existing-cards.md) | Pilot 1: 9 existing cards, Run 1 and Run 2 |
| [`docs/to-be/pilot-2-new-cards.md`](docs/to-be/pilot-2-new-cards.md) | Pilot 2: 2 new cards checked by a person, final texts |
| [`docs/to-be-dashboard.html`](docs/to-be-dashboard.html) | To-Be results dashboard |
| [`data/to-be-results.csv`](data/to-be-results.csv) | To-Be results per card |

---
*All product data comes from publicly available pages of loadup.com.ua (As-Is audit of December 18, 2026; To-Be pilots of December 22–23, 2026). No NDA applies to this work. Card texts are in Ukrainian, as published on the site.*
