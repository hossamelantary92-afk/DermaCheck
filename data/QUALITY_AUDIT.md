# Product Quality Audit — 2026-12-15
User decision: pause alternative-brand extraction; prioritize verification and enrichment of own and primary brands.
## Baseline (repository inspection)
261 draft records, 15 brands. 21 SKU fields populated, 13 direct product URLs, 129 candidate prices, zero verified price dates, zero ingredient records, 259 unknown availability and 2 reported out of stock. Zero recommendation-ready.
| Brand | Records | SKU populated | Price candidates | Verified price dates | Direct URLs | Ingredients | Ready |
|---|---:|---:|---:|---:|---:|---:|---:|
| Arola | 21 | 5 | 1 | 0 | 0 | 0 | 0 |
| Dexpanthenol | 6 | 1 | 3 | 0 | 0 | 0 | 0 |
| La Roche-Posay | 33 | 1 | 16 | 0 | 1 | 0 | 0 |
| Bioderma | 27 | 0 | 16 | 0 | 0 | 0 | 0 |
| Eucerin | 17 | 1 | 0 | 0 | 1 | 0 | 0 |
| Vichy | 24 | 1 | 16 | 0 | 1 | 0 | 0 |
| CeraVe | 20 | 0 | 16 | 0 | 0 | 0 | 0 |
| Avène | 16 | 0 | 0 | 0 | 0 | 0 | 0 |
| Cetaphil | 24 | 0 | 18 | 0 | 0 | 0 | 0 |
| ISISPHARMA | 12 | 1 | 1 | 0 | 1 | 0 | 0 |
| Oilatum | 17 | 0 | 15 | 0 | 0 | 0 | 0 |
| Filorga | 21 | 2 | 16 | 0 | 2 | 0 | 0 |
| Ducray | 10 | 6 | 6 | 0 | 6 | 0 | 0 |
| Foltene | 8 | 1 | 0 | 0 | 1 | 0 | 0 |
| Priorin | 5 | 2 | 5 | 0 | 0 | 0 | 0 |
## Workflow
1. Reconcile commercial identity against exact Al-Dawaa listing and package: SKU, name, variant, size/unit; deduplicate only when exact identity established. Capture source and date for each field.
2. Confirm regular pre-discount price; historical values remain candidates. Verify availability scope/date; if unavailable or inaccessible, retain unknown and do not recommend.
3. Verify formulation against regional manufacturer label or packaging, including actives and disclosed concentrations; undisclosed values stay null.
4. Review indications, use, precautions, contraindications, interaction and evidence; distinguish ingredient/class evidence from product-specific evidence.
5. Clinical eligibility and matching rules reviewed and tested separately. Keep recommendations disabled until approved safety gates met.
6. Track per-brand unresolved issues, verified fields, discrepancies, and review dates. Do not claim full catalog completeness without evidence.
## Order
Arola, Dexpanthenol, then primary brands in approved order. Alternative extraction paused until user approves resumption. No UI changes.
## Known issues
All historical prices require current confirmation. Arola Moisturising Cream / Sebium Hydra ambiguous identity; Filorga eye cream possible overlap; CeraVe 454 g cream variants possible overlap; Squanorm separate SKUs require variant reconciliation. These are review flags, not confirmed duplicates.

## Arola — pass 1, 2026-12-15
15 records enriched using indexed Al-Dawaa sources; 11 explicit historical regular prices located. {"records":21,"sku":13,"urls":13,"prices":12,"reviewed":15,"reportedOut":3}. Six records not enriched in this pass. Sebium Hydra identity corrected, older conflicting price not used. Gyn-Phy 500 ml and fragrance-free cream 500 ml shown sold out in month-old snapshots. Single displayed prices not assumed regular. No ingredient list verified; retailer marketing claims are not clinical evidence. Direct live access and manufacturer/packaging confirmation remain required. No product enabled.

## Own brands — source enrichment, 2026-12-15
Four Dexpanthenol cream SKUs linked to exact indexed product pages (509477, 509478, 106852, 106853). 500 ml page reports shea butter, hydrolyzed collagen, elastin and aloe; partial retailer claims saved separately from clinical ingredients. No extrapolation across variants. Two Arola records linked to SFDA notification entries by name, pending barcode match. No live inventory, complete INCI or clinical eligibility verified. No recommendation enabled.

## Own brands — second commercial pass, 2026-12-15
Added two Dexpanthenol baby ointment variants (250868, 250869) from indexed individual retailer titles/URLs. Reconfirmed four explicit pre-discount prices from retailer snapshots crawled approximately 1–2 weeks prior; not live verification. Direct pages inaccessible. No new formula evidence; keep all recommendations disabled. Total 263 draft records.

## La Roche-Posay — manufacturer evidence pass 1, 2026-12-15
Five records enriched with Middle East manufacturer key ingredients and explicitly disclosed concentrations (Effaclar serum, Mela B3 serum, Cicaplast B5 and B5+, Mela B3 cleanser). Cleanser page has a discrepancy between highlighted ingredients and displayed INCI; flagged for package verification. Local SKU/label match, independent clinical review, current availability and recommendations remain pending. Own-brand label verification remains open; alternative brand extraction paused.

## Manufacturer-first source policy — approved 2026-12-15
For product identity, formulation, disclosed concentrations, labeled indications and directions, prioritize the official Saudi/Middle East manufacturer site, then the official global site with market differences flagged. Confirm local packaging/label when formulations conflict or exact variant matching is uncertain; the actual local label takes precedence for the marketed formulation. Use independent clinical guidelines and evidence to evaluate efficacy, safety and matching rather than treating manufacturer marketing as proof. Use SFDA for regulatory identity and Al-Dawaa primarily for commercial SKU, listed sizes, regular price and availability. Keep missing values unknown, date and cite each source, do not assume regional equivalence or live stock. Own-brand label gaps remain open. Alternative brands remain paused; recommendations remain disabled pending review.

## La Roche-Posay — Effaclar manufacturer pass 2, 2026-12-15
Six records enriched from five official regional product pages: Mat, Micro-Peeling 400 ml, Foaming Gel 200/400 ml, H ISO-BIOME 40 ml and Duo+M. Key ingredients, selected other ingredients, manufacturer formula codes where published, labeled use and 40 ml H ISO-BIOME EAN recorded. 2% salicylic acid evidenced by manufacturer 400 ml pack image description. Concentrations otherwise unknown. Refill, patches and other variants not assumed equivalent. Local label match and independent clinical review pending; no recommendation enabled.

## Anthelios pass 3 — 2026-12-15
Six records linked to official regional sources. Five candidate formulations; exact local variants unresolved, including SPF50 vs SPF50+ mist. Age Correct official INCI conflicts with description; no formula adopted. Filter concentrations unknown. No recommendations enabled.

## Lipikar and Toleriane pass 4 — 2026-12-15
Five catalog records linked to four official Middle East pages (Syndet AP+ 200/400 ml candidate, Baume AP+M, Lait Urea 5+, Ultra Fluid). Published formula codes and three EANs recorded. Urea 5% explicitly documented; other concentrations unknown. Generic Syndet 400 ml identity pending. Legacy Baume AP+ not assigned AP+M formulation. Local packaging, independent clinical review and live stock pending. No recommendations enabled.

## LRP pass 5 — 2026-12-15
Reviewed remaining 11 records. Nine linked to manufacturer pages, six with candidate key ingredients; three linked records have no adopted ingredients (pediatric spray partial identity, UVAIR unspecified shade, possible supramolecular cleanser mismatch). Two records unresolved (Effaclar refill, legacy Lipikar AP+). Official African Mela B3 cream data is not confirmed Saudi formula. UVAIR shade-specific INCI distinguished. First manufacturer search pass complete, not full clinical/commercial verification. Stats: {"records":33,"manufacturerLinked":31,"withIngredients":27,"ready":0}. No recommendations enabled.

## Eucerin pass 1 — 2026-12-15
Nine of 17 records enriched with partial official Middle East manufacturer evidence: three Even Pigment Perfector, four UreaRepair and two AtopiControl. Explicit 5% and 10% urea strengths recorded; other concentrations unknown. Manufacturer cumulative Thiamidol four applications/day instruction recorded separately, not activated as clinical rule. Full INCI, local package matching, clinical review and stock/price checks pending. No recommendations enabled.

## Eucerin pass 2 — 2026-12-15
Eight remaining records reviewed against official manufacturer pages; six candidate ingredient records, two identity-only records (Aquaporin, Aquaphor). New DermoPure Clinical formulas not assumed equivalent to legacy products. US Roughness Relief 10% urea candidate flagged for local label match. Eucerin initial manufacturer search covers 17/17 records; 15 have partial ingredient evidence, none clinically enabled. No prices or stock changed.

## Bioderma pass 1 — 2026-12-15
Four Sébium records enriched from official UAE manufacturer INCI pages (Hydra, Foaming Gel, Exfoliating Gel, Pore Refiner). Three explicit formula codes BI217, BI418 and BI459; fragrance listed in all four. Concentrations not disclosed. Manufacturer explicitly warns local stock may have earlier formulations. No independent clinical approval or current stock verification; recommendations remain disabled.

## Bioderma pass 2 — 2026-12-15
Eight records enriched: four with selected official UAE INCI ingredients (H2O, Intensive Baume, Huile de douche, Creme), four with identity-only evidence (Lotion, Active Gel, Hydra cleanser, Pain). Formula codes BI442, BI669, BI725. Local packaging and clinical review pending. No prices or stock changed; recommendations disabled.

## Bioderma pass 3 — 2026-12-15
Seven Atoderm records linked to official UAE sources: Gel Douche 500/1000 ml (BI548), Intensive Gel Moussant (BI731) and generic ultra-soothing gel candidate, SOS Spray (BI732), generic Pain candidate (BI474), Intensive Eye identity only. Six records contain selected INCI ingredients, including candidate variants. Fragrance distinctions recorded; Pain contains soap salts. Intensive Eye direct page inaccessible. Local label match, exact variant sizes and independent review pending. No prices or stock changed; recommendations disabled.

## Bioderma pass 4 — 2026-12-15
Remaining eight records reviewed against retrieved official UAE pages. Six contain selected ingredient information (including Hydrabio range-only evidence); two identity only (Brume SPF50+ direct access failed, tinted Aquafluide shade formula not retrieved). Cicabio BI561 is not assumed equivalent to Creme+. All local labels, clinical review, prices and stock remain pending. Stats: {"records":27,"linked":27,"ingredients":20}. Recommendations disabled.

## Vichy pass 1 — 2026-12-15
Eight Dercos records reviewed; five with selected official regional ingredients, one identity only, two exact variants unresolved (Aminexil Regain 90 ml, Dry Hair refill 390 ml). Regional Energising, Densi shampoo and concentrate INCI directly inspected. Concentrations unknown unless disclosed; no local label confirmation or clinical eligibility. No recommendations enabled.

## Vichy pass 2 — 2026-12-15
Eight skincare records linked to official regional or UK product pages; seven with selected ingredient evidence, one identity-only toner (retrieved excerpt insufficient for formula). Manufacturer explicitly states 89% volcanic water in Daily Booster and UK 4% niacinamide in Probiotic Fractions. UK formula equivalence and generic local catalog identity pending. No prices or availability changed. Clinical eligibility remains disabled.

## Vichy pass 3 — 2026-12-15
Eight sweat/odor records enriched from official UAE composition lists. Mineral spray distinguished from aluminum-salt antiperspirants. Sensitive 48h INCI has no fragrance listed; Intensive 48h INCI conflicts with image caption. Homme 72h remains candidate Invisible Resist; English description conflicts with listed composition, so only listed ingredients recorded. No concentrations disclosed; duration claims not dosing instructions. Initial Vichy pass complete, two Dercos records still without exact official match. Stats: {"records":24,"linked":22,"ingredients":20}. Clinical recommendations disabled.

## CeraVe pass 1 — 2026-12-15
Ten records linked to six official Arabia product pages using retrieved manufacturer descriptions. Selected ingredient claims only; size variants remain provisional, full INCI and concentrations not verified. SFDA 473 ml lotion barcode 3337875597395 recorded as candidate identity, not exact retailer match. No prices/stock changed; recommendations disabled.

## CeraVe pass 2 — 2026-12-15
Ten remaining records assessed. Six with selected ingredients from retrieved official Saudi/Arabia pages, one sunscreen identity only (direct page inaccessible), three unresolved exact variants (SPF25, generic barrier cream 454g, pump cream 454g). Saudi and English foaming cleanser lists differ in parabens; local label confirmation pending. Therapeutic hand cream dimethicone 1% applies only to candidate formulation. No duplicates merged without SKU evidence. No recommendations enabled.

## Avène sun care pass 1 — 2026-12-15
Six sunscreen records reviewed against official UK and Philippines manufacturer pages. One 200 ml adult spray candidate has selected INCI filters and fragrance recorded; five remain identity/range-only because exact variants or formulations are unresolved (mineral fluid 40 ml is not cream 50 ml; new kids spray may differ; B-Protect range mention only; generic antioxidant cream; fragrance-free/tinted fluid not equivalent to fragranced untinted fluid). Concentrations unknown. Saudi label, SKU, price, stock and clinical eligibility unverified. No recommendations enabled.

## Avène pass 2 — 2026-12-15
Ten remaining records assessed from official UK/Kazakhstan pages. Seven have selected ingredient evidence; three identity-only (legacy Cicalfate name, Hydra cream, reformulated XeraCalm cream). Comedomed 25% branded extract, Hyaluron Activ B3 serum 1.5% HA and 6% niacinamide disclosed. Thermal water sizes kept separate. Saudi label, full INCI, SKU, price, stock and clinical review pending. No recommendations enabled. Initial manufacturer search complete. Stats: {"records":16,"linked":16,"ingredients":8}.

## Avène catalog expansion — 2026-12-15
Added 17 distinct product/size listings from indexed Saudi Al-Dawaa brand, offers and individual product pages. Three exact retailer SKUs (200357, 200356, 243545); 15 historical price candidates (five explicit pre-discount), two unknown prices. Cleansing oil family and generic tinted SPF identity need exact local label confirmation; comfort cream may overlap legacy sunscreen name and requires SKU reconciliation. No inferred product formulation or live stock. Manufacturer audit pending for all 17 new entries. Catalog now 33 Avène listings, 280 total. No recommendation enabled.

## Avène catalog expansion pass 2 — 2026-12-15
Added eight distinct provisional listings from indexed Al-Dawaa evidence: micellar water 200 ml, fragrance-free dry-touch SPF50+ 50 ml, XeraCalm balm and lotion 200 ml, A-Oxitive serum and night cream 30 ml, Trixera balm 200 ml and Nutri Fluide lotion 400 ml. Four A-Oxitive/Trixera/Nutri Fluide listings marked sold out in week-old snapshot; live stock unknown, excluded from recommendation eligibility. Two new retailer SKUs and one existing Cleanance serum SKU (511259) reconciled. Seven historical price candidates, one unknown. No exact local formula assumed. No recommendations enabled. Totals: 41 Avène, 288 catalog records. No confirmed Tolérance or DermAbsolu listing from this pass.

## Own brands expansion pass — 2026-12-15
Added Arola all-skin-types moisturising cream 100 ml from indexed Al-Dawaa listing; exact SKU, formula and packaging logo remain unverified. Dexpanthenol 50/100 ml cream explicit historical original prices 34.95/48 SAR reconfirmed from indexed weekend offers. No new distinct Dexpanthenol variant established from retrieved listings. Total 289, Arola 22, Dexpanthenol 8. No recommendations enabled.

## Eucerin / La Roche-Posay coverage pass — 2026-12-15
Added 22 Eucerin and two La Roche-Posay provisional product/size listings from indexed Al-Dawaa catalog pages. Only explicit historical original prices retained; ambiguous single displayed prices left null. Exact local SKU/label, manufacturer audit and live stock pending for all new records. No new clinical eligibility. Catalog total 313. User requested consolidated uncertainty review at end of all-brand expansion: data/VERIFICATION_BACKLOG.json captures unresolved fields for all current records; refresh each batch. Eucerin catalog shows 77 listings including possible kits/duplicates; current 39 records do not establish complete coverage. LRP coverage still in progress.

## Bioderma / Vichy expansion — 2026-12-15
Added 17 Bioderma and four Vichy provisional size/product records from indexed Al-Dawaa pages; snapshots 1 week to 3 months old. Retained only explicit Was price for Pigmentbio Sensitive Areas 75 ml; other prices remain unknown. No new SKU or formula inferred. Generic sunscreen identities and local packaging pending; kits excluded. No live stock or clinical eligibility verified. Total 334 records, Bioderma 44, Vichy 28. Updated verification backlog. No recommendations enabled.

## CeraVe / Cetaphil expansion — 2026-12-15
Added nine CeraVe and five Cetaphil provisional records from indexed Al-Dawaa listings. Cetaphil Baby four records normalized under approved Cetaphil parent brand; pediatric suitability not established. SKU 102961 recorded for Baby Daily Lotion and existing CeraVe SA 236 ml SKU 238601 reconciled. Single displayed prices not assumed original; new prices left null. Potential overlap of existing Cetaphil intensive 225 g lotion and retailer ultra hydrating 225 g lotion, and 236/250 ml lotion, requires exact SKU reconciliation; not added separately. No confirmed Bright Healthy Radiance listing retrieved. Direct pages for two catalog sources inaccessible; indexed evidence only. Total 348 records: CeraVe 29, Cetaphil 29. Updated verification backlog; recommendations disabled.

## ISISPHARMA / Oilatum expansion — 2026-12-15
Added nine ISISPHARMA provisional listings from indexed Al-Dawaa evidence, four exact product SKUs. Glyco A Medium and Teen Derm Alpha Pure shown sold out in at least one historical snapshot; only explicit Was price 231.15 SAR retained for Medium. 10% is retailer title, not independently confirmed formula. Three existing Oilatum SKUs reconciled; bath bubbles title conflicts with description, no formula adopted. No distinct new Oilatum listing established; catalog facet counts 19 versus 17 records are not evidence of two distinct missing products. No recommendations enabled. Total 357; ISISPHARMA 21, Oilatum 17. Backlog updated.

## Final first-round coverage pass — 2026-12-15
Added 13 Ducray, six Filorga and one Foltene provisional product/size listings based on indexed Al-Dawaa evidence. Priorin: no distinct additional product established; two shampoo SKUs reconciled, plus one Foltene and one Filorga SKU. Nail treatment excluded from current scope. Generic Melascreen and cleansing gel identities need exact SKU reconciliation. Historical original prices only; direct catalog access failed for some brands, so no live stock claim. All 15 approved own/primary brands have received an initial expansion pass, not a complete inventory audit. Total 377 records. No recommendations enabled. Verification backlog updated.

## Own-brand identity and price reconciliation — 2026-12-15
Arola anti-dandruff dry/normal fragrance-free 200 ml exact SKU 250368 reconciled; historical sold-out evidence, active ingredient unknown. Dexpanthenol nipple cream 30 ml title corrected. Five explicit original prices recovered from indexed retailer offers. No new products or clinical claims. Direct product access failed; full INCI still unknown. User will assist only with prices; pause catalog expansion and prioritize non-price evidence. Separate price review CSV created.

## Avène expanded catalog quality pass — 2026-12-15
Ten records linked to official UK/US sources; eight with selected ingredient evidence. Hand cream official lists conflict, shared ingredients only; Hydrance SPF20 not equated with SPF30. Scar gel 25% refers to silicone complex, eye cream niacinamide 6%, cellular renewal cream HA 0.2% and niacinamide 6%. Local label and clinical review pending. No prices or stock changed, no recommendations enabled.

## Avène follow-up official evidence — 2026-12-15
Reviewed nine records using retrieved official UK and US pages; five gained selected ingredient evidence, four related identity evidence only. US A-Oxitive serum discontinued, Saudi status unknown. New XeraCalm formulas not assigned to old products. No new records or price changes. Recommendations disabled.

## Own brands availability-first review — 2026-12-15
20 records checked against indexed Al-Dawaa snapshots: 19 historical sale signals, one historical sold-out signal (Arola fragrance-free moisturizing cream 500 ml). Snapshot ages one week to three months. No live stock confirmed; no whole line confirmed unavailable. Recorded exact source, snapshot age and signal independently of live availability. No recommendation activated.

## Availability review follow-up — 2026-12-15
Reviewed remaining ten own-brand records and six LRP records using indexed retailer evidence. Own: two additional historical cart signals, two historical sold-out signals, six listing-only. Gyn-Phy 200 ml cart signal versus 500 ml sold out, so do not defer whole line. LRP six historical cart signals across Effaclar and Mela B3. Mela B3 cleanser exact SKU 256649 and direct URL reconciled. No live stock verified; no recommendations enabled.

## LRP availability follow-up — 2026-12-15
Six additional historical cart signals (Cicaplast Lips, Lipikar Baume 200/400, Syndet 200/400, Lait Urea 400); Urea 200 historical sold-out. Seven exact SKUs reconciled including Mela B3 serum whose newer cart evidence is retained. Pigmentclar serum and cleanser sold-out snapshots concern unregistered products and cannot establish eye cream or whole-line status. No live stock confirmed; no recommendations enabled. User offers final confirmation; review list grouped by brand and known product name, exact pack.

## LRP indexed availability pass — 2026-12-15
12 further existing records reviewed: six explicit cart signals, one quantity control, one sold-out (Toleriane Ultra Fluid), four listing-only. Hydrating sunscreen SKU 204531 reconciled from exact retailer page. Age Correct tinted SKU 238598 not assigned to ambiguous Age Correct record; variant match pending. Direct page retrieval failed for several URLs; indexed snippets only, no live stock claim. No whole line declared unavailable.

## Eucerin availability evidence — 2026-12-15
Reviewed 11 Eucerin records and reverified Pigmentclar eye identity/SKU from exact indexed page. Three Eucerin historical sold-out signals (AtopiControl acute, illuminating serum, UreaRepair body lotion 5%); seven historical cart/quantity signals, one listing only. No whole line excluded. UreaRepair 5% lotion has potentially distinct variants; no SKU assigned to ambiguous body lotion. Six Eucerin exact SKU identities recorded (including existing face cream SKU). Prior LRP reported findings not independently retrieved in this pass remain pending. No live stock confirmed.

## Eucerin second availability pass — 2026-12-15
14 additional records with explicit indexed cart signals: five Even Pigment Perfector products, three sunscreen variants, UreaRepair hand/foot, Hyaluron-Filler day/night, pH5 lotion/shower oil. Three exact SKUs reconciled via individual pages; three explicit Was prices recorded. pH5 body lotion evidence three months old, remaining cart signals last-week index. No live stock verified, no line excluded. No recommendations enabled.

## Eucerin follow-up retail evidence — 2026-12-15
12 additional Eucerin records reviewed (4 cart signals, 8 listing-only), and refreshed AtopiControl Shower Oil and LRP XL Dry Touch cart evidence. Three SKU identities reconciled; three explicit historical original prices. DermoPure 400 ml cleanser and Q10 48 g not established in retrieved excerpts; remain pending. Daily Hydration SPF15 not equated with plain Daily Hydration. No live availability confirmed.

## Bioderma first availability pass — 2026-12-15
18 existing records reviewed against indexed retailer pages: seven historical sold-out signals, eight explicit cart signals and three quantity-control signals. Eight exact SKU identities reconciled and six historical original prices recorded. Photoderm legacy Spot-Age and tinted Aquafluide sold out last week; XDefense invisible quantity control three weeks ago. Do not exclude the full Photoderm line. No live stock verified; no new records or recommendations.

## Bioderma second availability pass — 2026-12-15
14 further records checked using indexed Al-Dawaa snippets: eight explicit cart signals, six listing-only. Four exact product URLs/SKUs reconciled from individual indexed pages. No live stock or new prices verified. No recommendations enabled.

## Bioderma follow-up — 2026-12-15
Ten previously pending records reviewed and Atoderm Intensive Baume 200 ml refreshed. Two exact SKUs/URLs and four historical original prices reconciled. Sebium H2O 250 ml shown sold out in retailer category fetched today; local live stock still unverified. Hydrabio Hyalu+ Serum 30 ml and Sebium Active Foaming Gel 200 ml remain pending exact evidence. No recommendation enabled. Sources recorded in availability evidence; no new products.

## Vichy direct retailer identity pass — 2026-12-15
14 records assessed, including 12 exact retailer product pages and two category listings. Indexed evidence only; no live stock, price or clinical eligibility changes. Earlier conversational batch not imported without source revalidation. No new products.

## Vichy remaining retail evidence — 2026-12-15
14 remaining records assessed from indexed Al-Dawaa pages: four cart signals, three quantity controls and seven listing-only. Six SKU/product URLs matched; Aminexil Regen Booster name normalized. Explicit historical reference prices for Dry Hair 200 ml (102.91), Oily Hair 200 ml (97.30), Mineral 89 50 ml (149.94), and deodorant variants (77.89) consistent with existing values; no price changes. No live stock or clinical eligibility verified. Vichy 28/28 preliminary retail review, not complete inventory coverage.

## CeraVe retailer identity pass — 2026-12-15
18 existing records matched to indexed Al-Dawaa listings, including nine direct product pages and eight newly reconciled SKU IDs. Listing-only evidence, no live stock or price changes. Generic barrier cream and pump cream 454 g remain distinct pending SKU reconciliation against standard moisturizing cream. No recommendations enabled.

## CeraVe remaining retail evidence — 2026-12-15
Nine more records reviewed; four exact retailer IDs matched, three historical cart signals and six listing-only signals. Pump cream 454 g has separate SKU 245658; generic barrier cream 454 g and moisturizing cream 50 ml remain unresolved. No price, live stock or clinical eligibility changes. 27 of 29 CeraVe records reviewed preliminarily.

## Cetaphil initial retail review — 2026-12-15
22 existing records assessed from indexed retailer pages; seven exact SKU identities reconciled, four Baby listings have quantity controls. Cream 453 g explicit historical Was price 141.45 SAR recorded. Lip balm retailer title 8 g conflicts with recorded 8 ml; no unit reconciliation without label. Remaining seven records pending exact identity/evidence. No live stock or clinical eligibility verified.

## Cetaphil final preliminary retail pass — 2026-12-15
Seven remaining records assessed. Body wash 500 ml historical sold out; two cart signals, one quantity control, three listing-only including candidate Ultra Hydrating Lotion 225 g (SKU 224976, equivalence to existing Intensive Lotion not established). Three exact SKU matches; lip balm SKU 224983 title 8 ml conflicts with description 8 g, unit unchanged. Historical reference prices 111.55 and 34.50 SAR recorded. No live stock or clinical eligibility verified. 29/29 preliminary review including one identity candidate.

## Avène preliminary retailer review — 2026-12-15
13 existing records assessed: two indexed cart signals and 11 listing-only signals; three retailer SKU identities reconciled. Explicit historical original prices for mineral cream 50 ml (148.35 SAR) and adult spray 200 ml (194.35 SAR) recorded. No live stock or clinical eligibility confirmed. No records added or removed.

## Avène second preliminary retailer review — 2026-12-15
15 additional records assessed: four historical sold-out signals (A-Oxitive serum and night cream, Trixera balm and Nutri Fluide lotion), eleven listing-only signals. Three SKU matches (200379, 241176, 220623); three explicit historical original prices refreshed (228.85, 161, 189.75 SAR). No live stock or discontinuation established; no recommendations enabled. No additions or deletions.

## Avène final preliminary retailer pass — 2026-12-15
13 records assessed, including three new SKU identities and five existing SKU reconfirmations (511261 reconfirmed from direct indexed page and separate recent cart listing). Three historical cart signals including XeraCalm 50 ml identity candidate; ten listing-only. Retailer calls 50 ml Soothing Concentrate rather than recorded Soothing Moisturizing Cream; retain identity caveat, do not adopt candidate price. Historical original prices 244.38 and 175.95 SAR recorded. No live stock or clinical eligibility verified. 41/41 preliminary assessments including candidate.

## ISISPHARMA retail pass — 2026-12-15
15 records reviewed from indexed Al-Dawaa evidence; seven new exact SKU matches, six historical pre-discount prices, one sold-out signal (Glyco A 10% superficial peel), other listings or quantity controls. Brand page snapshots three weeks old, no live stock. No new products or clinical changes. Six remaining records pending. No recommendations enabled.

## ISISPHARMA final preliminary retailer pass — 2026-12-15
Six remaining records assessed from direct indexed Al-Dawaa product pages, five newly matched SKUs and one reconfirmation. Two cart signals from last-week indexed offers, three listing-only, one historical sold-out signal for Secalia Ultra Milk 200 ml from two-month-old snapshot. Historical original prices Hydra 117.30 and Sensitive Gel 143.75 from last-week offers supersede older snapshots 112.70 and 140.30; Eye Contour 189.75 from month-old product page. No live stock or clinical eligibility verified. 21/21 preliminary review.

## Oilatum preliminary retailer pass — 2026-12-15
16 existing records matched to indexed Al-Dawaa evidence; five newly reconciled SKU IDs (509439, 509442, 511550, 509447, 511547), one existing SKU rechecked. Last-week direct pages show baby cream 200 g sold out online and intense cream 475 g cart signal, historical Was prices 109.50 and 249.90 SAR respectively. Other 14 listing-only. Bath Bubbles 300 ml remains pending: indexed page SKU 511412 title conflicts with URL and existing SKU 509446; no merge or assignment. Brand page direct retrieval failed. No live stock, formula or clinical eligibility changes.

## Filorga follow-up retail evidence — 2026-12-15
Nine of the final eleven records matched by exact product name/size in indexed Al-Dawaa listings: NCEF-Shot 15 ml (SKU 237921, https://www.al-dawaa.com/ar/p/237921/filorga-ncef-shot-anti-aging-serum-15-ml), Time Filler Cream-Gel 50 ml (243750, https://www.al-dawaa.com/ar/p/243750/filorga-time-filler-cream-gel-types-of-wrinkles-50-ml), Time Filler Intensive Serum 30 ml and Hydra-Hyal Cream 30 ml (https://www.al-dawaa.com/en/skin-care/skin-concerns/anti-wrinkles/c/200102?currentPage=1), Hydra-Hyal Serum 30 ml (243748, https://www.al-dawaa.com/en/p/243748/filorga-hydra-hyal-hydrating-plumping-serum-30-ml), Lift Designer 30 ml, Neocica 40 ml and UV Bronze 40 ml (https://www.al-dawaa.com/en/banners/care-today/c/5501289?currentPage=1&page=6 and https://www.al-dawaa.com/en/c/5508000?currentPage=9), Lift Mask 1 pc (234263, https://www.al-dawaa.com/ar/p/234263/filorga-lift-mask-ultra-lifting-anti-aging-sheet-1-pc; historical add-to-cart signal, snapshot last month). Other matches listing-only; no live stock confirmation. Optim Eye Lash & Brow and Hydra-Filler remain pending in this pass. Potential missing Scrub & Mask 55 ml SKU 231483 (https://www.al-dawaa.com/ar/p/231483/filorga-scrub-mask-exfolianting-55-ml), and Hydra AOX 30 ml SKU 243747 (https://www.al-dawaa.com/ar/p/243747/filorga-hydra-aox-serum-intensive-anti-oxidant-30-ml) flagged for coverage reconciliation, not added. Findings recorded here only; products.json and backlog not updated in this pass. No clinical recommendations enabled.

## Filorga final two and Ducray initial retail review — 2026-12-15
Filorga Optim Eye Lash & Brow 13 ml historical sold-out signal; Hydra Filler 50 ml historical cart signal, both last-week indexed Al-Dawaa pages. Ten Ducray records reviewed: Kelual DS, two Squanorm shampoos, Anaphase, Dexyane, Kertyol PSO balm/shampoo/concentrate, Nutricerat mask and Melascreen protective cream (ten records in total). Squanorm anti-dandruff, Nutricerat mask and Melascreen protective cream have historical cart signals; others listing-only. Anaphase + suffix and Squanorm exact variant require local label confirmation. Twelve records updated in products.json; no new products, prices or clinical changes; 377 records, recommendations disabled. Earlier Filorga audit-only findings still require structured transfer and backlog refresh. No live stock verified.

## Ducray final preliminary retail pass — 2026-12-15
Remaining 13 records matched to last-week indexed Al-Dawaa brand page https://www.al-dawaa.com/ar/brands/ducray/c/990785 with historical cart signals; exact SKU 509747 Kertyol cleansing gel and 202272 tonifying gel reconciled via direct pages. Potential missing Dexyane Cleansing Gel 400 ml listed at https://www.al-dawaa.com/ar/brands/ducray/c/990785?currentPage=1, pending coverage reconciliation; not added. 23/23 preliminary review, no live stock or clinical eligibility confirmed. Total 377, no prices changed. Backlog refresh and prior Filorga structured transfer pending.

## Foltene and Priorin preliminary retail review — 2026-12-15
13 exact records matched in indexed retailer sources, 6 historical cart signals and 7 listing-only. Foltene men energizing shampoo 200 ml remains unresolved; women's shampoo SKU 222693 is a distinct potential coverage gap, not assigned to men's variant or added. Eyelash serum 240848 listing includes pharmacy availability enquiry, not proof of stock or sold-out. Priorin all five records matched; spray SKU 103442 and women's Foltene 24 ampoules SKU 240851 reconciled. No live stock, price or clinical changes; 377 records, recommendations disabled. Earlier Filorga structured transfer and backlog refresh pending.

## Final cleanup evidence revalidation — 2026-12-15
Revalidated 16 Filorga listings against https://www.al-dawaa.com/ar/our-selection-for-you/filorga-offers/c/5502462 (two-week indexed snapshot), including exact individual SKU 220608 and 243749 with historical cart signals. Bioderma Hydrabio Hyalu+ 30 ml and Sebium Active Foaming Gel 200 ml matched to last-week brand category pages 2 and 3 respectively. Eighteen previously missing structured evidence entries added; 15 remain missing. Backlog synchronized. No price or clinical changes; no live stock verified; no additions or deletions. Recommendations remain disabled.

## Final retail identity cleanup — 2026-12-15
11 previously missing indexed listing records resolved, six new SKUs and one existing Oilatum SKU reconfirmed. CeraVe barrier cream 251942 distinct retail SKU from standard 236750 and pump 245658; retain separately, formula equivalence unknown. Age Correct untinted 238597 matched; tinted 238598 is coverage candidate pending reconciliation. Oilatum 509446 exact listing reconfirmed, potential 511412 overlap unresolved. All signals listing-only, no live stock verified. Four records still lack structured retail evidence. Catalog 377; backlog synchronized; recommendations disabled.

## Coverage reconciliation — 2026-12-15
Added four distinct exact indexed Al-Dawaa SKUs 231483, 243747, 238872, 222693; no existing SKU or exact name match. Women's Foltene shampoo not substituted for unresolved men's record. User-confirmed tinted Age Correct SKU 238598 from previous commit synchronized into backlog. Indexed listing evidence only for new four; no live stock or clinical claims. Catalog and backlog 382, recommendations disabled.
