# To-Be: creating LoadUp product cards with Claude

Dec 23, 2026

Claude collects facts from primary sources, writes the card to the standard and checks it against the 26-point checklist itself. People own photos, data conflicts and final approval.

## To-Be process

Three sequential reviews (content → warehouse → SEO) become one automatic check by Claude and one final approval. In the pilot, photos and video stay with the content manager; their automation is in Next improvements.

![To-Be BPMN: a card reaches the site only through step 0, prompt 2 and the photo check](img/to-be-bpmn.png)

*To-Be BPMN · 4 lanes, 3 gates*

Purchasing · purchaser, store owner · Storekeeper · warehouse manager, 1C · Claude · step 0, prompts 1 and 2 · Content manager · text and photos\
Step 0\
New product\
Intake row · brand, model, · variant, link, · category, price\
Product in stock\
Receipt in 1C · scans the barcode\
Barcode in 1C\
Link works?\
Brand and model · match?\
Franchise · status?\
Return · fix the link · or the supplier\
Store owner · adds franchise status · to the registry\
do not sell\
Prompt 1 · facts by source · level, auto-close · questions, card, · 26-point self-check\
Photos, manual · content manager · retouches, P1–P5\
Open · questions?\
Answers · text questions; · business: purchasing\
Prompt 2, own chat · fact check, 21 points · + structure, SEO keys\
Critical · or Major?\
Copy to Horoshop · chat mode now; · API import later\
Every 5th · card?\
Spot check · warehouse manager, · full checklist\
Approval · photos P1–P5, · publishing · on site and in 1C\
Card published\
yes\
no\
no · yes · no · yes or partly\* · not in registry · after decision · resubmit · status allows · yes · no · yes · no\
\* Partial match: generation continues, and Claude shows the discrepancy. Dashed box: step 0.\
Photos stay manual; AI retouching is in Next improvements.

Step 0 stops the wrong product before generation, prompt 2 returns any card with Critical or Major errors, and the content manager approves photos separately. Errors found after publishing come back with their checklist code (step 9 in the table).

| # | Who | What they do | Input | Output |
| --- | --- | --- | --- | --- |
| 1 | Purchasing owner (category manager or warehouse; the department is set in settings) | Adds the product to the intake list: brand, model, variant, the required supplier page link copied after the variant is selected, category and price | New product | Row in the intake list |
| 2 | Storekeeper | Scans the barcode into 1C at goods receipt | Product in the warehouse | Barcode in 1C, or “none” |
| 3 | Claude | Step 0: checks the link, matches brand and model, checks the franchise against the registry | Intake row, 1C data, franchise registry | Card goes on, or returns to the purchasing owner |
| 4 | Content manager + Claude | Runs prompt 1: Claude collects facts from sources by level, closes approved questions itself and writes the card | Intake row, manufacturer product page, brand site, supplier page, 2–3 competitor sites, store settings | Fact table with source log, questions, card with alt texts, self-check on 26 points |
| 5 | Content manager; business questions go to the purchasing owner | Answers questions that are not on the auto-close list | Question list | Confirmed facts |
| 6 | Content manager | In parallel with 4–5: retouching, branding extra photos, infographics, video | Supplier photos | Final gallery passing P1–P5 |
| 7 | Claude | Prompt 2 in a new chat: checks 21 text points plus description structure and SEO keys, returns a verdict, error codes and questions | Card with alt texts, fact table | Verdict and error codes |
| 8 | Content manager | Answers questions, checks the final gallery against P1–P5, fixes, approves, publishes on the site and enters the product in 1C | Prompt 2 verdict with no Critical or Major errors, photos pass P1–P5 | Published card |
| 9 | Anyone who finds an error | Logs a return with the checklist code (for example D1) | Error after publishing | Error statistics |

What changes for each role:

- **Purchasing owner** — a category manager, the warehouse, or one person doing both; the department is set in settings. Does not write descriptions. Required fields: model, variant and the exact supplier page link. Receives business questions: packaging, supplier change, delisted listing, returns from step 0.
- **Warehouse** no longer reviews drafts: the storekeeper scans the barcode at goods receipt in 1C (checklist item I1).
- **SEO** no longer reviews every card: SEO rules are built into the checklist, and SEO spot-checks once a week.
- **Content manager** becomes an editor who reviews and approves instead of writing from scratch, and answers only questions that are not on the auto-close list.

## Sources for the description

Claude does not write from memory or rewrite the partner’s text. It first collects facts into a “fact — value — source” table and writes the card only from that table, so every number in the description can be traced.

| Level | Source | What we take from it | Provided by |
| --- | --- | --- | --- |
| 1 | Product page on the manufacturer’s site | Reference values: specs, age, warnings, base-model contents | Claude searches by brand and model |
| 2 | Official brand site | What the product page lacks: manufacturer warranty, compatibility, manuals | Claude |
| 3 | Competitor sites: Rozetka, Prom, Allo (2–3 pages) | Only to cross-check values and attribute and category names; text is never copied | Claude during generation |
| — | Supplier page (Alibaba, AliExpress) | Exactly what we buy: variant, colour, lot contents, packaging; other facts only when levels 1–2 have none | Purchasing owner (required link) |
| — | 1C and store settings | Barcode, LoadUp SKU, store warranty | Storekeeper (scan at goods receipt), settings owner |
| — | Best LoadUp cards | Style and structure only | Project knowledge files |

**Source rule.** A fact from a higher level wins over a lower one; Claude logs the discrepancy in the source log without asking a question. Variant, colour and lot contents come from the supplier page, because we sell exactly what we bought. Level 3 is never the only source for Critical items (brand, model, age, warnings, electrical specs): if only competitors have such a fact, it becomes a question for a person. Marketplace sellers often copy each other: on Rozetka the Mould King 18001 set is sold with 409 pieces, while the manufacturer lists 394.

**Source log.** Every fact in the fact table links to the page it came from, so a person sees where each value came from without asking.

### Questions Claude closes on its own

Claude closes a question itself only when the question type is on this list and has a current business rule. If the rule has changed or is missing, the question goes to a person.

| Question type | Rule | Approved |
| --- | --- | --- |
| Warranty (D4) | Store warranty from settings: currently 1 month | Dec 21, 2026 |
| Barcode (I1) | GTIN from 1C; if none, brand and model; for unbranded products, the LoadUp SKU | Dec 22, 2026 |
| Conflicting facts | By source level; level 3 decides only if 2–3 sellers on different marketplaces agree and the item is not Critical | Dec 21, 2026 |
| Building-set warning (D5) | Standard small-parts warning: every set has small parts | Dec 21, 2026 |
| Variant and colour | From the supplier link (selected variant) | Dec 21, 2026 |
| Unverified claims (“waterproof”, “original”) | Not written | Dec 21, 2026 |

People still decide: brand or model mismatch, franchise not in the registry, business questions (packaging, supplier change), and facts that no source has.

### Step 0: check before generation

1. **Link.** The page opens, the product is in stock, a variant is selected. If not, the card returns to the purchasing owner.
2. **Brand and model.** Claude compares the supplier’s product with LoadUp data: 1C name, brand, model, product type, photos.
   - Match — generation continues.
   - Partial match (different model, same type) — generation continues, and Claude shows the discrepancy to a person.
   - No match — stop; the card returns to the purchasing owner.
3. **Franchise.** Claude checks the product against the franchise registry. Status “Do not sell”, or the franchise is not in the registry — stop, question for the owner.

### Franchise registry

The risk comes from the product itself, a third-party character or a copy of a set, not just the name on the card. In Ukraine, LEGO sued an online store for about UAH 1.28 million for selling copies of its sets and showing photos of LEGO packaging on its site ([source](https://yankiv.ua/wiki/zahyst-biznesu/vidpovidalnist-za-prodazh-pidrobok-pozov-lego/)). That is why the owner decides the franchise status together with a lawyer, and Claude only applies it.

| Status | What Claude does |
| --- | --- |
| Licensed (supplier confirmation on file) | Full card; the franchise name may be used |
| Style only (a genre without a specific character) | Card without franchise or character names in the title, URL, meta tags and alt |
| Do not sell (copy of a character or set without a licence) | Stops generation at step 0 |

For every status: no franchise logos and no photos of third-party packaging. Without a licence the franchise name is not used; the only exception is a registry decision with the approver’s name and date. Stating purpose (“gamepad for iPhone”, “compatible with Nintendo Switch”) is not a franchise name and may be used. LoadUp currently has no licensed products. First registry decision: Apple Watch shell cases in the style of iPod and tinyPod — “Style only”, approved by the owner on Dec 22, 2026. The names iPod and tinyPod are used to explain how the product works (“in the style of iPod”, “works like tinyPod”), with no logos and no claim that it is an original product; “for Apple Watch” is stated as compatibility.

## Claude Project setup

One Claude project for the whole content team: “LoadUp — product cards”. The instructions below go into the project instructions field, and the files go into project knowledge. Prompts are written in English; every card Claude produces is in Ukrainian, because it is published on a Ukrainian site.

**Knowledge files:**

1. Product card quality checklist (26 coded points), from “Product card quality checklist — LoadUp”.
2. Required attributes by subcategory.
3. Description template.
4. LoadUp category tree with filter names, exported from the admin panel.
5. 3–5 best LoadUp cards as style examples (currently Mould King 18001, Attack Shark X3, GameSir X5 Lite).
6. 1C fields: the table in the 1C section below.
7. Store settings: warranty (currently 1 month) and the purchasing owner’s department.
8. List of questions Claude closes on its own, with approval dates.
9. Franchise registry with statuses, approver name and date.

The project instructions, prompt 1 and prompt 2 are kept in one place: [LoadUp product cards: Claude prompts](prompts.md). Change them only there, so the team always works from one version.

## Prompts

- **Prompt 1, card creation.** A new chat in the Claude Project. Step 0 (link, brand and model, franchise), fact table, auto-close, the card with the description structure and SEO keys, self-check on 26 points.
- **Prompt 2, independent review.** A separate chat with its own skill set (checklist, store settings, franchise registry). It does not trust prompt 1’s fact table: it re-checks key facts against the manufacturer page, the supplier page and 2–3 competitor sites, then checks the 21 text points, description structure (ST1–ST4) and SEO keys (K1–K4). Photos P1–P5 are checked by a person.

Full texts: [LoadUp product cards: Claude prompts](prompts.md).

A person always makes the publishing decision. Claude’s report is a check, not a permission. A card is published only when prompt 2 finds no Critical or Major errors and the final gallery passes P1–P5. Spot check: every 5th card is also checked in full by a person, the warehouse manager, who runs the warehouse and has the authority to approve product descriptions. Errors found go into the error register and back into the prompts.

## Terminology: pilots and runs

| Term | What it is | Cards | What it shows |
| --- | --- | --- | --- |
| Pilot 1 | The 9 existing LoadUp cards from the As-Is audit, written again with the To-Be flow | 9 | A fair comparison: same products, same checklist |
| Run 1 | The first pass of Pilot 1, before the business rules | 9 | 31 questions for a person, no card ready without them |
| Run 2 | The second pass of Pilot 1, with the optimization: Claude closes most questions itself by the agreed business rules | 9 | 6 questions left, 3 cards stopped at step 0 |
| Pilot 2 | 2 new cards written with the final prompts and checked by a person (the owner) | 2 | No errors; the feedback set the final description structure and SEO keys |

## Pilots: 9 existing cards and 2 new cards

Pilot 1 runs the same 9 cards from the As-Is audit through the new process, so the comparison is fair: the same products, the same checklist. Pilot 2 writes 2 new cards with the final prompts, and a person checks them against the checklist. Results are on the To-Be dashboard.

| KPI | As-Is | How the pilot measures it |
| --- | --- | --- |
| Creation time | 25 min site + 7 min 1C | Owner's estimate per stage in the pilot; the 30-card timed test will measure it. Photos are a separate line |
| Correctness | 61.4% compliance, 6 of 9 cards with a Critical error (audit of Dec 18, 26 points) | The same 26 points on the new cards: prompt 2 (text) + photo check P1–P5; % of cards with a Critical error |
| Findability | Proxy: passed SEO and attribute points, 60.3% | The same after the pilot; real views only after rollout |

**Pilot steps:**

1. Re-score the As-Is audit with the new checklist — done Dec 18: 26 points, 228 checks, results on the As-Is dashboard.
2. Set up the Claude Project and upload the knowledge files.
3. Run the 9 cards through prompts 1 and 2 twice: Run 1, then Run 2 with the business rules — done Dec 22–23.
4. Compare the before and after audits on the To-Be dashboard — done; real times come from the 30-card test.

**Pilot limitations.** Packaging photos may be missing for products that are already published. Claude then works from the manufacturer and partner sites, and I1 and D5 may stay “no data”. The case study must state this openly.

## Next improvements

Pilots 1 and 2 validated the text part. Five steps follow: each builds on the previous one, and the effect of each is measured separately.

| Step | What we do | What it gives | Depends on |
| --- | --- | --- | --- |
| 1. Test and measurement | Logic and prompts approved. Next: a 30-card timed test, spot check of every 5th card by the warehouse manager, monthly review of reference lists | Real time and error KPIs instead of estimates | — |
| 2. AI photo retouching | Claude picks photos from open sources; an AI retouching service processes them in batches | Photos without a content manager | 1 |
| 3. Web app and API import | Input screens that follow the To-Be flow; the finished card goes to Horoshop as JSON through the API, for new cards and automatic updates | No manual transfer to the admin: 17–25 → 10–15 min per card | 1, 2 |
| 4. 1C | 1C fields by import instead of manual entry | Less than 7 min of manual entry per card | 3 |
| 5. Google Shopping | Free listings for cards with a GTIN | A real views metric | GTIN in cards |

### 1. Test and measurement

The control check is done. The owner approved the error-check logic, content creation and prompts 1–2 on Dec 23, 2026. Production testing comes later, with this measurement:

- **Time per card.** As-Is: 25 min on the site (text and card fields in Horoshop) + 7 min in 1C = 32 min, the owner’s estimate, without photos. To-Be in chat mode now: 17–25 min including 1C (about 7 min): generation, the manager’s check when Claude raises a question, and manual transfer to the Horoshop admin (5–8 min). With API import (step 3): 10–15 min, because the manual transfer goes away. Photos are a separate line in both: As-Is takes another 10–20 min by hand, depending on how many photos and how complex; To-Be moves them to AI retouching (step 2).
- **Test before the API.** 30 new cards, about 10 in each of 3 categories, mixing branded, unbranded, toys and franchise products. Every stage is timed: step 0, generation, check, transfer to the site, 1C. During the test the warehouse manager checks every card in full, not 1 in 5. Success: median time 25 min or less including 1C, 0 Critical errors in published cards, checklist compliance 90% or higher. Why 30: if none of 30 cards has a Critical error, the true rate is below 10% with 95% confidence (rule of three: 3 / 30); below 5% needs 60 cards.
- **Cost per card (estimate).** Claude API about $0.3–0.5 (prompts 1–2 with web search), photo processing about $0.60 (6 photos via Photoroom API): under $1.2 per card in total.
- **Upkeep.** The owner reviews the auto-close list and the franchise registry every month.

### 2. AI photo retouching instead of a content manager

The goal is to remove manual retouching. Photos come from open sources, an AI service processes them in batches, and a person only confirms P4: the photo matches the product we sell.

1. **Collect.** Claude gathers photos by model: supplier page, manufacturer site, image search by brand and model. It records the source of every photo.
2. **Select.** Claude checks photos against P1–P5 and rule 3.5.1: variant, angle, size, text. It assigns photos to main, gallery and description blocks.
3. **Retouch.** The service removes backgrounds, text, watermarks and supplier logos, fixes the size and converts to WebP.
4. **Confirm.** The category manager sees the result next to the original and confirms P4.

**Source limits.** Photos found by search may be protected by copyright, so we never take photos from other stores or photographers. We use manufacturer and supplier photos provided for selling the product; if there are none, we shoot our own. The source of every photo goes into the source log.

| Task | Tool | Cost (December 2026) |
| --- | --- | --- |
| Background, size, WebP, logo on extra photos, product page video | [Photoroom](https://www.photoroom.com/pricing) Max | $20.99/month billed annually |
| The same, automatically via API | [Photoroom API](https://www.photoroom.com/api/pricing) Plus | $0.10 per photo (≈ $0.60 per card with 6 photos) |
| Infographics from the spec table on one template | [Canva](https://www.canva.com/help/bulk-create/) Pro, Bulk Create | $144/year |
| Poor supplier photos: upscaling, colour, shadows | [Claid.ai](https://claid.ai/pricing), only if needed | $15–$49/month for 500–2,000 credits |

Prices in USD excluding tax; check current plans before deciding.

### 3. Web app and API import

A standalone web app replaces the two Claude chats. The category manager goes through the same steps as in the To-Be flow and gets a finished card at the end.

1. **Input.** Fields: supplier link, variant, category, price, barcode or LoadUp SKU from 1C, SEO keys (optional).
2. **Step 0.** The app shows the result of three checks: link, brand and model, franchise. If there is a stop, a “Return to purchasing owner” button.
3. **Questions.** Only those left after auto-close, with answer options.
4. **Photos.** Retouched result next to the original, P4 confirmation.
5. **Card.** A preview as on the site and the 26-point self-check result. Publishing is allowed only with no Critical or Major errors.
6. **Export.** “Copy JSON”, “Send to site”, “CSV for 1C”.

**Output format: JSON.** The site runs on Horoshop, whose [catalog/import](https://horoshop.atlassian.net/wiki/x/u4Eh3) function accepts a list of products in JSON and authenticates with a token. So:

- Claude returns the card in a fixed JSON schema (structured outputs in the Claude API), not free text. The app validates the JSON against the schema before sending.
- The schema has two layers: the full card (facts, sources, self-check) for the archive, and a field mapping to the catalog/import format for the site.
- The product enters the site hidden. A person makes it visible after review.
- Claude API, Photoroom and Horoshop keys are stored on the server, not in the browser.
- The franchise registry, auto-close list and store settings become reference lists in the app’s admin panel.
- Dependency: the field mapping is confirmed against the store’s own data before development. An API user with limited rights is created, 2–3 live products are exported with catalog/export to see the real field names, characteristic IDs and language versions, and one product is test-imported as hidden.

**API import.** Claude returns the card in the JSON schema; the server validates it and regenerates an invalid one. After “Send”, the server maps the fields to the catalog/import format, gets a token and creates the product as hidden. The server logs an import error and shows it in the app; a successful import archives the JSON together with the product ID. A person publishes the product in the Horoshop admin.

![Card import via API: a card reaches the site only as validated JSON, and only as a hidden product](img/api-import-bpmn.png)

*Card import via API · 4 lanes, 2 decisions*

Category manager\
Web app (server)\
Claude API\
Horoshop API\
Enters input data in the app screens\
Request to Claude API with prompts 1 and 2\
Returns the card in the JSON schema\
Validate JSON against the schema\
Valid?\
no: regenerate\
yes\
Reviews the card, clicks Send\
Map fields to catalog/import\
Authenticate auth → token\
catalog/import: product hidden\
fix and send again\
Success?\
no\
Log the error, show it in the UI\
yes\
Archive: card JSON and product ID\
Opens the product in admin, publishes

An interim option before the app is to chain the same steps in n8n: new row in the intake list → Claude API → Photoroom API → draft on the site.

### 4. 1C

Claude outputs the 1C fields as a separate CSV block, so they can be imported or copied instead of typed by hand. Measurement will show how much of the 7 minutes per card this saves.

Confirmed fields are category, subcategory and price. The rest are standard fields of a product item card in 1C and BAS trade configurations. There is no access to LoadUp’s 1C now, so they must be confirmed with whoever runs the accounting.

| Field | Status | Where it comes from | Who fills it in |
| --- | --- | --- | --- |
| Category | Confirmed | LoadUp category tree | Claude, from the category manager’s data |
| Subcategory | Confirmed | LoadUp category tree | Claude, from the category manager’s data |
| Price | Confirmed | Intake list | Category manager; Claude only carries it over, never invents it |
| Name | Standard | H1 title | Claude |
| Part number | Standard | Model or manufacturer part number | Claude from the manufacturer site; for unbranded products, the LoadUp SKU from 1C |
| Barcode (GTIN) | Standard | Scan at goods receipt | Storekeeper, in 1C at goods receipt |
| Manufacturer / trademark | Standard | Packaging, manufacturer site | Claude |
| Unit | Standard | Usually “pcs” | Claude, by default |
| Package weight and dimensions | Standard | Packaging, manufacturer site | Claude; for delivery, better weighed at the warehouse |
| Country of origin | Standard | Label | Claude, from packaging photos |
| Warranty term | Standard | Store settings (currently 1 month) | Claude |
| Supplier | Standard | Intake list | Category manager |
| VAT rate, customs code | Standard | Accounting | A person; Claude may suggest a code but does not approve it |

### 5. Google Shopping

Once cards have GTINs and accurate attributes, free listings in Google Shopping can be enabled. That gives a real views metric instead of the proxy.
