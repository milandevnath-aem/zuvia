# Zuvia Theme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add Zuvia as a new, independent brand theme (`zuvia-theme`) beside Luma, Halliby, Carvelo and the others, with its own stylesheet, its own block checks, its own registration variant, and its own loyalty program.

**Architecture:** Zuvia is a **sibling** of Luma, not an extension of it. `zuvia-theme.css` starts as a copy of `luma-theme.css` (as a starting point only) and holds **every** Zuvia style override, including the ones Luma keeps in shared files. Where shared JS blocks need brand behaviour, Zuvia gets its **own** check (`isZuvia…`) next to the other brands' checks, following the existing Halliby/Frescopa pattern. No Zuvia value is ever added into a Luma condition, variable or regex. Model JSON lives in `models/` and `blocks/*/_*.json`. **Never run `npm run build:json`.** Every model change is made by hand in both the source file and the root `component-models.json`.

**Tech Stack:** AEM Edge Delivery Services (xwalk / Universal Editor), vanilla JS + CSS, `merge-json-cli`, ESLint/Stylelint via husky pre-commit.

**Spec:** the user's 8-point Zuvia brief (this conversation, 2026-12-14), the "ENT Toolkit" Zuvia brand frame, and these follow-up decisions: Luma code is not removed; Zuvia has its own loyalty program and takes the default (non-`luma3`) analytics path; Zuvia has its own files and is not embedded in Luma.

## Global Constraints

- Theme class: `zuvia-theme`. Dropdown label: `Zuvia Theme`. Registration variant: `zuvia` / `Zuvia`.
- **Independence rule:** never add `zuvia` to an existing Luma check (`luma-theme`, `isLumaVariant`, `luma3`, `luma:` regex, `.luma-theme` selectors). Zuvia gets its own line, constant, branch or file.
- **Luma is untouched:** no Luma line is removed, reworded or reordered. `git diff` on any shared file shows only added lines, plus the one-line condition edits listed in the File Map.
- All Zuvia CSS goes in `styles/industry-specific/zuvia-theme/zuvia-theme.css`. Shared CSS files (`styles.css`, `header.css`, `checkout-shipping.css`) get **no** Zuvia selectors, apart from the one `@import`.
- Palette (sampled, confirm in Figma): Black `#000000`, Butter yellow `#FBFAA6`, Sky blue `#A8CAE7`, Purple `#574DC6`, Light grey `#F5F5F5`. Roles: black = text + header; purple = links, CTAs, hovers; light grey = section + footer backgrounds; sky blue + butter yellow = hero/banner accents.
- Fonts: out of scope (keep the `Adobe Clean` stack inherited from the copy).
- Category prefix: `zuvia:`, stripped case-insensitively by a separate `.replace()`. The Luma regex stays as it is.
- Loyalty: Zuvia's own. Checkbox field `zuviaLoyalty`, consent sent as `loyaltyConsent` (the same default key as the non-Luma brands), label `I want to join Zuvia+ Loyalty Program`. The Zuvia dataLayer `projectName` must never be `luma3`.
- Do not touch: `createLumaProductImagePicture` (`scripts/aem.js`), the logo path `/content/dam/zuvia/en/images/zuvia-logo.png`, other themes.

## Review Focus

1. **Luma regression.** A `luma-theme` page must render and behave exactly as today, including registration fields, the checkout loyalty key `joinLumaLoyaltyConsent`, and categories. Checked in Task 6.
2. **Duplicate form field ids.** `create-account` keeps every variant's fields in the form and hides the inactive ones with `is-hidden` (`create-account.js:14`). Zuvia fields must use ids and names that no other field uses, or they will collide with Luma's hidden `shoeSize`, `shirtSize` and `favoriteColor`. Pinned in Task 4.
3. **Mixed-case or repeated prefixes.** `Zuvia:women/tops` and `zuvia:women/tops,zuvia:shoes` must show no prefix. Pinned in Task 3.
4. **No dataLayer placeholder.** The live `placeholders.json` has no `datalayer` or `launch` row (checked 14 Dec 2026). Cart, PDP, checkout and order summary must work with `window.dataLayer = {}`. Checked in Task 5.
5. **Theme switch in UE.** Choosing "Zuvia Theme" must put `zuvia-theme` on `<body>` both in UE and on aem.page. Checked in Task 1.

---

## File Map

| File | Change | Task |
|---|---|---|
| `styles/industry-specific/zuvia-theme/zuvia-theme.css` | **Create.** Copy of luma-theme.css, Zuvia palette, plus Zuvia's TopRibbon, header-nav and checkout-button rules | 1, 2 |
| `styles/styles.css:12-22` | add one `@import` line (only shared-CSS change) | 1 |
| `models/_page.json`, `models/_component-models.json` | add "Zuvia Theme" option | 1 |
| `blocks/cards/cards.js:233`, `blocks/carousel/carousel.js:109` | add a **separate** Zuvia breakpoint branch | 2 |
| `blocks/header/header.js:573-578` | add a `zuvia-theme` line to the multi-brand cart-header list (same as Halliby) | 2 |
| `blocks/cart/cart.js:580`, `blocks/order-summary/order-summary.js:142` | add a **separate** `.replace(/zuvia:/gi, '')` | 3 |
| `blocks/create-account/_create-account.json` | add `Zuvia` option | 4 |
| `blocks/create-account/create-account.js` | `isZuviaVariant` + its own fields | 4 |
| `blocks/create-account/create-account.css` or `zuvia-theme.css` | Zuvia field styling | 4 |
| `blocks/checkout-shipping/checkout-shipping.js:188-202, 231, 397-398` | Zuvia loyalty field, key and label when `zuvia-theme` | 5 |
| `component-models.json` | hand-edited, same change as the source model | 1, 4 |

**Not changed:** `header.css`, `checkout-shipping.css`, the `styles.css` TopRibbon rules, `_checkout-shipping.json`, `join-us.js`, the `luma3` check in `create-account.js:515`, and all Luma variables and regexes.

---

## Task 0: Setup

- [x] **Step 1: Branch.** Created `zuvia-theme` 14 Dec 2026. **Implementers commit only and never push.** Pushing (which deploys the branch preview) waits for the user's OK; the browser checks run after that push. Preview at `https://zuvia-theme--zuvia--milandevnath-aem.aem.page/`.
```powershell
git checkout -b zuvia-theme
```
- [x] **Step 2: No `npm ci`.** Don't install. `npm ci` runs `prepare` (husky), which turns on `.husky/pre-commit.mjs`, and that hook runs `npm run build:json` whenever a `_*.json` model is staged. That would break the no-build rule. Hooks are currently off (`core.hooksPath` unset).
- [x] **Step 3: Checks without lint.** ESLint and Stylelint aren't installed. Instead, check every edited JS file with `node --check <file>`, every JSON file with `node -e "JSON.parse(require('fs').readFileSync('<file>','utf8'))"`, and CSS by brace balance plus a browser check.

---

## Task 1: Zuvia stylesheet + theme option

**Files:** create `styles/industry-specific/zuvia-theme/zuvia-theme.css`; modify `styles/styles.css:12-22`, `models/_page.json`, `models/_component-models.json`, `component-models.json` (all hand-edited).

**Interfaces:**
- Produces: body class `zuvia-theme`, and these variables on `body.zuvia-theme`: `--main-accent-color: #574DC6`, `--link-hover-color: #574DC6`, `--light-color: #F5F5F5`, `--zuvia-sky: #A8CAE7`, `--zuvia-butter: #FBFAA6`.

- [ ] **Step 1: Copy.** Copy `luma-theme.css` to `zuvia-theme/zuvia-theme.css` and replace `luma-theme` with `zuvia-theme` everywhere (185 hits). Then `grep -c luma-theme` on the new file returns `0`. From here on the file belongs to Zuvia, and later Luma edits will not flow into it.
- [ ] **Step 2: Palette.** In the root `body.zuvia-theme {}` block:
  - set `--main-accent-color` and `--link-hover-color` to `#574DC6`
  - set `--light-color` to `#F5F5F5`
  - add `--zuvia-sky` and `--zuvia-butter`
  - replace the other 2 hard-coded `#3273DE` with `var(--main-accent-color)`
- [ ] **Step 3: Footer background.** Split the `body.zuvia-theme header .nav-wrapper, body.zuvia-theme footer` rule so the footer uses `var(--light-color)` and the header stays `#ffffff`.
- [ ] **Step 4: TopRibbon, Zuvia's own copy.** Append to `zuvia-theme.css` (values copied from `styles.css:2566-2573`; leave `styles.css` alone):
```css
body.zuvia-theme .TopRibbon { display: flex; justify-content: center; background-color: #fafafa; }
body.zuvia-theme .TopRibbon .TopRibbon__image { height: 30px; }
```
- [x] **Step 5: Hero. Ruled (a), 14 Dec 2026:** no hero change in this plan.
- [ ] **Step 6: Import.** In `styles/styles.css`, add this after line 22 (last theme import), so Zuvia sits after the existing brands:
```css
@import url('./industry-specific/zuvia-theme/zuvia-theme.css');
```
- [x] **Step 7: Theme option. Done 14 Dec 2026.** In `models/_page.json` and `models/_component-models.json`, append to the theme `options` list:
```json
{ "name": "Zuvia Theme", "value": "zuvia-theme" }
```
- [x] **Step 8: Root model.** Hand-add the same option to `component-models.json`, then check all 3 files parse with `node -e "JSON.parse(...)"`. **Done 14 Dec 2026, together with Step 7.**
- [ ] **Step 9: Lint, commit.**
```powershell
git add styles models component-models.json
git commit -m "feat(theme): add zuvia-theme stylesheet and theme option"
```
- [ ] **Step 10: Verify.** On the branch preview, run `document.body.className = document.body.className.replace('luma-theme','zuvia-theme')` in the console, then check:
  - `getComputedStyle(document.body).getPropertyValue('--main-accent-color').trim()` returns `#574DC6`
  - the footer background is `rgb(245, 245, 245)`
  - the TopRibbon background is `rgb(250, 250, 250)`

  In UE, "Zuvia Theme" appears in the Page properties Theme dropdown.

---

## Task 2: Zuvia in shared blocks (header, image sizes, checkout button)

**Files:** `blocks/cards/cards.js:233`, `blocks/carousel/carousel.js:109`, `blocks/header/header.js:573-578`, `zuvia-theme.css`.

**Interfaces:** Consumes body class `zuvia-theme` (Task 1).

- [ ] **Step 1: cards.js + carousel.js, separate Zuvia branch.** Keep the Luma check as it is and add a Zuvia check of its own that overrides the default, for example:
```js
let cardPictureBreakpoints = [{ width: '750' }];
if (document.body.classList.contains('luma-theme')) cardPictureBreakpoints = [/* existing luma sizes */];
if (document.body.classList.contains('zuvia-theme')) cardPictureBreakpoints = [{ media: '(min-width: 600px)', width: '600' }, { width: '400' }];
```
Zuvia starts with the same sizes, but they are its own values and can change without touching Luma. Use `carouselPictureBreakpoints` in carousel.js.
- [ ] **Step 2: header.js, multi-brand cart header.** `usesLumaStyleHeader()` is already a shared list of brands that get the cart-icon header (Luma, Citi Signal, Frescopa, Halliby). Add `|| document.body.classList.contains('zuvia-theme')` as its own line, the same way Halliby was added. Don't rename the function: it is shared, and renaming means touching other brands' code paths.
- [ ] **Step 3: Header nav rule, in Zuvia's file.** Copy the `.luma-theme header nav[aria-expanded='true'] {…}` rule from `header.css:102` into `zuvia-theme.css` as `body.zuvia-theme header nav[aria-expanded='true'] {…}`. Leave `header.css` unchanged.
- [ ] **Step 4: Checkout Continue button, in Zuvia's file.** Add to `zuvia-theme.css`:
```css
body.zuvia-theme .checkout-shipping-actions-panel #btn-continue { background: var(--main-accent-color); border-color: var(--main-accent-color); color: #fff; }
```
Leave `checkout-shipping.css` unchanged.
- [ ] **Step 5: Lint, commit.**
```powershell
git commit -am "feat(zuvia): cart header, image sizes and checkout button for zuvia-theme"
```
- [ ] **Step 6: Verify (with the body class switched as in Task 1 Step 10):**
  - `document.querySelector('header .cart-icon') !== null`
  - card and carousel `srcset` URLs contain `width=600`
  - the checkout Continue button background is `rgb(87, 77, 198)`
  - `git diff main -- blocks/header/header.css blocks/checkout-shipping/checkout-shipping.css` is empty

---

## Task 3: `zuvia:` category prefix

**Files:** `blocks/cart/cart.js:580`, `blocks/order-summary/order-summary.js:142`.

- [ ] **Step 1: cart.js.** Add a separate line after the existing Luma `.replace(...)` on line 580:
```js
.replace(/^zuvia:/i, "") // Remove Zuvia prefix
```
- [ ] **Step 2: order-summary.js.** Add a separate line after line 142:
```js
.replace(/zuvia:/gi, "")
```
The Luma regexes stay exactly as they are.
- [ ] **Step 3: Check the chains.** Save as a scratch `.mjs` and run it with `node`. It must print `OK`.
```js
const cart = (s) => s.replace(/^(luma:|lumaproducts:)/gi, '').replace(/^zuvia:/i, '');
const os = (s) => s.replace(/luma:|lumaproducts:/g, '').replace(/zuvia:/gi, '');
console.assert(cart('zuvia:women/tops') === 'women/tops');
console.assert(cart('Zuvia:shoes') === 'shoes');
console.assert(cart('luma:men') === 'men');
console.assert(os('zuvia:women/tops,zuvia:shoes') === 'women/tops,shoes');
console.assert(os('Zuvia:skincare') === 'skincare');
console.assert(os('luma:gear') === 'gear');
console.log('OK');
```
- [ ] **Step 4: Commit.**
```powershell
git commit -am "feat(zuvia): strip zuvia: category prefix in cart and order summary"
```
- [ ] **Step 5: Verify.** With a `zuvia:` product in the cart, the recommendation card shows `WOMEN / TOPS` and the order summary shows `Women / Tops`.

---

## Task 4: Zuvia registration variant (own fields)

**Files:** `blocks/create-account/_create-account.json`, `blocks/create-account/create-account.js`, `zuvia-theme.css` (or `create-account.css`), `component-models.json` (hand-edit the same `Zuvia` option, about line 4575).

**Interfaces:**
- Produces: variant `zuvia`. Form field ids and names `zuviaShoeSize`, `zuviaShirtSize`, `zuviaFavoriteColor`. Ruled 14 Dec 2026: use these 3 for now. Swap them later if Zuvia needs other fields.

- [ ] **Step 1: Model.** Append `{ "name": "Zuvia", "value": "zuvia" }` to the variant `options` in `_create-account.json`.
- [ ] **Step 2: Own flag.** Add after line 172 (the last `is…Variant`):
```js
const isZuviaVariant = variant === 'zuvia' || document.body.classList.contains('zuvia-theme');
```
- [ ] **Step 3: Own fields.** Add to `brandFields` using the Frescopa spread pattern, so the fields only exist on Zuvia forms:
```js
...(isZuviaVariant ? [
  { id: 'heading-zuvia-know-you-better', fieldType: 'heading', label: { value: 'LET US KNOW YOU BETTER' }, appliedCssClassNames: 'col-12 know-you-better-heading' },
  { id: 'zuviaShoeSize', name: 'zuviaShoeSize', fieldType: 'drop-down', label: { value: 'Shoe size' }, enum: shoeSizes, enumNames: ['Select...', ...shoeSizes.slice(1)], appliedCssClassNames: 'col-6 zuvia-preference-field', properties: { colspan: 6 } },
  { id: 'zuviaShirtSize', name: 'zuviaShirtSize', /* … as Luma's shirtSize … */ appliedCssClassNames: 'col-6 zuvia-preference-field', properties: { colspan: 6 } },
  { id: 'zuviaFavoriteColor', name: 'zuviaFavoriteColor', /* … as Luma's favoriteColor … */ appliedCssClassNames: 'col-12 zuvia-preference-field', properties: { colspan: 12 } },
] : []),
```
Don't touch the Luma field lines or `isLumaVariant`.
- [ ] **Step 4: Styling.** If `luma-preference-field` has rules anywhere (`grep -rn luma-preference-field styles blocks`), copy them as `.zuvia-preference-field` into `zuvia-theme.css`. If nothing turns up, skip this step.
- [ ] **Step 5: Hand-edit root model, lint, commit.**
```powershell
git add blocks/create-account styles component-models.json
git commit -m "feat(create-account): add zuvia variant with its own preference fields"
```
- [ ] **Step 6: Verify.** On a test page with variant Zuvia:
  - The 3 Zuvia fields show.
  - `document.querySelectorAll('#shoeSize, #zuviaShoeSize').length` is `2`. The Luma field is still in the form but hidden, and the ids don't collide.
  - Submitting stores `zuviaShoeSize` etc. in `localStorage.project_registered_user`.
  - On a Luma variant page, nothing has changed.

  **Then tell the user, who switches the real registration page.**

---

## Task 5: Zuvia loyalty in checkout

**Files:** `blocks/checkout-shipping/checkout-shipping.js` (lines 188-202, 231, 397-398).

**Interfaces:**
- Produces: on `zuvia-theme`, the checkbox `name="zuviaLoyalty"` and the dataLayer key `loyaltyConsent`. On every other theme, it stays exactly as today (`lumaLoyalty` / `joinLumaLoyaltyConsent`).

- [ ] **Step 1: One flag near the top of the block's decorate scope:**
```js
const isZuvia = document.body.classList.contains('zuvia-theme');
const loyaltyField = isZuvia ? 'zuviaLoyalty' : 'lumaLoyalty';
```
- [ ] **Step 2: Field definition (397-398).** Set `id` and `name` to `loyaltyField`.
- [ ] **Step 3: Label default (231).** Use `isZuvia ? 'I want to join Zuvia+ Loyalty Program' : 'I want to join Luma+ Loyalty Program'` as the fallback. The authored `loyalty-label` still takes priority.
- [ ] **Step 4: Submit (188-202).** Read the control and value through `loyaltyField`. Send `{ loyaltyConsent }` when `isZuvia`, otherwise send `{ joinLumaLoyaltyConsent }` as today.
- [ ] **Step 5: Leave the rest alone.** `join-us.js` already sends `loyaltyConsent` for non-`luma3` projects. The `luma3` check in `create-account.js:515` stays. `_checkout-shipping.json` keeps the Luma+ default, so tell the user to clear or retype the label on Zuvia checkout blocks.
- [ ] **Step 6: Lint, commit.**
```powershell
git commit -am "feat(checkout-shipping): Zuvia+ loyalty field and loyaltyConsent on zuvia-theme"
```
- [ ] **Step 7: Verify.**
  - On `zuvia-theme` checkout, the checkbox `name` is `zuviaLoyalty` and the label says Zuvia+. After Continue, the dataLayer update carries `loyaltyConsent` and no `joinLumaLoyaltyConsent`.
  - On `luma-theme`, it's unchanged.
  - With no dataLayer placeholder, PDP → Add to cart → Cart → Checkout → Order summary → Confirm completes with no console errors.

---

## Task 6: Luma regression, merge, switch

- [ ] **Step 1: Luma regression.** Diff every shared file against `main`. Only the lines in the File Map should change, and all of them should be additions. On a `luma-theme` page, check that registration, checkout (key `joinLumaLoyaltyConsent`), categories and the header are unchanged.
- [ ] **Step 2: PR.** Open a PR from `zuvia-theme` into `main` and merge after review.
- [ ] **Step 3: Switch pages.** In UE, set the Zuvia pages' Theme to **Zuvia Theme**, then Publish → Preview → Live.
- [ ] **Step 4: Verify live.** On `main--zuvia--milandevnath-aem.aem.live`, `<body>` has `zuvia-theme` and the cart icon is present.

---

## Open Questions: rulings for this run (14 Dec 2026)

1. **Hero (Task 1 Step 5).** (a) Leave photo heroes alone and offer the sky/butter accents as an author-chosen section style, or (b) style every `.hero` sky-blue with a yellow headline. **Ruled (a).**
2. **Registration fields (Task 4).** Should Zuvia keep shoe size, shirt size and favourite colour (the default here), or use different fields, for example skincare preferences? **Ruled: keep the 3 for now.**
3. **Exact hex values.** Confirm in Figma. Only the variables at the top of `zuvia-theme.css` change. **Ruled: use the sampled values for now.**
4. **Where it lands.** Branch + PR (default) or straight to `main`? **Ruled: branch `zuvia-theme`, no push or merge without the user's OK.**
