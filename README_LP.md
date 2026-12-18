# Product card creation at LoadUp: As-Is analysis

**Goal:** Create product cards faster and with fewer errors. Claude generates and validates the text, and a person makes the final decision.

> **Note:** This page is Part 1 of 2: the As-Is analysis. Part 2 covers the To-Be process with Claude. It's in pilot now and will be added to this repository.

| Item | Details |
| --- | --- |
| *Type* | Business analysis case study in e-commerce content operations |
| *Store* | [LoadUp](https://loadup.com.ua), an online store in Ukraine that sells electronics, accessories, and gaming products |
| *Scope* | 9 live product cards in the Pop culture and gaming category |
| *My role* | Author of this study. Previously a project manager and business analyst at LoadUp |
| *Data* | Public product pages, desktop and mobile, audited on December 18, 2026 |
| *Tools* | Claude for analysis, the audit, and To-Be prompts; BPMN for process models; a dashboard for baseline KPIs |

## 1. Problem

Creating a single product card at LoadUp takes **25 minutes on the site** (text, photos and video) plus **7 minutes in 1C** (the ERP). The work passes through four roles. Even so, the published cards are inconsistent and contain factual errors: brand and model don't match, descriptions are copied from other products, and attributes contradict the title.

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
| Creation time | 25 min on the site + 7 min in 1C per card |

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

## 4. What comes next (Part 2)

The To-Be process is being piloted on the same 9 products:

- The same 26-point checklist (section 3.1) is the acceptance standard for every new card.
- The category manager adds the exact supplier link, variant, category, price and warranty period to the listing queue. Without an exact link the process stops.
- **Prompt 1** builds the card from facts only. Packaging photos and the manufacturer's site take priority over the supplier page (AliExpress or Alibaba). It stops on conflicting data instead of guessing, writes alt text for every photo and runs a self-check against all 26 points.
- **Prompt 2** runs in a new chat and validates the **21 text points**. It returns a verdict, error codes and questions; an error needs a quote from the card, otherwise it is a doubt for a person to decide. Claude also compares brand and model with the supplier data.
- A person checks the final photo gallery against **P1–P5**. A card is published only when prompt 2 finds no Critical or Major errors and the photos pass.
- Time and error rate will be measured against the baseline above.

---
*All product data comes from publicly available pages of loadup.com.ua as of December 18, 2026. No NDA applies to this work.*
