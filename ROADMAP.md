# DermaCheck — Development Roadmap
Approved by Hossam on 2026-12-15. Requirements below are approved, not implemented unless explicitly marked.

## Mission
Fast. Evidence-Based. Practical. — مساعد صيدلاني سريع وعملي ومبني على الأدلة، وليس أداة تشخيص طبي معتمدة.
Scope: Skin, Hair, Body, Sweat & Odor; supplements integrated when scientifically justified. Static PWA, no customer health data persistence, accounts, analytics or AI API.

## Baseline
- UI prototype V0.6.1; catalog V0.7.10.
- 43 approved brands, 261 provisional product/size listings from 15 own/primary brands, 129 candidate regular prices, zero recommendation-ready products.
- Brand policy in data/brands.json; catalog in data/products.json. Stock is not live; incomplete extraction and historical prices require verification.
- GitHub Pages is the primary test host while Vercel deployment is limited.

## 1. Scientific accuracy and safety
- [ ] Review course lectures against current applicable clinical guidance (e.g. AAD, DermNet, PubMed, Cochrane, SFDA, manufacturer labels and NIH ODS where relevant). Course and retailer claims alone are insufficient.
- [ ] Version and cite every decision rule with source, date, population, evidence strength and uncertainty; separate ingredient evidence from evidence for the specific formulation.
- [ ] Clinical assessment based on branching questions, active ingredients, concentrations, vehicle and relevant history; avoid definitive diagnosis and unsupported numerical confidence scores. Explain missing answers and uncertainty.
- [ ] Safety checks appropriate to the condition: age, pregnancy/lactation, allergies, comorbidities, medicines, existing products, contraindications, interactions and red flags; refer when warranted, including in quick mode. No unsafe recommendation if required answers are missing.
- [ ] Supplements only for justified indications, with dose, duration, contraindications, duplication and interactions checked.
- [ ] Independent qualified clinical review before real-world pilot; no claim of medical approval.

## 2. Assessment speed and UX
- [ ] Quick Recommendation target 30–60 seconds, roughly 4–7 relevant questions; Full Assessment target 2–3 minutes. These are test targets, not safety limits.
- [ ] Adaptive branching; avoid redundant or irrelevant questions. Back button visible but disabled on first question; restore previous choice and invalidate downstream answers when going back (existing behavior to regression-test).
- [ ] Preserve simple Egyptian Arabic, current visual identity, compact UI and accessibility; avoid unnecessary redesign.

## 3. Smart routine and commercial matching
- [ ] Generate morning/evening/weekly routines only as appropriate, with frequency, duration, gradual introduction, sequencing and compatibility checks; avoid duplicate ingredients, irritation, unnecessary products and excessive routines.
- [ ] Purchase priorities: Essential / Recommended / Optional; prioritize actual need, not basket size.
- [ ] Existing Products: assess products already owned; no replacement if suitable.
- [ ] Budget Mode: respect budget as a constraint, offer affordable suitable alternatives and never trade off safety.
- [ ] Why This Product?: concise rationale in each sales card; expanded scientific detail on demand.
- [ ] What to Avoid: individualized contraindicated or unsuitable ingredients and practices.
- [ ] Follow-up Advice: evidence-based expected improvement window, reassessment and referral triggers.
- [ ] Sales Talk: short accurate customer explanation, no exaggerated claims.
- [ ] Product cards: name/image where permitted, size, SKU, regular price, rationale, usage, relevant warnings, priority, alternatives, scientific details and retailer link.
- [ ] Eligibility order: safety and clinical suitability, then availability and budget feasibility; own/primary/alternative preference only among comparably suitable options. Never substitute a worse clinical match for a sales target. If stock unknown, clearly flag and ask pharmacist to confirm rather than claiming availability.
- [ ] Own brands Arola and Dexpanthenol; packaging logo rule requires actual packaging verification (not website watermark). Use approved brand list; no expansion without user approval. Products can belong to multiple sections.

## 4. Product data and maintenance
- [ ] Pause alternative-brand extraction. Audit and enrich all own/primary listings first, starting with Arola and Dexpanthenol; reconcile earlier partial catalogs and exact SKUs. See [Product Quality Audit](data/QUALITY_AUDIT.md). Resume alternative extraction only after user approval.
- [ ] Al-Dawaa is commercial source, manufacturer/clinical references for scientific enrichment. No scraping bypass or unlicensed copying of images.
- [ ] Record original pre-discount SAR price only, with source and verification date. Leave unknown blank; historical candidates clearly flagged, not presented as current.
- [ ] Record stock check date and scope; verify current availability before sales, link to retailer ("عرض على الدواء"). Offline data cannot claim live inventory.
- [ ] Exclude unavailable items from sales recommendation; retain scientifically reviewed records for temporary outages. Exclude brands with confirmed fully unavailable relevant ranges; honor explicit exclusions in brand registry.
- [ ] Review price/stock periodically and formulation on change; add new products after review and remove discontinued products from active matching. Exact cadence to be chosen after testing.
- [ ] Keep size variants distinct until formulation equivalence confirmed. Missing ingredients/concentrations remain unknown. RecommendationReady requires documented commercial/clinical review and eligibility safeguards.
- [ ] Persist each verified batch to GitHub, validate schema, unique IDs/SKUs where known, source provenance and no accidental enabling.

## 5. Testing and launch gates
- [ ] Phase 1: at least 100 synthetic cases covering common conditions, red flags, pregnancy, children, sensitivity, medicine interactions, supplement duplication, incomplete answers, edits, unavailable products, budget and conflicting priorities. Independent review, automated regression tests and documented expected outcomes.
- [ ] Phase 2: personal pharmacist testing against independent judgment, initially synthetic or non-clinical workflow testing; do not rely on prototype alone.
- [ ] Phase 3: limited pilot with 5–10 pharmacists for one month after safety review and necessary employer/regulatory approvals; no collection of identifiable health data.
- [ ] Measure median assessment time, completion, clinical agreement, referral appropriateness, unsafe/missed recommendations, usability, pharmacist satisfaction, service quality and sales effects without incentivizing unnecessary purchases.
- [ ] Target 100% source coverage for clinical rules; zero unresolved critical safety defects before pilot; verify PWA offline behavior and mobile layout.
- [ ] Assess applicable Saudi regulatory requirements and employer permission before clinical/commercial rollout. Do not present as an approved diagnostic device.

## 6. Out of scope for now
AI chatbot, photo diagnosis, patient accounts or stored health data, unrelated sections, product count for its own sake, repeated cosmetic redesign, unsupported medical claims. No clinical recommendations until validation gates are satisfied.

## Delivery sequence
1. Catalog foundation and brand policy (done; extraction partial).
2. Own/primary product verification and enrichment (priority now); alternative extraction paused.
3. For each course topic: evidence review → adaptive questions → safety rules → routine → product matching → sales cards → tests. Implement in validated increments.
4. Integrate existing-products, budget, rationale, avoid and follow-up features into results.
5. Regression, independent review, personal testing, then approved pilot.
6. Maintain the catalog and evidence rules after release.

## Manufacturer-first source policy — approved 2026-12-15
For product identity, formulation, disclosed concentrations, labeled indications and directions, prioritize the official Saudi/Middle East manufacturer site, then the official global site with market differences flagged. Confirm local packaging/label when formulations conflict or exact variant matching is uncertain; the actual local label takes precedence for the marketed formulation. Use independent clinical guidelines and evidence to evaluate efficacy, safety and matching rather than treating manufacturer marketing as proof. Use SFDA for regulatory identity and Al-Dawaa primarily for commercial SKU, listed sizes, regular price and availability. Keep missing values unknown, date and cite each source, do not assume regional equivalence or live stock. Own-brand label gaps remain open. Alternative brands remain paused; recommendations remain disabled pending review.

## Catalog coverage expansion — approved 2026-12-15
Expand all 15 approved own/primary brands using Saudi Al-Dawaa listing evidence, before alternative brands. Baseline 288 records. Compare product names, sizes and SKU to avoid duplicates; retain provisional candidates, flag historical prices and stock, verify manufacturer formulation and local packaging before eligibility. Track each brand's expansion in data/QUALITY_AUDIT.md. No target count or claim of complete coverage without evidence.

## Quality-first priority — 2026-12-15
Pause catalog expansion at 377 records. Agent researches identity, SKU, formulation, local labels, safety and clinical evidence; user assists only with prices. Keep unresolved non-price fields in verification backlog, never invent them. Separate price review list; prioritize missing prices. No clinical enabling.

## Availability-first gate — approved 2026-12-15
Supersedes earlier formulation-first sequencing within quality review. Verify Saudi Al-Dawaa sale availability by brand, product line, exact SKU and pack size before prioritizing clinical enrichment. Prioritize verified available items; temporarily defer lines where all known variants are confirmed unavailable, without inferring unlisted variants or permanent discontinuation. Historical sold-out snapshots and inaccessible pages remain unverified for live stock. Retain unavailable and unknown records, exclude them from recommendations; discontinuation requires market-specific evidence. Store dated evidence and distinguish available, temporarily out of stock, discontinued, and unverified. User assists only with regular prices. No recommendation activation until commercial and clinical gates pass.
