# Zuvia Catalogue Realignment — Plan

**Source feedback (Praful):** "We might need to increase the number of product categories. Check if we need to add more products and their tags." Reference: https://docs.livedemos.adobe.com/aep/zuvia-retail (and its companion *Live Demo Scenario* page).

**Goal:** Make the Zuvia EDS site sell what the Zuvia brand actually sells in the AEP demo (bags, travel, luxury, wallets, gift cards), with ~100 products tagged so that web events line up with the AEP sandbox `public-zuvia`, its audiences, Customer AI and CJA.

---

## 1. Findings

### 1.1 What the AEP reference says Zuvia is

| Item | Reference |
|---|---|
| Brand | Backpacks, ladies' bags, handbags, satchels, sling & cross-body bags, luxury backpacks, travel bags, wallets and accessories |
| Catalogue | **100 products** across **Women, Men, Travel, Luxury, Gift Cards** |
| Sub-categories seen in data | "Men - Backpacks" is a top-viewed page; sub-category dimension "not yet populated" in CJA |
| Other top pages | **Find a Store**, **Shipping & Returns** |
| Loyalty | **Zuvia Circle**, with tiers Zuvia Circle Plus / Family Circle+, Atelier, Elite |
| Audiences that depend on catalogue | Luxury Backpack Enthusiast, Interested in luxury products, Gifting Shoppers, Complete-the-Look Gap, Men / Women exclusive prospect |
| Customer AI | "Likelihood to purchase **Luxury** Products" |
| Event types | productViews, productListAdds, saveForLaters, checkouts, purchases, productReturns, web.registration, loyaltyClub.joined, store visits, bot/call-center |
| Stories | Save a handbag for later, BOPIS (buy online, collect in store), store return, chatbot escalation, join Zuvia Circle |

### 1.2 What the site has today (feed `productsListByPath` on `/content/dam/zuvia/en/fragments/products`)

**54 products — an athleisure + skincare catalogue, not a bag brand.**

| Tag | Count | Notes |
|---|---|---|
| `zuvia:women/tops`, `/bottoms`, `/jackets` | 10 | Apparel |
| `zuvia:men/tops`, `/bottoms`, `/jackets` | 10 | Apparel |
| `zuvia:shoes` | 8 | Not in reference |
| `zuvia:skincare` | 12 | Not in reference |
| `zuvia:spring-collection` | 6 | Apparel/seasonal |
| `zuvia:accessories` | 8 | Only **4 bags** (Crossbody, Tote, Backpack, Duffel) + sunglasses, cap, watch, bottle |
| Travel / Luxury / Gift Cards | **0** | Missing entirely |

Other gaps found in the site test (2026-12-14):
- `fall-collection`, `winter-collection`, `summer-collection` folders are empty → 6 pages show "No products found".
- `gear`, `gear-products`, `yoga`, `yoga-products`, `blog` still read `/content/dam/luma3/...` (Luma products on Zuvia).
- Loyalty is branded **Zuvia+** (`/en/zuvia-plus`, checkout label "Zuvia+ Loyalty Program"); the reference brand is **Zuvia Circle**.
- Registration's Zuvia preference fields are **shoe size / shirt size / favourite colour** — apparel questions for a bag brand.

### 1.3 How the code uses the catalogue (no code change needed to add products)

- Product = Content Fragment with `sku`, `name`, `price`, `description`, `category` (tags), `damImageURL`.
- `category-products-lister` loads a **folder** (recursive) and optionally filters by **tags** (`cqTags`).
- `product-detail` loads by `productId`; "You may also like" = same tag.
- Cart / order summary / dataLayer show the tag as `Women / handbags` (the `zuvia:` prefix is stripped).
- So: **new folders + tags + CFs + pages = new categories.** Code only changes for loyalty naming and registration preferences.

**Answer to Praful: yes.** We need ~100 products (currently 54, of which only 4 are on-brand), 5 top categories (3 missing), and a sub-category tag tree.

---

## 2. Decisions needed (before building)

| # | Question | Recommended default |
|---|---|---|
| D1 | Can we get the **real 100-product catalogue** (SKU, name, category, price, image URL) from the AEP sandbox `public-zuvia` product/catalogue dataset? | **Yes — ask Praful/the AEP demo team.** Matching SKUs and categories means site events join the sandbox data, Customer AI and the luxury/gifting audiences. If unavailable, use the draft sheet `docs/zuvia-catalog/products-draft.csv`. |
| D2 | What happens to the 50 off-brand products (apparel, shoes, skincare)? | **Unpublish, don't delete.** Remove from nav and pages; keep CFs in AEM for rollback. |
| D3 | Rename loyalty **Zuvia+ → Zuvia Circle** (with tiers)? | **Yes**, to match AEP audiences and journeys. |
| D4 | Gift cards: fixed denominations as normal products? | **Yes** — 8 SKUs ($25/50/100/250, digital and physical). No new checkout logic. |
| D5 | Product images: source? | Use AEP catalogue image URLs if D1 supplies them; else generate a consistent set (e.g. Firefly) and upload to DAM. |
| D6 | Keep seasonal collection pages? | Keep the pages, refill them with bags using secondary tags `zuvia:collection/spring` etc. |

---

## 3. Target taxonomy (AEM tags, namespace `zuvia`)

Top level mirrors the AEP categories exactly; second level is the sub-category CJA is missing.

```
zuvia:
├── women/          handbags · satchels · totes · sling-crossbody · backpacks · wallets
├── men/            backpacks · sling-crossbody · messenger-briefcases · wallets · accessories
├── travel/         travel-bags · travel-backpacks · luggage · travel-accessories
├── luxury/         luxury-backpacks · luxury-handbags · small-leather-goods
├── gift-cards
└── collection/     spring · summer · fall · winter · new-arrivals · bestsellers   (secondary, cross-cutting)
```

Draft product split (100):

| Top | Sub-categories (count) | Total | Price band |
|---|---|---|---|
| Women | handbags 7, satchels 5, totes 4, sling-crossbody 6, backpacks 4, wallets 4 | 30 | $32–158 |
| Men | backpacks 7, sling-crossbody 5, messenger-briefcases 5, wallets 5, accessories 3 | 25 | $24–168 |
| Travel | travel-bags 6, travel-backpacks 5, luggage 4, travel-accessories 5 | 20 | $18–268 |
| Luxury | luxury-backpacks 6, luxury-handbags 6, small-leather-goods 5 | 17 | $95–640 |
| Gift Cards | digital ×4, physical ×4 | 8 | $25–250 |

The full draft list is in [`docs/zuvia-catalog/products-draft.csv`](../../zuvia-catalog/products-draft.csv). SKU scheme: `ZW-` women, `ZM-` men, `ZT-` travel, `ZL-` luxury, `ZG-` gift cards, so new SKUs never clash with today's `ZV-*`. **If D1 delivers the AEP list, replace this sheet with it — AEP SKUs win.**

Existing on-brand products to re-tag rather than recreate: `ZV-A01` Crossbody Bag → `women/sling-crossbody`, `ZV-A02` Canvas Tote → `women/totes`, `ZV-A03` Everyday Backpack → `men/backpacks`, `ZV-A04` Gym Duffel → `travel/travel-bags`. (If kept, drop the matching draft rows so the total stays 100.)

---

## 4. Implementation

### Phase 0 — Inputs (Praful / AEP team) · blocks everything else
1. Answer D1–D6.
2. Get the catalogue export (or approve the draft CSV).
3. Get or approve product images (100 + 5 category heroes).

### Phase 1 — AEM taxonomy and storage (author)
1. **Tags:** Tools → Tagging → `zuvia` namespace: create the tree in §3. Publish the tags.
2. **DAM folders:**
   - CFs: `/content/dam/zuvia/en/fragments/products/{women,men,travel,luxury,gift-cards}` (`women` and `men` exist).
   - Images: `/content/dam/zuvia/en/images/products/{women,men,travel,luxury,gift-cards}`.
3. Make sure the product CF model is allowed on the new folders (folder Properties → Policies / Cloud Configuration, same as `accessories`).

### Phase 2 — Products
1. Upload images (`<sku>.jpg`) to the image folders; check the Dynamic Media delivery URL resolves.
2. Create 100 CFs (model = current product model): `sku`, `name`, `price`, `description`, `category` tag, `damImageURL`.
   - **Option A, manual:** CF editor, about 3–4 hours for 100.
   - **Option B, scripted (recommended):** a small Node script that reads the CSV and calls the AEM Sites OpenAPI (`POST /adobe/sites/cf/fragments`), authenticated with a developer token from the Developer Console that the user supplies as an environment variable. I write and dry-run it on 2 rows first; the user runs it with their token.
3. Re-tag `ZV-A01`–`ZV-A04`; unpublish off-brand CFs (D2).
4. Publish the CFs and images. **Check:** the feed `…fetch-product-information?endpoint=productsListByPath&environment=p35437-e2207568&_path=/content/dam/zuvia/en/fragments/products` returns 100 on-brand items.

### Phase 3 — Pages and navigation (Universal Editor)
Follow the existing pattern: `/en/<cat>` landing page (hero + lister + cards) and `/en/<cat>-products` full listing page.

| Action | Pages |
|---|---|
| Re-point lister folder/tags | `women`, `women-products`, `men`, `men-products`, `accessories*` (→ wallets & accessories) |
| **New** category pages | `travel`, `travel-products`, `luxury`, `luxury-products`, `gift-cards` |
| **New** sub-category pages (lister + `cqTags`) | e.g. `men-backpacks` (top AEP page), `women-handbags`, `luxury-backpacks`, `travel-luggage` — one per sub-category used in campaigns |
| **New** service pages (top-viewed in AEP) | `find-a-store`, `shipping-returns` |
| Fix | `fall/summer/winter-collection` + `styling-tips-*`: switch to the products folder + `zuvia:collection/<season>` tag |
| Remove Luma sources | `gear*`, `yoga*`, `blog`: re-point to Zuvia folders or unpublish |
| Retire | `shoes*`, `skincare*` (unpublish; remove from nav) |
| Loyalty | `zuvia-plus` → `zuvia-circle` (tiers: Circle, Circle Plus/Family, Atelier, Elite); unpublish `luma-plus` |
| Home | Hero and cards: bags, travel, luxury, gift cards |
| Nav (`/en/nav`) | WOMEN · MEN · TRAVEL · LUXURY · GIFT CARDS |
| Footer | Add Find a Store, Shipping & Returns, Zuvia Circle |

### Phase 4 — Code (small, branch `zuvia-catalog`)
1. `checkout-shipping.js`: `ZUVIA_LOYALTY_LABEL` → "I want to join Zuvia Circle".
2. `create-account.js` Zuvia fields: replace shoe size / shirt size with **preferred category** (Women/Men/Travel/Luxury), **bag style** (backpack/handbag/crossbody/travel), and keep **favourite colour**. Hand-edit `_create-account.json` / `component-models.json` if any model field changes (no `build:json`).
3. Optional: secondary `zuvia:collection/*` tags shouldn't show in the cart category text — keep only the first `women|men|travel|luxury|gift-cards` tag in cart/order summary formatting.
4. No change needed for listers, product page, cart or dataLayer: they are tag/folder driven.

### Phase 5 — Analytics alignment (with the AEP team)
1. dataLayer `productListItems[].productCategories` / `category` emits `Women / handbags` style values: confirm the AEP schema expects top category + sub-category (fills the missing CJA sub-category).
2. Confirm SKUs match the sandbox (D1) so Customer AI "Luxury" and the Luxury Backpack Enthusiast / Gifting audiences fire from site events.
3. Rename the join-us form action `join-luma-plus-action` → `join-zuvia-circle-action` (authoring) and turn on the consent checkbox.

### Phase 6 — Verify
- Feed returns 100 products; tag counts match §3.
- Every nav category and sub-category page lists products; no "No products found".
- Product page → add to cart → checkout → order summary shows `Travel / luggage` style categories with no prefix.
- No page reads `/content/dam/luma3`.
- Loyalty text says Zuvia Circle across checkout, registration and the loyalty page.
- Rerun the whole-site check (all pages + forms) as on 2026-12-14.

---

## 5. Effort and order

| Phase | Owner | Effort |
|---|---|---|
| 0 Inputs | Praful / AEP team | Depends on access |
| 1 Tags + folders | Author | 1 h |
| 2 Products (scripted / manual) | Dev + author | 2 h / 4 h, plus images |
| 3 Pages + nav | Author (UE) | 4–6 h |
| 4 Code | Dev (Claude) | 1–2 h, plus review |
| 5 Analytics check | AEP team | 1 h |
| 6 Verify | Dev (Claude) | 1 h |

Phases 1 and 4 can run in parallel with Phase 0. Phases 2–3 wait for D1 (otherwise they rebuild with the draft and may redo SKUs later).
