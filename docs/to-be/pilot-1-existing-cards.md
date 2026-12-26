# Pilot 1: 9 existing LoadUp cards in the To-Be flow

Dec 18, 2026

**Terms.** Pilot 1 = the 9 existing LoadUp cards from the As-Is audit, written again with the To-Be flow. It ran twice: Run 1, before the business rules, and Run 2, with the optimization in which Claude closes most questions itself by the agreed business rules. Pilot 2 = 2 new cards checked by a person; see [Pilot 2](pilot-2-new-cards.md). Final prompts: [LoadUp product cards: Claude prompts](prompts.md).

## Summary

On the 9 pilot products, the new cards have no proven errors, while the current LoadUp cards have 77 (8.6 per card on average), 13 of them Critical. Unknown data did not end up in the text: in Run 1 it turned into 31 questions for a person. Run 2 added the optimization: the AI solution closes most of them itself by the agreed business rules: 6 questions are left for a person, and 3 cards stopped at step 0 before generation. For 5 products the source was found by searching by external supplier source; for the other 4, Alibaba and AliExpress links were given by hand.

Both versions were checked against the same 21 text points of the checklist. As-Is for all 9 cards comes from the Dec 18 audit (As-Is dashboard): the same 21 text points, without photos P1–P5. Photos are assessed separately, in What the pilot showed. Card texts are in Ukrainian, as published on the site.

| Product | As-Is: errors | As-Is: Critical | To-Be: errors | To-Be: doubts | To-Be verdict |
| --- | --- | --- | --- | --- | --- |
| GameSir X5 Lite | 5 | 0 | 0 | 2 | Needs worker decision |
| Attack Shark X3 | 7 | 0 | 0 | 4 | Needs worker decision |
| Honcam HC-A3705 | 5 | 0 | 0 | 2 | Needs worker decision |
| Mould King 18001 | 7 | 1 (D5) | 0 | 2 | Needs worker decision |
| 3D night light, Gojo Satoru | 13 | 2 (T2, A2) | 0 | 4 | Needs worker decision |
| GravaStar Mercury M1 Pro | 8 | 0 | 0 | 4 | Needs worker decision |
| “Flowers in a dome” (sunflower) | 12 | 3 (T2, D1, D5) | 0 | 5 | Needs worker decision |
| “Creeper Mine” | 7 | 4 (T2, D1, D2, D5) | 0 | 5 | Needs worker decision |
| 4-in-1 laptop case | 13 | 3 (T2, D1, A2) | 0 | 3 | Needs worker decision |
| **Total** | **77** | **13** | **0** | **31** |  |

Creation time was not measured in the pilot: Claude generated the cards without a person, and that time cannot be compared with the content manager’s 25 minutes. It will be measured in a manual run with a timer.

## Run 2: the same 9 cards under the agreed rules (Dec 22, 2026)

Under the new rules, questions for people dropped from 31 to 6, and 3 of the 9 cards are ready to publish with no questions. Another 3 cards stopped at step 0 and went back to the purchasing owner or the store owner before generation, so they cost no content manager time.

| Card | Run 1: prompt 2 doubts | Run 2: result | Left for a person |
| --- | --- | --- | --- |
| GameSir X5 Lite | 2 (I1, D4) | Ready | — |
| Attack Shark X3 | 4 (I1, D3, D4, A1) | Ready: connection modes and box contents from the [manufacturer site](https://attackshark.com/products/attack-shark-x3-wireless-gaming-mouse-paw3395) | — |
| Honcam HC-A3705 | 2 (I1, D4) | Ready | — |
| Mould King 18001 | 2 (D5, D4) | 1 doubt | D5, age: the manufacturer site does not list this set, and other sources give 8+, 14+ and 18+. The item is Critical, so competitors cannot decide it |
| GravaStar Mercury M1 Pro | 4 (I1, D3, D4, A1) | 1 doubt | D3: box contents of the pink variant. Weight 88 g from the [manufacturer site](https://gravastar.com/products/mercury-m1-pro-battle-worn-edition-silver-mist) |
| 4-in-1 case | 3 (T2, D4, I1) | 1 doubt | T2: brand FT or FG. I1 closed with the LoadUp SKU |
| 3D night light, Gojo | 4 | Stopped at step 0 | The Jujutsu Kaisen franchise is not in the registry: owner’s decision |
| “Flowers in a dome” | 5 | Stopped at step 0 | Brand mismatch: JS Toys at LoadUp, Rixi at the supplier; back to purchasing |
| “Creeper Mine” | 5 | Stopped at step 0 | Listing delisted, Minecraft franchise not in the registry; back to purchasing |
| **Total** | **31** | **3 ready, 3 with one doubt, 3 stopped** | **6 questions** |

Closed automatically: D4 on all 9 cards (store warranty 1 month), I1 on 7 cards (brand and model, or the LoadUp SKU), GameSir colour (from the variant in the link), small-parts warning for building sets. The Mould King business question, “without a box or with a box”, goes to the purchasing owner, not the content manager.

**Copy edit.** In a separate pass I edited the texts of the 6 cards that reached prompt 2: evaluative words, unsourced claims, Ukrainian language norms. Fixed in the cards below:

- «баггі» → «багі» (buggy) per Ukrainian spelling rules (Mould King, all 6 places).
- Removed evaluative words and unsourced claims: “flagship sensor” (Attack Shark, GravaStar), “always charged” and “just like the original station” (Honcam), “for people working on a laptop on the go” (Attack Shark), “your hand gets less tired” (GravaStar).
- GameSir: “sticks do not drift” → “the sensors work without mechanical contact, so they do not wear out over time”.
- Facts corrected from manufacturer sites: GravaStar has 5 programmable buttons instead of 6 and weighs 88 g; Attack Shark connection modes “2.4 GHz, Bluetooth 5.2, USB-C” and box contents.

**Run 2 limitations.** International retailers were used as level 3, because these products are barely listed on Rozetka, Prom and Allo. Photos P1–P5 and time were not checked: that is a manual stage.

## What the pilot showed

**1. Errors turned into questions.** In As-Is, gaps were filled silently: someone else’s data was copied, “Pink” and «409 деталі» (a numeral agreement error) stayed. In To-Be, Claude writes “no data” and asks a person. Instead of 77 errors in the current cards, the new ones have 31 open questions, and each is visible before publishing, not after a customer complaint.

**2. Two gaps repeat on almost every card.** They concern the process, not the prompt:

- **Warranty.** LoadUp’s warranty term was not passed as input, and the supplier does not state it. Fix: add a Warranty field to the intake list.
- **Barcode (GTIN).** No AliExpress or Alibaba page has one. Fix: photograph the barcode label at the warehouse (To-Be step 2). Without this step, I1 cannot be closed.

**3. Supplier pages contradict themselves.** The prompt caught this and stopped where it should:

- Mould King 18001: age “18+” in the specs, “8 years old and above” on the infographic.
- 3D night light: 5 V in the description, 4.5 V and 3.7 V in the specs.
- GameSir X5 Lite: “iOS” in the title, but the description lists only iPhone 15/16 and iPad mini, that is, USB-C devices only.
- AliExpress machine-translates specs, for example “High-concerned chemical”. That is why the “facts only” rule is needed.

**4. The 394 vs 409 pieces discrepancy has a cause.** For Mould King 18001, the supplier page, title and infographic give 394 pieces, while third-party catalogues give 409. The current LoadUp card mixed both: 394 in the URL and 409 in the title. To-Be takes one source and shows the discrepancy.

**5. Supplier photos are not ready to publish.** Main photos of 6 of 9 products have a dark or scene background, text and logos (“Authorized Reseller”, “HIGH SPEED MOTOR”). They fail P1 and P3. Size is fine: 800–1800 px (P2). So retouching stays mandatory, and the tools in Next steps have a real effect.

**6. Third-party trademarks need a separate decision.** For the Jujutsu Kaisen night light and the Minecraft-style building sets, the prompt does not decide alone; it raises the licence question for a person.

**7. The process does not work without an exact link from the category manager.** Searching by name did not find exact listings for 4 of 9 products. Links given by hand found all 4, but one points to a delisted product. The supplier link must be a required field in step 1.

**8. LoadUp brand and model often differ from the supplier’s.** For “Flowers in a dome” (Rixi instead of JS Toys) and “Creeper Mine” (23015 instead of Mineworld AA8010), brand and model on the supplier page differ from the current card. Stock may have come from another supplier, so before publishing Claude matches the supplier’s brand and model with LoadUp data and shows every discrepancy to a person.

## Questions for the worker

Once these are answered, the cards can be published. The code in brackets is the checklist point waiting for a decision. Answers given so far are marked “A:”.

**All 9 cards**

- [ ] What warranty does LoadUp give on these products? (D4) A: 1 month
- [ ] Barcode from the label: photograph it at the warehouse (I1; for Mould King the supplier says “Barcode: No”). A: Solved by the new logic

**GameSir X5 Lite**

- [ ] Which colour do we sell: green (Wasabi), as on the supplier page, or another? This drives the title and photos (P4). A: Black

**Attack Shark X3**

- [ ] What is in the box? Contents are only on the description images, which were not read in the pilot (D3). A: Check competitor sites
- [ ] Confirm the connection modes: 2.4 GHz, Bluetooth and wired? The page only says “Tri-Mode” (A1). A: Find the info on competitor sites

**Mould King 18001**

- [ ] Age: 8+ (infographic) or 18+ (specs)? And does the packaging confirm the small-parts warning? (D5, Critical) A: Yes, has small parts, 3+ years
- [ ] The AliExpress variant is “no original box”. Do we sell it like that or order with a box? A: With a box
- [ ] The current LoadUp card says 409 pieces, the supplier says 394. Check against the manual in the box. A: 394 pcs

**3D night light, Gojo Satoru**

- [ ] Does the product have a Jujutsu Kaisen licence? If not, can we use the anime title and the character name? (T2) A: We have no licence
- [ ] Voltage: 5 V or 4.5 V? The current LoadUp card says 6 V (A2, Critical).
- [ ] Brand: PCLP-iLight, as in the supplier specs, or unbranded?
- [ ] Variant: 7 colours without remote or 16 colours with remote? The card is written for the variant without a remote.

**GravaStar Mercury M1 Pro**

- [ ] Mouse weight: from the box, or weigh it at the warehouse (A1).
- [ ] Shape: right-handed, as the supplier says, or symmetrical, as in the current card?
- [ ] What is in the box besides the mouse and the 4K receiver? (D3)
- [ ] Replace the main photo with a photo of the pink variant (P4).

**“Flowers in a dome” (sunflower)**

- [ ] Which brand and model are on the box: Rixi (2775–2796) or JS Toys P1170/P1172? (T2, Critical)
- [ ] Number of pieces and size: from the box or the manual (A1).
- [ ] Age and warning from the packaging (D5, Critical).
- [ ] Is there a light? If not, remove “with light” from the URL.
- [ ] Is the dome glass or acrylic?

**“Creeper Mine”**

- [ ] Brand and model from the box: 23015 or Mineworld AA8010? (T2, Critical)
- [ ] Number of pieces, age and light: from the box (A1, D5).
- [ ] Can we use “Creeper” and the pixel style without a licence? (T2)
- [ ] The supplier listing is delisted: where do we buy next?

**4-in-1 laptop case**

- [ ] Brand on the product: FT, FG or none? (T2)
- [ ] Is a USB Type-C cable included?
- [ ] Is the case really waterproof? Without confirmation, remove this from the current card.

## Card 1: GameSir X5 Lite

Source: [AliExpress, LevelMaxx Store](https://www.aliexpress.com/item/1005009706433425.html). Variant on the page: Green; LoadUp sells Black (owner’s decision), so the card is written for the black variant. Full text description, photos 1000×1000 px.

**Facts and conflicts:** weight 135.4 g, fits devices 105–213 mm, USB Type-C connector, no battery, 7 silicone pads included. The supplier title promises “iOS”, but the description narrows it to iPhone 15/16 and iPad mini, that is, USB-C devices. The card uses the narrower wording. The page has no body dimensions, so none went into the card.

| Field | Value |
| --- | --- |
| Title (H1) | Геймпад для смартфона GameSir X5 Lite (стіки з ефектом Холла, USB Type-C, чорний) |
| URL | heimpad-dlia-smartfona-gamesir-x5-lite-efekt-kholla-type-c-chornyi |
| Meta title | Геймпад для смартфона GameSir X5 Lite — LoadUp |
| Meta description | Геймпад GameSir X5 Lite зі стіками на ефекті Холла і роз'ємом USB Type-C для Android та iPhone 15/16. Вага 135,4 г, Turbo, наскрізне заряджання. |

```markdown
## Консольне керування на смартфоні з GameSir X5 Lite
GameSir X5 Lite — геймпад, який кріпиться до смартфона і підключається напряму через роз'єм USB Type-C, без Bluetooth. Підходить для Android-смартфонів та iPhone 15/16 довжиною 105–213 мм. Датчики Холла у стіках працюють без механічного контакту, тому не стираються з часом.
### Характеристики
- Підключення: дротове, вбудований роз'єм USB Type-C
- Сумісність: Android, iPhone 15/16, iPad mini; довжина пристрою 105–213 мм
- Стіки: на ефекті Холла
- Тригери, кнопки ABXY і хрестовина: мембранні
- Функція Turbo: так
- Акумулятор: немає, живлення від смартфона
- Вага: 135,4 г
### Особливості
#### Стіки без дрейфу
Датчики Холла зчитують положення стіка без механічного контакту, тому точність не знижується з часом. Керування — на 360°.
### Цікаво знати
Ефект Холла відкрив фізик Едвін Холл у 1879 році: якщо провідник зі струмом опиняється в магнітному полі, на ньому виникає напруга. У стіку стоїть маленький магніт, і датчик за цією напругою визначає, куди нахилено стік. Деталі не труться одна об одну, тому з часом не зношуються.
#### Гра без перерви на заряджання
Геймпад підтримує наскрізне заряджання: смартфон можна заряджати, не від'єднуючи геймпад.
#### Turbo і налаштування
Turbo призначається на кнопки A/B/X/Y/LB/RB/LT/RT. Кнопки й режими налаштовуються в застосунку GameSir або комбінаціями клавіш.
### Комплектація
- Геймпад GameSir X5 Lite — 1 шт.
- Силіконові накладки для різних смартфонів — 7 шт.
- Інструкція — 1 шт.
### Важливо
- Сумісні лише пристрої з роз'ємом USB Type-C.
- Геймпад не має акумулятора і живиться від смартфона.
### Виробник і гарантія
- Торговельна марка: GameSir
- Гарантія: 1 місяць
### Кому підійде
Тим, хто грає на смартфоні в шутери, гонки та хмарні сервіси й хоче точне керування без окремого пристрою, який треба заряджати.
```

**Attributes for filters:** Бренд — GameSir · Модель — X5 Lite · Колір — Чорний · Тип — Геймпад для смартфона · Сумісність — Android, iPhone 15/16, iPad mini · Довжина пристрою — 105–213 мм · Підключення — Дротове · Роз'єм — USB Type-C · Тип стіків — Ефект Холла · Тип тригерів — Мембранні · Живлення — Від смартфона · Вага — 135,4 г · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «GameSir X5 Lite — геймпад зі смартфоном, вид спереду» · «GameSir X5 Lite — кнопки, стіки і роз'єм Type-C» · «GameSir X5 Lite — сумісність зі смартфонами до 213 мм» · «GameSir X5 Lite — комбінації клавіш» · «GameSir X5 Lite — хмарні ігрові сервіси» · «GameSir X5 Lite — технічні характеристики»

**Self-check (26 points):** fixed T4: the English “Hall Effect” from the supplier title replaced with «з ефектом Холла». Needs worker decision: I1, D4, P1 (main photo on a dark background), P3 (“Authorized Reseller” text and a logo), P4 (the main photo must show the black variant we sell). Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: I1, D4.

## Card 2: Attack Shark X3

Source: [AliExpress](https://www.aliexpress.com/item/1005009015624063.html). The page defaults to Red; the card uses the White variant. The description is images only (15), not read in the pilot, so facts come from the title and specs. Photos 1500×1500 px.

**Facts and conflicts:** PixArt PAW3395 sensor, up to 26,000 DPI, 49 g, 5 buttons, up to 200 h battery life, symmetrical shape. In the specs, 49 g sits in the “Gross Weight” field, while the title gives it as the mouse weight, so confidence is low. The page describes connection modes only as “Tri-Mode”, with no list.

| Field | Value |
| --- | --- |
| Title (H1) | Бездротова ігрова мишка Attack Shark X3 (PAW3395, 26 000 DPI, 49 г, біла) |
| URL | bezdrotova-ihrova-myshka-attack-shark-x3-paw3395-bila |
| Meta title | Бездротова ігрова мишка Attack Shark X3 — LoadUp |
| Meta description | Бездротова мишка Attack Shark X3 вагою 49 г: сенсор PixArt PAW3395 до 26 000 DPI, три режими підключення, до 200 годин роботи, 5 програмованих кнопок. |

```markdown
## Легкість і точність з Attack Shark X3
Attack Shark X3 — бездротова ігрова мишка вагою 49 г із сенсором PixArt PAW3395. Підтримує три режими підключення і працює до 200 годин на одному заряді. Симетрична форма підходить для правої і лівої руки.
### Характеристики
- Сенсор: PixArt PAW3395
- Роздільна здатність: до 26 000 DPI
- Вага: 49 г
- Підключення: 2,4 ГГц, Bluetooth 5.2, дротове через USB-C
- Автономність: до 200 годин
- Програмовані кнопки: 5
- Живлення: вбудований акумулятор
### Особливості
#### Сенсор PixArt PAW3395
Сенсор дає до 26 000 DPI — точність для шутерів і швидких ігор.
#### Довга автономність
До 200 годин роботи від одного заряду (за даними виробника, залежить від режиму).
#### Для обох рук
Симетричний корпус зручний і правшам, і лівшам.
### Комплектація
- Миша — 1 шт.
- Приймач 2,4 ГГц (зберігається в корпусі) — 1 шт.
- Кабель USB-C, 1,6 м — 1 шт.
### Важливо
- Автономність залежить від режиму підключення і налаштувань.
### Виробник і гарантія
- Торговельна марка: Attack Shark
- Гарантія: 1 місяць
### Кому підійде
Геймерам, яким потрібна легка й точна мишка для шутерів.
```

**Attributes for filters:** Бренд — Attack Shark · Модель — X3 · Колір — Білий · Тип — Ігрова мишка · Сенсор — PixArt PAW3395 · Роздільна здатність — 26 000 DPI · Вага — 49 г · Підключення — Бездротове, дротове · Автономність — 200 год · Кількість кнопок — 5 · Живлення — Вбудований акумулятор · Форма — Симетрична · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «Attack Shark X3 — біла мишка, вид зверху» · «Attack Shark X3 — вага 49 г» · «Attack Shark X3 — перемикач режимів підключення» · «Attack Shark X3 — сенсор PAW3395» · «Attack Shark X3 — ніжки мишки» · «Attack Shark X3 — автономність»

**Self-check (26 points):** needs worker decision: I1, D3 (box contents), D4, A1 (exact connection modes), P1 and P3 (main photo on a gradient background with “X3” text and icons). Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: I1, D3, D4, A1. One of the weakest cards in the pilot, because the supplier description is images only. For such products, reading the description images is a required step.

## Card 3: Honcam HC-A3705

Source: [AliExpress](https://www.aliexpress.com/item/1005008557317874.html). Variant: White. Full text description; model HC-A3705 and brand HONCAM are in the specs. Photos 800×800 px.

**Facts and conflicts:** 2 slots for DualSense and DualSense Edge, USB Type-C input, recommended 5 V / 2 A adapter (not included), charging about 2 hours, LED indication (red: charging, blue: charged), power switch on the back. No conflicts. Ad phrases “Fastest Charge” and “replacement for Official PS5 charging dock” were not carried over.

| Field | Value |
| --- | --- |
| Title (H1) | Зарядна станція для геймпадів PS5 Honcam HC-A3705 (на 2 геймпади, USB Type-C, LED, біла) |
| URL | zariadna-stantsiia-dlia-heimpadiv-ps5-honcam-hc-a3705-bila |
| Meta title | Зарядна станція для геймпадів PS5 Honcam HC-A3705 — LoadUp |
| Meta description | Зарядна станція Honcam HC-A3705 заряджає два геймпади DualSense або DualSense Edge одночасно. LED-індикація заряду, вхід USB Type-C, вимикач живлення. |

```markdown
## Заряджання двох геймпадів PS5 з Honcam HC-A3705
Honcam HC-A3705 — станція, яка одночасно заряджає і зберігає два геймпади DualSense або DualSense Edge. Геймпад просто ставиться в гніздо, кабель не потрібен. За даними постачальника, повне заряджання займає близько 2 годин.
### Характеристики
- Сумісність: DualSense, DualSense Edge (PlayStation 5)
- Кількість місць: 2
- Вхід живлення: USB Type-C
- Рекомендований адаптер: 5 В / 2 А (не входить у комплект)
- Час заряджання: близько 2 годин
- Індикація: червоний — заряджається, синій — заряджено
- Вимикач живлення: так, на задній панелі
### Особливості
#### Заряджання без кабелів
Геймпади встановлюються в гнізда з мідними контактами.
#### Видно, коли заряджено
Світлодіодний індикатор змінює колір із червоного на синій, коли заряджання завершено.
#### Порядок на столі
Станція тримає обидва геймпади в одному місці, а вимикач на задній панелі дозволяє вимкнути її, коли вона не потрібна.
### Комплектація
- Зарядна станція — 1 шт.
- Кабель для живлення — 1 шт.
- Інструкція — 1 шт.
### Важливо
- Адаптер живлення в комплект не входить: використовуйте адаптер 5 В / 2 А або USB-порт консолі чи комп'ютера.
- Геймпади, консоль і адаптер не входять у комплект.
### Виробник і гарантія
- Торговельна марка: Honcam
- Гарантія: 1 місяць
### Кому підійде
Власникам PS5 з двома геймпадами, які хочуть заряджати їх без кабелів і тримати в одному місці.
```

**Attributes for filters:** Бренд — Honcam · Модель — HC-A3705 · Колір — Білий · Тип — Зарядна станція для геймпадів · Сумісні пристрої — DualSense, DualSense Edge · Платформа — PlayStation 5 · Кількість місць — 2 · Вхід живлення — USB Type-C · Вхідна напруга / струм — 5 В / 2 А · Час заряджання — 2 год · Індикація — Світлодіодна · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «Honcam HC-A3705 — станція з двома геймпадами PS5» · «Honcam HC-A3705 — кнопка вимкнення підсвітки» · «Honcam HC-A3705 — індикація заряджання» · «Honcam HC-A3705 — сумісність з DualSense Edge» · «Honcam HC-A3705 — контакти для заряджання» · «Honcam HC-A3705 — розміри станції»

**Self-check (26 points):** fixed T4 and D7: the supplier title has the typo “DualSence” and a truncated “HONCA”, and the English part of the title did not go into the card. Needs worker decision: I1, D4, P1 and P3 (main photo on a dark background with “Cool ambient lighting effect” text). Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: I1, D4.

## Card 4: Mould King 18001

Source: [AliExpress](https://www.aliexpress.com/item/1005013252162252.html). Variant: “18001s-394pcs, No Original Box”. The description is images only (12), and they were read. Photos 800×800 px.

**Facts and conflicts:** 394 pieces (title, specs and infographic agree), dimensions 32 × 21.5 × 15 cm, 2 high-speed motors, a servo, lithium battery, 2.4 GHz remote, smartphone control, speed up to 20–25 km/h (from the main photo).

- **Age conflict: stop at step 2.** Specs say “Recommend Age: 18+”, the infographic says “8 years old and above”. The card is finished with a placeholder for the worker’s decision.
- **Warning.** The supplier only says “Warning: No eat”. The small-parts wording is derived from it and needs confirmation from the packaging.
- **Lego trademark.** Specs say “Compatible with Lego”; the third-party trademark was not carried into the card.

| Field | Value |
| --- | --- |
| Title (H1) | Радіокерований конструктор Mould King 18001 «Пустельний багі» (394 деталі, пульт і застосунок) |
| URL | konstruktor-mould-king-18001-pustelnyi-bahhi-394-detali |
| Meta title | Радіокерований конструктор Mould King 18001 — LoadUp |
| Meta description | Конструктор Mould King 18001 «Пустельний багі»: 394 деталі, два швидкісні мотори, серводвигун, акумулятор. Керування з пульта 2,4 ГГц або зі смартфона. |

```markdown
## Збери і запусти: багі Mould King 18001
Mould King 18001 — конструктор радіокерованого позашляховика-багі з 394 деталей. Після складання модель їздить завдяки двом швидкісним моторам і серводвигуну рульового керування. Керувати можна з пульта 2,4 ГГц або зі смартфона через застосунок.
### Характеристики
- Кількість деталей: 394
- Розміри зібраної моделі: 32 × 21,5 × 15 см
- Мотори: 2 швидкісні + 1 серводвигун
- Живлення: літієвий акумулятор (входить у комплект)
- Керування: пульт 2,4 ГГц або застосунок
- Швидкість: до 20–25 км/год (за даними постачальника)
- Матеріал: ABS-пластик
### Особливості
#### Справжня їзда
Два швидкісні мотори і серводвигун перетворюють модель на радіокерований багі, а не на статичну фігуру.
#### Два способи керування
Керування з комплектного пульта 2,4 ГГц або зі смартфона.
### Комплектація
- Деталі конструктора — 394 шт.
- Швидкісний мотор — 2 шт.
- Серводвигун — 1 шт.
- Літієвий акумулятор — 1 шт.
- Пульт 2,4 ГГц — 1 шт.
### Важливо
- Вік: [рішення працівника — 8+, 14+ або 18+]. Містить дрібні деталі: не давати дітям до 3 років, не брати до рота.
- Товар у цьому варіанті постачається без оригінальної коробки.
### Виробник і гарантія
- Торговельна марка: Mould King
- Гарантія: 1 місяць
### Кому підійде
Тим, хто любить технічні конструктори й хоче, щоб зібрана модель їздила.
```

**Attributes for filters:** Бренд — Mould King · Модель — 18001 · Колір — Білий · Тип — Конструктор радіокерований · Кількість деталей — 394 · Вік — рішення працівника · Тема — Транспорт · Елементи живлення — Літієвий акумулятор · Розміри зібраної моделі — 32 × 21,5 × 15 см · Матеріал — ABS-пластик · GTIN — немає (за даними постачальника) · Країна походження — Китай

**Alt texts (3.7):** «Mould King 18001 — багі в русі» · «Mould King 18001 — мотори, акумулятор і пульт» · «Mould King 18001 — легкий корпус» · «Mould King 18001 — керування зі смартфона» · «Mould King 18001 — подолання схилу» · «Mould King 18001 — розміри зібраної моделі»

**Self-check (26 points):** I1 does not apply, because the supplier says “Barcode: No”. Needs worker decision: D5 (age and warning, Critical), D4, P1 and P3 (main photo is a desert scene with “HIGH SPEED MOTOR” text). Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: D5, D4. The current LoadUp card for this product had a Critical D5 error and mixed 394/409 pieces; in the new card both problems are visible before publishing.

## Card 5: 3D night light, Gojo Satoru

Source: [AliExpress](https://www.aliexpress.com/item/1005006794959022.html). The closest listing found: a 3D night light with an acrylic panel and USB or battery power, like LoadUp’s. The product identity needs confirming. Variants on the page: DM1752, 7 colours without remote or 16 colours with remote. Photos 1024×1024 px.

**Facts and conflicts:** acrylic panel 200 × 150 × 4 mm, ABS base Ø 85 × 40 mm, power from USB or 3 AA batteries (not included), LED life 10,000 hours.

- **Voltage conflict: stop at step 2.** 5 V in the description, 4.5 V and 3.7 V in the specs, 6 V on the current LoadUp card.
- **Material conflict.** The specs list both “Acrylic” and “Plastic”. The description clarifies: acrylic panel, ABS base. Resolved by the description.
- **Third-party trademark.** Jujutsu Kaisen: licence not confirmed; question raised for the worker.
- The ad “REAL THING IS MUCH BETTER THAN PHOTOS SHOW!” and unverified “ce, EMC, UL” certificates were not carried over.

| Field | Value |
| --- | --- |
| Title (H1) | 3D-нічник Годжо Сатору «Магічна битва» PCLP-iLight DM1752 (акрил, 7 кольорів, USB) |
| URL | 3d-nichnyk-hodzho-satoru-mahichna-bytva-pclp-ilight-dm1752 |
| Meta title | 3D-нічник Годжо Сатору PCLP-iLight DM1752 — LoadUp |
| Meta description | 3D-нічник з Годжо Сатору з аніме «Магічна битва»: акрилова панель 20 × 15 см, 7 кольорів світла, сенсорна кнопка, живлення від USB або 3 батарейок AA. |

```markdown
## Годжо Сатору на вашому столі з 3D-нічником PCLP-iLight
3D-нічник PCLP-iLight DM1752 — акрилова панель з гравіюванням Годжо Сатору з аніме «Магічна битва» на світлодіодній основі. Плоска панель світиться так, ніби зображення об'ємне. Колір світла змінюється сенсорною кнопкою.
### Характеристики
- Панель: оптичний акрил, 200 × 150 × 4 мм
- Основа: ABS-пластик, Ø 85 × 40 мм
- Кольори: 7 (червоний, зелений, синій, жовтий, блакитний, фіолетовий, білий) і режим автоматичної зміни
- Керування: сенсорна кнопка
- Живлення: USB-кабель або 3 батарейки AA (не входять у комплект)
- Напруга: [рішення працівника — 5 В або 4,5 В]
- Ресурс світлодіодів: 10 000 годин
### Особливості
#### Ефект об'єму
Лінії гравіювання на акрилі підсвічуються знизу і створюють 3D-ілюзію.
#### Сім кольорів
Одне натискання змінює колір, восьме вмикає автоматичну зміну кольорів. Утримання 2 секунди вимикає нічник.
### Комплектація
- Акрилова панель — 1 шт.
- Основа — 1 шт.
- USB-кабель (1 м) — 1 шт.
- Інструкція — 1 шт.
### Важливо
- Перед використанням зніміть захисну плівку з панелі.
- Тримайте панель за краї, щоб не залишати відбитків.
- Батарейки AA не входять у комплект.
### Виробник і гарантія
- Торговельна марка: PCLP-iLight
- Гарантія: 1 місяць
### Кому підійде
Фанатам аніме «Магічна битва» — як нічник у кімнату або подарунок.
```

**Attributes for filters:** Бренд — PCLP-iLight · Модель — DM1752 · Тип — 3D-нічник · Матеріал панелі — Акрил · Розміри панелі — 200 × 150 × 4 мм · Живлення — USB, 3 батарейки AA · Напруга — рішення працівника · Тип світла — Світлодіодне · Режими — 7 кольорів, автоматична зміна · Тематика — Аніме «Магічна битва» · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «3D-нічник Годжо Сатору — синє світло» · «3D-нічник Годжо Сатору — блакитне світло» · «3D-нічник Годжо Сатору — жовте світло» · «3D-нічник Годжо Сатору — фіолетове світло» · «3D-нічник Годжо Сатору — в інтер'єрі» · «3D-нічник Годжо Сатору — живлення від USB»

**Self-check (26 points):** needs worker decision: T2 (licence and brand), A2 (voltage, Critical), D4, I1, P1 (main photo on a dark background; this may be justified for a night light, but a person decides). P3 is OK: no text on the main photo. Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: T2, A2, D4, I1. The current LoadUp card has 13 errors, two of them Critical: no brand, and the power spec contradicts the title.

## Card 6: GravaStar Mercury M1 Pro

Source: [Alibaba, Zhengzhou Digital Melody Electronic Technology](https://www.alibaba.com/product-detail/GravaStar-Mercury-M1-Pro-26000-DPI_1601676815735.html). This is a distributor, not the manufacturer. The card uses the Sakura Pink variant, because LoadUp sells the pink mouse. Full text description and specs, photos 800×800 px.

**Facts and conflicts:** PixArt PAW3395 sensor, up to 26,000 DPI, 650 IPS, polling rate up to 4,000 Hz with the included 4K receiver, 2.4 GHz, Bluetooth 5.1 and wired modes, battery life 146–200 h, 6 programmable buttons, RGB lighting, magnesium alloy frame.

- **Weight.** Not on the page, so it is not in the card. For a mouse it is a required attribute.
- **Shape.** The supplier says “hand orientation: Right”, the current LoadUp card says “symmetrical, for right- and left-handers”. Neither claim went into the card; the question goes to the worker.
- **Warranty.** “1-year warranty” is the distributor’s warranty on wholesale orders, not LoadUp’s warranty to the buyer.
- The variant name “Battle Worn Edition-Silver Mist” and the “CE, FCC, RoHS” certificates from the company profile were not carried over.

| Field | Value |
| --- | --- |
| Title (H1) | Бездротова ігрова мишка GravaStar Mercury M1 Pro (PAW3395, 26 000 DPI, 4000 Гц, рожева) |
| URL | bezdrotova-ihrova-myshka-gravastar-mercury-m1-pro-paw3395-rozheva |
| Meta title | Бездротова ігрова мишка GravaStar Mercury M1 Pro — LoadUp |
| Meta description | Мишка GravaStar Mercury M1 Pro з каркасом із магнієвого сплаву: сенсор PAW3395 до 26 000 DPI, 4000 Гц, 2,4 ГГц, Bluetooth і дріт, до 200 год роботи. |

```markdown
## Магнієвий каркас і сенсор PAW3395: GravaStar Mercury M1 Pro
GravaStar Mercury M1 Pro — бездротова ігрова мишка з відкритим каркасом із магнієвого сплаву і сенсором PixArt PAW3395. Працює в трьох режимах: 2,4 ГГц, Bluetooth і дротовому. У бездротовому режимі частота опитування сягає 4000 Гц.
### Характеристики
- Сенсор: PixArt PAW3395, оптичний
- Роздільна здатність: до 26 000 DPI
- Максимальне прискорення: 650 IPS
- Частота опитування: до 4000 Гц (бездротовий режим, приймач 4K)
- Підключення: 2,4 ГГц, Bluetooth 5.1, дротове
- Автономність: 146–200 годин
- Програмовані кнопки: 5
- Підсвітка: RGB
- Корпус: каркас із магнієвого сплаву
- Вага: 88 г
### Особливості
#### Легкий каркас
Відкрита рама з магнієвого сплаву робить корпус міцним і водночас відкритим для повітря.
#### Три режими підключення
2,4 ГГц — для гри, Bluetooth — для ноутбука в дорозі, кабель — коли треба зарядити мишку, не перериваючи гру.
#### Налаштування під себе
У програмі можна перепризначити кнопки, записати макроси і налаштувати зони RGB-підсвітки.
### Комплектація
- Мишка — 1 шт.
- Приймач 4K — 1 шт.
- Інше — немає даних
### Важливо
- Автономність залежить від режиму підключення, частоти опитування і яскравості підсвітки.
### Виробник і гарантія
- Торговельна марка: GravaStar
- Гарантія: 1 місяць
### Кому підійде
Геймерам, які грають у шутери і хочуть легку мишку з високою частотою опитування та незвичним дизайном.
```

**Attributes for filters:** Бренд — GravaStar · Модель — Mercury M1 Pro · Колір — Рожевий · Тип — Ігрова мишка · Сенсор — PixArt PAW3395 · Роздільна здатність — 26 000 DPI · Частота опитування — 4000 Гц · Підключення — 2,4 ГГц, Bluetooth, дротове · Автономність — 200 год · Кількість кнопок — 6 · Підсвітка — RGB · Матеріал корпусу — Магнієвий сплав · Вага — немає даних · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «GravaStar Mercury M1 Pro — рожева мишка, вид зверху» · «GravaStar Mercury M1 Pro — вид збоку» · «GravaStar Mercury M1 Pro — каркас із магнієвого сплаву» · «GravaStar Mercury M1 Pro — RGB-підсвітка» · «GravaStar Mercury M1 Pro — нижня частина з сенсором» · «GravaStar Mercury M1 Pro — приймач 4K»

**Self-check (26 points):** fixed T5: “Sakura Pink” replaced with «рожева» (pink). Needs worker decision: I1, D3 (full box contents), D4, A1 (weight), P4 (the main photo shows 5 colours, not the pink variant). P1 and P3 are OK: white background, no text. Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: I1, D3, D4, A1. The current LoadUp card has 8 errors; the most important are 3 attributes instead of the required set and a 608-word description with no box contents.

## Card 7: “Flowers in a dome” (sunflower)

Source: [Alibaba, Shenzhen Rixi Trading](https://www.alibaba.com/product-detail/Sunflower-In-Glass-Cove-Dome-Rose_1600916603978.html). A listing for a series of 5 arrangements (variants 2775, 2777, 2778, 2779, 2796); the page does not say which is the sunflower. Short text description, photos 800×800 px. The gallery is mixed: it includes houses and cars from other sets.

**Facts:** ABS pieces, wooden base and clear dome (visible on all photos); the sunflower infographic shows 512 pieces and a Ø 95 mm base.

**Conflicts: stop at step 2:**

- **Brand and model.** Supplier: Rixi 2775–2796. Current LoadUp card: JS Toys, with P1170 in the URL and P1172 in the title.
- **Piece count.** 50 in the specs, 512 on the infographic.
- **Size.** 11 × 19.5 cm in the specs, 13.5 × 13.5 × 17 cm on the current LoadUp card.
- **Age.** The specs list “5–7”, “8–13” and “14+” at once.
- **Dome.** The supplier title says both “Glass” and “Acrylic Box”.
- **Light.** The current LoadUp URL promises a light; the supplier says nothing about one.
- The contents list in the description (“remote controller, motors, battery box”) is a template for RC sets and was not carried over. Nor were the “CE, ASTM, CPSIA, CPC, EN71 etc.” certificates.

| Field | Value |
| --- | --- |
| Title (H1) | Конструктор «Соняшник під куполом» \[бренд і модель — рішення працівника\] (\[кількість\] деталей) |
| URL | konstruktor-soniashnyk-pid-kupolom-\[brend-model\] |
| Meta title | Конструктор «Соняшник під куполом» — LoadUp |
| Meta description | Конструктор з міні-блоків: соняшник на дерев'яній основі під прозорим куполом. Після складання — декор для дому чи офісу, що не потребує догляду. |

```markdown
## Соняшник, який не зів'яне: конструктор під куполом
Конструктор з міні-блоків, з якого складається соняшник на дерев'яній основі під прозорим куполом. Після складання композиція стоїть на полиці чи столі як декор і не потребує догляду.
### Характеристики
- Бренд і модель: [рішення працівника — Rixi чи JS Toys P1170/P1172]
- Кількість деталей: [рішення працівника — 512 чи 50]
- Матеріал деталей: ABS-пластик
- Основа: дерев'яна, Ø 95 мм
- Купол: прозорий, [рішення працівника — скло чи акрил]
- Підсвітка: немає даних
### Особливості
#### Декор, зібраний власноруч
Соняшник складається з дрібних блоків за інструкцією — спокійне заняття на кілька вечорів.
#### Купол захищає від пилу
Готова композиція стоїть під прозорим куполом, тож дрібні деталі не треба протирати від пилу.
### Комплектація
- Деталі конструктора — [кількість] шт.
- Дерев'яна основа — 1 шт.
- Купол — 1 шт.
- Інструкція — 1 шт.
### Важливо
- Вік: [рішення працівника]. Містить дрібні деталі: не давати дітям до 3 років.
### Виробник і гарантія
- Торговельна марка: [рішення працівника]
- Гарантія: 1 місяць
### Кому підійде
Тим, хто шукає спокійне хобі або подарунок, який після складання прикрасить кімнату.
```

**Attributes for filters:** Бренд — рішення працівника · Модель — рішення працівника · Тип — Конструктор · Тема — Квіти · Кількість деталей — рішення працівника · Вік — рішення працівника · Матеріал — ABS-пластик · Основа — Дерево · Підсвітка — немає даних · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «Конструктор «Соняшник під куполом» — зібрана композиція» · «Конструктор «Соняшник під куполом» — дерев'яна основа і купол» · «Конструктор «Соняшник під куполом» — на полиці в інтер'єрі» · «Конструктор «Соняшник під куполом» — розміри»

**Self-check (26 points):** needs worker decision: T2 (brand and model, Critical), A1 (piece count, age, size), D5 (age and warning, Critical), D4, I1, P1 (main photo is a scene on a brown background), P4 (the main photo shows three different arrangements). P3 is OK. Do not use the house and car photos from the supplier gallery. Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: T2, A1, D5, D4, I1. The current LoadUp card has 12 errors, three of them Critical: model P1170 in the URL and description, P1172 in the title, and no small-parts warning.

## Card 8: “Creeper Mine”

Source: [AliExpress](https://aliexpress.ru/item/1005008235191830.html). The product is delisted: the page keeps only the title «Конструктор Майнкрафт, Шахта Крипера, 23015» and 4 photos of 900×1200 px. No specs or description. Facts come from the photos.

**Facts (from photos):** a large Creeper-shaped structure, rails, bridges, a waterfall, TNT blocks, character figures. Box size 60 × 43 × 8 cm. The fourth photo shows the set lit, but no text confirms a light.

**Conflicts: stop at step 2:**

- **Model and brand.** Supplier: model 23015, no brand. Current LoadUp card: Mineworld AA8010.
- **Box size.** 60 × 43 × 8 cm on the supplier photo, 47.5 × 32 × 7 cm on the current LoadUp card.
- **Piece count and age.** The supplier gives neither. LoadUp says 643 pieces and 6–12 years, source unknown.
- **Third-party trademark.** The word “Minecraft” from the supplier title was not carried over; the licence question goes to the worker.

| Field | Value |
| --- | --- |
| Title (H1) | Конструктор «Шахта Кріпера» \[бренд і модель — рішення працівника\] (\[кількість\] деталей) |
| URL | konstruktor-shakhta-kripera-\[brend-model\] |
| Meta title | Конструктор «Шахта Кріпера» — LoadUp |
| Meta description | Конструктор «Шахта Кріпера»: велика фігура Кріпера, рейки, водоспад, TNT-блоки і фігурки персонажів. Після складання — сцена для сюжетної гри. |

```markdown
## Збери шахту з Кріпером
Блочний конструктор, з якого складається шахтарська сцена в піксельному стилі: велика споруда у формі Кріпера, рейки, містки, водоспад, TNT-блоки і фігурки персонажів. Після складання сцену можна використовувати для сюжетної гри.
### Характеристики
- Бренд і модель: [рішення працівника — 23015 чи Mineworld AA8010]
- Кількість деталей: [рішення працівника]
- Фігурки персонажів: є, кількість — немає даних
- Підсвітка: [рішення працівника — видно на фото постачальника, у тексті не підтверджено]
- Розмір упаковки: 60 × 43 × 8 см
- Матеріал: немає даних
### Особливості
#### Кілька ігрових зон
Рейки, містки, водоспад і центральна споруда Кріпера утворюють багаторівневу сцену.
#### Гра після складання
Фігурки й окремі блоки можна переставляти і вигадувати нові сюжети.
### Комплектація
- Деталі конструктора — [кількість] шт.
- Фігурки персонажів — немає даних
- Інструкція — немає даних
### Важливо
- Вік: [рішення працівника]. Містить дрібні деталі: не давати дітям до 3 років.
### Виробник і гарантія
- Торговельна марка: [рішення працівника]
- Гарантія: 1 місяць
### Кому підійде
Дітям, які люблять піксельні ігри і хочуть зібрати власну ігрову сцену.
```

**Attributes for filters:** Бренд — рішення працівника · Модель — рішення працівника · Тип — Конструктор · Тема — Піксельний світ · Кількість деталей — рішення працівника · Вік — рішення працівника · Підсвітка — рішення працівника · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «Конструктор «Шахта Кріпера» — зібрана сцена» · «Конструктор «Шахта Кріпера» — коробка 60 × 43 × 8 см» · «Конструктор «Шахта Кріпера» — фігурки і водоспад» · «Конструктор «Шахта Кріпера» — сцена з увімкненим світлом»

**Self-check (26 points):** needs worker decision: T2 (model and third-party trademark, Critical), A1 (piece count, age, material), D5 (age and warning, Critical), D4, I1, P3 (main photo on white, but next to a box with text and logos). P1 is OK. Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: T2, A1, D5, D4, I1. The weakest source in the pilot: the product is delisted and the page has no text facts at all. Recommendation: find another source or take data from the box at the warehouse before publishing. The current LoadUp card has 7 errors, four of them Critical: photos, alt and FAQ belong to another brand and model (“My World”, LB313), and there is no small-parts warning.

## Card 9: 4-in-1 laptop case

Source: [Alibaba, Shenzhen Fengtong Technology](https://www.alibaba.com/product-detail/4-in-1-leather-wireless-charging_1601094570142.html). Model S102, brand FT. The card uses the 16-inch black variant, as in the current LoadUp card. Full specs, short text description, photos 800–1800 px.

**Facts and conflicts:** PU leather outside and soft quilted lining inside, 14 or 16 inches, weight 382 g, USB Type-C input, wireless charging 15 W for a phone and 5 W for earbuds, magnetic clasp, the outer surface works as a mouse pad, no battery, short-circuit and overcharge protection.

- **Brand.** “FT” in the specs, “FG” in the description block. The card uses FT; the question goes to the worker.
- **4 in 1 or 5 in 1.** The supplier URL says “4-in-1”, the description “5-in-1”. The card says 4 in 1: case, stand, mouse pad and charger.
- **Material.** The current LoadUp card says TPU and ABS, the supplier says PU.
- **Dimensions.** The current LoadUp card gives 46 × 40 × 30 cm for the case, which looks like the box. The supplier only gives a package size of 43 × 14 × 14 cm, so no dimensions went into the card.
- “Waterproof” and the “CE RCM LVD” certificates have no proof and were not carried over. The current LoadUp card promises “waterproof”.

| Field | Value |
| --- | --- |
| Title (H1) | Чохол для ноутбука 16 дюймів FT S102 з бездротовою зарядкою (4 в 1, 15 Вт, USB Type-C, чорний) |
| URL | chokhol-dlia-noutbuka-16-ft-s102-bezdrotova-zariadka-chornyi |
| Meta title | Чохол для ноутбука з бездротовою зарядкою FT S102 — LoadUp |
| Meta description | Чохол для ноутбука 16 дюймів з бездротовою зарядкою: 15 Вт для смартфона, 5 Вт для навушників, магнітна застібка, поверхня для мишки. Вхід USB Type-C. |

```markdown
## Чохол, підставка і зарядка в одному: FT S102
FT S102 — чохол для ноутбука 16 дюймів з вбудованою бездротовою зарядкою для смартфона і навушників. Зовнішня поверхня зі штучної шкіри працює як килимок для мишки або настільний килимок. Живлення — через USB Type-C.
### Характеристики
- Розмір ноутбука: до 16 дюймів
- Матеріал: штучна шкіра (PU) зовні, м'яка стьобана підкладка всередині
- Бездротова зарядка: 15 Вт для смартфона, 5 Вт для навушників
- Вхід живлення: USB Type-C
- Акумулятор: немає
- Застібка: магнітна
- Захист: від короткого замикання і перезаряду
- Вага: 382 г
### Особливості
#### Дві зарядні зони
Смартфон і навушники заряджаються одночасно, якщо підтримують бездротову зарядку.
#### Робоче місце з собою
Чохол розкладається в підставку, а зовнішня поверхня стає килимком для мишки — зручно в кафе чи коворкінгу.
#### Магнітна застібка
Ноутбук легко дістати і сховати, а застібка не дає чохлу відкритися випадково.
### Комплектація
- Чохол — 1 шт.
- Кабель USB Type-C — немає даних
### Важливо
- Чохол не має власного акумулятора: зарядка працює лише тоді, коли чохол підключено до USB-порту або адаптера.
- Смартфон і навушники мають підтримувати бездротову зарядку.
### Виробник і гарантія
- Торговельна марка: FT
- Гарантія: 1 місяць
### Кому підійде
Тим, хто працює з ноутбуком поза домом і хоче мати зарядку та килимок для мишки в одному чохлі.
```

**Attributes for filters:** Бренд — FT · Модель — S102 · Тип — Чохол для ноутбука · Діагональ — 16" · Колір — Чорний · Матеріал — Штучна шкіра (PU) · Бездротова зарядка — 15 Вт + 5 Вт · Роз'єм — USB Type-C · Застібка — Магнітна · Вага — 382 г · GTIN — немає даних · Країна походження — Китай

**Alt texts (3.7):** «FT S102 — чохол з ноутбуком і смартфоном на зарядці» · «FT S102 — розгорнутий чохол як килимок для мишки» · «FT S102 — підставка під ноутбук» · «FT S102 — робоче місце з ноутбуком»

**Self-check (26 points):** fixed T4 and T5: “type-C” replaced with “Type-C”, “Black” with «чорний». Needs worker decision: T2 (brand FT or FG), D4, I1, P4 (the main photo shows a laptop and phone that are not included). P1 and P3 are OK: white background, no text. Check on site: I3.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors; doubts: T2, D4, I1. The current LoadUp card has 13 errors, three of them Critical: no brand or model, 16 inches in the title contradicts the attribute "14", 15"-16"”, and the material in the description contradicts the attributes.

## Pilot 2 card, generation log: retro-style Apple Watch shell case (Dec 22, 2026)

This card belongs to Pilot 2 (2 new cards, checked by a person); its final text is in [Pilot 2](pilot-2-new-cards.md). This section keeps the generation log: the first card created from scratch with the To-Be process. The owner approved the sale with the “Style only” status (Dec 22, 2026), so step 0 is passed. Left before publishing: photos, charging access and the LoadUp SKU.

**Input from the purchasing owner:** [supplier page](https://www.aliexpress.com/item/1005009667719639.html) (KeyCraft Studio Store), variant “White Case, S7 8 9 41mm” (from a screenshot, because the link has no variant parameter), category Electronics / Gadgets / Accessories, price UAH 2,699, no brand.

**Step 0**

| Check | Result |
| --- | --- |
| Link | The page opens, 198 in stock. Variant taken from a screenshot: from now on the link must be copied after the variant is selected |
| Brand and model | Match: the supplier gives no brand (NoEnName\_Null), LoadUp has none either |
| Franchise and design | **Stop, question for the owner — resolved: “Style only”.** The supplier title “Iwatchpod … Expands IPod” refers to iPod, and the wheel design repeats the tinyPod case, which its developer has patented. “Apple Watch” as a compatibility statement is not affected |

**Facts and conflicts:** material is “Resin” in the specs and “FDM printing” in the description; the card says «пластик, 3D-друк» (plastic, 3D printed), which is true either way. The supplier title promises Ultra compatibility, but 49 mm is not among the sizes, so Ultra is not in the card. The weight of 0.1 kg and the package size come from the AliExpress AI overview, not the seller, so they were not used. The page does not say whether the wheel turns the watch crown or whether charging is accessible.

| Field | Value |
| --- | --- |
| Title (H1) | Чохол-корпус для Apple Watch Series 7, 8, 9 41 мм у стилі iPod з коліщатком (3D-друк, білий) |
| URL | chokhol-korpus-dlia-apple-watch-41-mm-u-styli-ipod-z-kolishchatkom-bilyi |
| Meta title | Чохол-корпус у стилі iPod для Apple Watch 41 мм — LoadUp |
| Meta description | Чохол-корпус для Apple Watch Series 7, 8, 9 41 мм: годинник вставляється в корпус із коліщатком і стає схожим на iPod. Коліщатко керує годинником. Білий, 3D-друк. |

```markdown
## Apple Watch у стилі iPod
Чохол-корпус, у який вставляється Apple Watch Series 7, 8 або 9 з корпусом 41 мм. Разом із годинником він виглядає як кишеньковий плеєр у стилі iPod з круглим коліщатком і працює за тим самим принципом, що й чохол tinyPod: коліщатко керує годинником. Корпус надруковано на 3D-принтері, колір білий.
### Характеристики
- Сумісність: Apple Watch Series 7, 8, 9 (41 мм)
- Матеріал: пластик, 3D-друк
- Колір: білий
- Коліщатко: керує годинником, обертається з відчутними клацаннями
### Особливості
#### Годинник у новому форматі
Годинник вставляється в корпус, а екран лишається на виду. Пристрій можна тримати в руці чи поставити на стіл.
#### Коліщатко з клацанням
Кругле коліщатко керує годинником і обертається з відчутними клацаннями, як у класичних плеєрах.
### Комплектація
- Чохол-корпус — 1 шт.
- Годинник у комплект не входить.
### Важливо
- Корпус надруковано методом 3D-друку, тому на поверхні можуть бути помітні шари друку. Це особливість технології, а не брак.
- Підходить лише для Apple Watch Series 7, 8, 9 з корпусом 41 мм. Apple Watch Ultra не підходить.
### Виробник і гарантія
- Торговельна марка: без бренду
- Гарантія: 1 місяць
### Кому підійде
Власникам Apple Watch 41 мм, яким подобається ретродизайн, і тим, хто шукає незвичний подарунок.
```

**Attributes for filters:** Бренд — Без бренду · Артикул LoadUp — \[з 1С\] · Тип — Чохол для смарт-годинника · Сумісність — Apple Watch Series 7, 8, 9 · Розмір корпусу годинника — 41 мм · Колір — Білий · Матеріал — Пластик (3D-друк) · Країна походження — Китай

**Alt texts (3.7):** «Чохол-корпус для Apple Watch 41 мм — білий, вид спереду» · «Чохол-корпус для Apple Watch 41 мм — коліщатко» · «Чохол-корпус для Apple Watch 41 мм — годинник у корпусі в руці»

**1C fields:** Чохол-корпус для Apple Watch Series 7, 8, 9 41 мм у стилі iPod з коліщатком (3D-друк, білий);Електроніка;Гаджети / Аксесуари;\[артикул LoadUp\];немає;Без бренду;шт;немає даних;Китай;1 місяць

**Self-check (26 points):** text points OK except I1: the LoadUp SKU must be entered from 1C. A1: the checklist has no required-attribute list for smartwatch cases; proposed: compatibility, case size, material, colour. Photos: P1 and P3 fail. All supplier photos are taken on a dark background inside a 3D printer, with the Bambu Lab logo and “350 × 320 × 325 mm³” text. Own photos of a sample or retouching are needed. P4 is OK: there is a photo of the white variant.

**Review (prompt 2):** NEEDS WORKER DECISION. No errors. Doubt: D3, whether the watch can be charged inside the case. A sample at the warehouse will answer it. Wheel control was confirmed by a person.

**Questions for people: 2 of 3 closed.** Closed: sale approved (“Style only”), the wheel controls the watch. Left: warehouse to check charging access on a sample; enter the LoadUp SKU; take own photos (P1, P3).

## Pilot limitations

The result shows that the approach works, but it is not yet a proven effect. To call the summary numbers a result of the process, two things are needed: an independent check by a person and a time measurement.

- **Generation and review were done by the same Claude, in one session.** In the real process, prompt 2 runs in a new chat. “0 errors” must be confirmed by an independent check: a person goes through 2–3 cards against the checklist by hand.
- **The As-Is assessment was also done by Claude.** Grammar (D7) in the current cards was spot-checked.
- **Time was not measured.** Next step: a manual run with a timer covering running the prompts, answering questions and proofreading. The result goes into the dashboard.
- **Attack Shark X3 description images were not read**, so this card has more gaps.
- **Site markup (I3), publishing and 1C import were not checked:** there is no access to the site admin or 1C.

**Sources for 4 products were given by hand.** Searching by name did not find exact listings for GravaStar Mercury M1 Pro, “Flowers in a dome”, “Creeper Mine” and the 4-in-1 case, so their links were given by hand. Two of them point to a different brand or model than the current LoadUp card, and the “Creeper Mine” listing is delisted with no text facts at all. The As-Is scores for all 9 cards come from the Dec 18 audit (As-Is dashboard), not from a separate prompt 2 run.

**Sources:** supplier pages are linked in each card (data collected Dec 18, 2026). Current cards: loadup.com.ua, audit of Dec 17, 2026.
