# Prototype Notes — one-page-checkout
_Date: 2026-05-20 | Page: Checkout (one-page)_

## Task
Redesign PromotionPros' one-page checkout to follow Baymard guidelines while preserving B2B-specific fields (PO, in-hands date, special instructions, company).

## Source
- Current live checkout: `https://admin.promotionpros.com/onepagecheckout` (observed 2026-05-20; admin-impersonation view, but layout matches production)
- Full-page screenshot saved: `current-checkout.png` in this directory (via playwright-cli)

## Design Library
- Tokens: `design/library/promotionpros-pdp.md` (navy/orange palette, Lato, Bootstrap-aligned spacing)
- Baymard rules: `design/knowledge/baymard/checkout.md`

## Key Design Decisions

- **5 numbered sections in a single column** ([B-CHK039]): Contact → Shipping → Delivery → Payment → Order details. Numbered nodes give a built-in mental progress map on a one-page layout.
- **Email-first**: Contact section comes before Shipping (current site does the opposite) so abandonment-recovery can fire as soon as the email field blurs.
- **Single Full Name field** ([B-CHK022]). Company kept separate — required for B2B fulfillment and HubSpot deal creation, not a Baymard violation.
- **Address autocomplete is the primary input**; structured fields follow. Line 2 hidden behind `+ Apartment, suite…` link ([B-CHK024]). ZIP auto-fills city/state on blur ([B-CHK021]).
- **Trust line near personal data**, not buried at the bottom ([B-CHK025]).
- **In-hands date appears twice (Yuri's call):**
  1. *In the Delivery section* as the actual input — gates which shipping options are viable (Economy is shown but disabled with "past your in-hands date" when applicable).
  2. *In the Order Summary*, in a dedicated chip next to the total — visible at the decision moment ("Needed in-hands: Tue, May 26").
  Both are kept in sync by a `change` handler.
- **Visually distinct credit-card frame** ([B-CHK033]): card-shaped container with subtle gold "chip" decoration, gradient mesh background, security icon, and inline brand strip. Detected brand pill appears next to the number as the user types ([B-CHK032]).
- **Tabbed payment** ([B-CHK016]) — Credit Card default, Purchase Order tab includes Net 30 callout and PO Number + Approver fields.
- **Promo code collapsed behind a link inside the summary** ([B-CHK019]) — critical for PP because account-tier discount is already auto-applied; surfacing an open code field would imply users are missing out.
- **Two Place Order buttons** ([B-CHK006/B-CHK030]): sticky in right column (always above the fold) and at the end of the form. Both show the total inline. Both disable on click + show spinner to prevent double-submit ([B-CHK031]).
- **Removed mid-form "Save" button** — multi-step artifact in the current implementation that competed visually with Place Order.
- **Step indicator: Cart › Checkout › Confirmation** ([B-CHK009]) — three steps, one per actual page.
- **Disabled-option pattern in Delivery**: shows the date-missing case visually (red "past your in-hands date") rather than hiding the option, so users understand the constraint.
- **Aesthetic restraint**: kept to PP brand (navy/orange/Lato). Decorative work limited to the credit-card frame, the in-hands amber accent block, and a staggered fade-in on section load. No purple gradients, no AI-slop.

## Baymard Compliance

| Rule ID | Rule | Pass/Fail | Notes |
|---|---|---|---|
| B-CHK001 | Guest checkout supported | Pass | Form has no account-creation requirement; entry assumes guest. |
| B-CHK002 | Guest checkout prominent | N/A | Account-selection step lives upstream of checkout entry; not within scope. |
| B-CHK003 | Costs shown upfront in shipping selector | Pass | Each option shows price + arrival date inline. |
| B-CHK004 | Delayed account creation | Out of scope | Belongs on confirmation page (separate prototype). |
| B-CHK005 | No new costs at review | Pass | Tax and shipping appear live in the summary throughout. |
| B-CHK006 | Place Order above the fold at review | Pass | Sticky summary CTA + second CTA at form footer. |
| B-CHK007 | Edit data inline at review | Pass | One-page model — every section is inline-editable always. |
| B-CHK008 | Enclosed checkout (no main nav) | Pass | Header reduced to logo + steps + secure badge. |
| B-CHK009 | Step indicator matches actual steps | Pass | Cart › Checkout › Confirmation, 1:1 with pages. |
| B-CHK010 | All prior data shown | Pass | Single-page; all fields always visible. |
| B-CHK011 | Validate non-CC fields before CC | Partial | Inline blur-validation pattern in place for email; production needs full implementation across all fields. |
| B-CHK012 | Inline (post-blur) validation | Pass | Email demo wired; pattern documented. |
| B-CHK013 | Retain typed data on error | Pass | No clear-on-error behavior anywhere. |
| B-CHK014 | Adaptive error messages | Pass | Email has a specific message; pattern to extend per field. |
| B-CHK015 | Error highlight in red next to field | Pass | `.is-invalid` adds red border + adjacent message. |
| B-CHK016 | Tabbed payment, CC default | Pass | Tabs with CC pre-selected. |
| B-CHK017 | Cheapest shipping preselected | Pass | Ground (FREE) is default; "Cheapest" badge added for visibility. |
| B-CHK018 | Delivery dates not speeds | Pass | "Arrives Tue, May 26" format throughout. |
| B-CHK019 | Promo field collapsed | Pass | Behind toggle in summary. |
| B-CHK020 | Billing = Shipping default | Pass | Checkbox pre-checked. |
| B-CHK021 | ZIP auto-fills city/state | Pass | Demo zip table wired (60606, 90210, 10001); production hooks to USPS. |
| B-CHK022 | Single Full Name field | Pass | One field, replaces current First/Last split. |
| B-CHK023 | Single phone field, no type | Pass | One field. |
| B-CHK024 | Line 2 hidden behind link | Pass | `+ Apartment, suite…` toggle. |
| B-CHK025 | Trust statement near personal data | Pass | Subtle dashed-border row at top of shipping address. |
| B-CHK026 | 3rd-party payment secondary | N/A | PP does not currently offer PayPal/etc. Stub left for future. |
| B-CHK030 | Primary button more prominent | Pass | Orange Place Order vs. ghost "Back to cart". |
| B-CHK031 | Disable button on click + spinner | Pass | Both Place Order buttons. |
| B-CHK032 | Auto-format card / brand detect | Pass | Spaces every 4 digits, live brand pill, accepted-brands dim. |
| B-CHK033 | Visually distinct CC form | Pass | Card-shaped frame with chip decoration + security icon. |
| B-CHK034 | Order summary on every checkout page | Pass | Sticky right-rail. |
| B-CHK039 | Single-column form layout | Pass | All inputs in one column; only paired short fields (City/State, ZIP grid, exp/CVV/name) share rows. |

## Competitor Summary

| Competitor | Their Approach | PP Delta |
|---|---|---|
| 4imprint | One-page; address → shipping → payment → review. Need-by date in own section. Trust line near address. | PP matches structure; PP elevates in-hands by surfacing it in both Delivery and Summary. |
| Custom Ink | One-page with single Full Name, ZIP-driven autofill, sticky summary, brand-detected CC pill. | PP matches; PP adds explicit "won't arrive in time" disabled state on options. |
| Vistaprint | Step-indicated one-page, collapsed promo, tabbed payment. | PP matches; PP keeps PO tab more business-friendly (Net 30 callout). |

## Known Deviations from Live Site

- Mid-form orange "Save" button removed (was a multi-step artifact).
- First/Last Name consolidated to single Full Name.
- Address Line 2 hidden behind link.
- Process step indicator added.
- Credit-card section wrapped in distinct visual frame with brand detection.
- Promo code field added (collapsed) — not present on current site.
- In-hands date duplicated into order summary (per Yuri's call).
- Trust statement relocated next to address fields.

## Change Log

- 2026-05-20 Initial prototype. All decisions traced to Baymard rules listed above; competitor patterns cross-referenced against 4imprint, Custom Ink, Vistaprint.
- 2026-05-20 v2 iteration (Yuri review):
  - **Contact restructured**: moved Full Name and Company out of Shipping into Contact — Contact now owns "who you are", Shipping owns "where it goes" (matches Shopify/Custom Ink pattern).
  - **Structured Street address field added** below the autocomplete — previously the autocomplete was the only address input; now users can also type/verify/edit the actual line-1 directly. Autocomplete remains as the primary path.
  - **Delivery disclaimer added** below shipping options: (1) arrival dates assume order placed today + artwork approved within 24h, (2) PromotionPros is not responsible for carrier delays.
  - **Icon alignment fix**: introduced reusable `.input-wrap` pattern. Previously the address-search icon was positioned against the entire `.field` (label + input) so it floated; now the icon is positioned against an input-only wrapper and sits centered inside the input.
  - **Page header restructured**: "Checkout" + subtitle + "Back to cart" link share a single grid item so the row gap doesn't push them apart.
  - **Department / Cost center removed** from Order details (was redundant with PO/Reference).
  - **Artwork section added (#5)** between Payment and Order details: stateful block showing "Not uploaded yet" with two actions ("Upload now" / "I'll send it later"). Uploaded state flips visual treatment to green with checkmark and shows the filename. Mirror chip added to Order Summary that flips green when uploaded. Timeline note explicitly ties artwork upload to the in-hands date.
  - **"Back to cart" moved to top right** of the page header.
  - **Bottom Place Order button removed**. Sole CTA is now the sticky right-column Place Order — always visible above the fold via the sticky behavior, fulfilling the spirit of [B-CHK006] without a duplicate at the bottom.
- Justification noted for [B-CHK006]: sticky right-column CTA replaces the bottom-of-page duplicate. The sticky CTA is always visible during the entire scroll, so the original rationale (catching users who scroll past) is preserved without a redundant button.
- 2026-05-20 v3 iteration — post-audit fixes:
  - **Address**: structured fields are now collapsed by default. Two paths to expand: (a) user picks an autocomplete suggestion — fields auto-expand populated for verification; (b) user clicks "Or enter address manually" — fields expand empty. A summary line ("123 Main St · Chicago, IL 60606 — Edit details") is also available for compact display once a fill is confirmed.
  - **Billing address inline form** appears when "Billing same as shipping" is unchecked. Same field structure (street, ZIP/city/state) in a subtle accordion.
  - **Request a Quote** added as third payment tab (after Credit Card and Purchase Order). Selecting it: hides card fields, shows a 3-step explainer ("No charge until you approve"), exposes optional budget range / approver / freeform context. **Both Place-Order CTAs swap label to "Request quote — no charge" and icon to envelope** when this tab is active.
  - **Bottom Place Order restored** at form footer — duplicates the sticky right-rail CTA, resolves the [B-CHK006] gap honestly. Both CTAs share the same state, total, and click handler.
  - **In-hands date validation**: past-date error, no-meetable-options error with "call us" link, single-meetable-option warning. Each shipping option's "arrives X days before" buffer label recomputes dynamically against the date; options that miss become disabled with the red "past your in-hands date" treatment.
  - **Card-fields-last validation sequencing** ([B-CHK011]). Per-field blur validators with adaptive messages for Full Name, Email, Phone, Street, ZIP, City, State, PO Number, Approver, Card Number (with Luhn — [B-CHK032]), Expiry (with future-date check), CVV, Name on Card. On Place Order click: phase 1 validates all non-card fields, scrolls/focuses first error if any. Only after non-card pass does phase 2 validate card fields.
  - **Step indicator**: Cart is now a real link to `cart.html` (placeholder page added). Confirmation stays non-clickable (it's an uncompleted step — Baymard B-CHK029).
  - **Artwork upgrade**: drag-and-drop zone (border highlights on dragover), real `<input type="file">` with `accept=".png,.jpg,.jpeg,.pdf,.ai,.eps,.svg"` and 50 MB size check, simulated upload progress bar (CSS-animated), file thumbnail after upload (image preview via `URL.createObjectURL` for images, generic-doc icon for AI/EPS/PDF), filename + size + Replace button. "I'll send it later" reveals a 4-step explainer of the post-order workflow.
  - **CVV explainer popover** — clickable info icon opens a tooltip with two card visualisations (Visa/MC back vs Amex front).
  - **Account discount tooltip** — clickable info icon explains the 10% threshold and that it's automatic.
  - **State select** now shows full state names ("IL — Illinois") instead of bare codes.
  - **Real-looking product illustrations** in the order-summary thumbnail strip: inline SVG of a branded tumbler (orange/navy), notebook (navy with PP badge), and apron (gray with orange logo square). Replaces the previous flat color gradients.
  - **Color/contrast cleanup**: `--text-light` lifted from #999 to #6C6C6C (passes WCAG AA). Orange discipline tightened — brand orange reserved for Place Order CTA, logo dot, and active step number.
  - **`cart.html` placeholder** added for the step-indicator link target. Branded, minimal.

- 2026-05-20 v4 iteration (review pass 2):
  - **#1 Address manual-toggle is two-way.** Button text flips between "Or enter address manually" ↔ "Hide manual entry"; also adds an explicit "Hide details" chevron-up button at the top of the expanded fields. If the user has typed data, "hide" folds into the address summary chip (no data loss). If empty, fields just collapse.
  - **#2 ZIP error replaces hint** (same vertical slot). `.is-invalid .help { display: none; }` rule — applies to any field that has both hint + error.
  - **#3 Address field order reworked.** Row is now **City (1.2fr) | State (1fr) | ZIP (0.9fr)** — US-conventional order, State at 1fr wide enough for "IL — Illinois". Line 2 stays behind the link per Baymard B-CHK024.
  - **#4 Billing follows the same pattern.** Replicated the search + suggestions + collapsible structured fields + summary chip in the billing block, including the address controller factory pattern so JS stays DRY.
  - **#5 Saved addresses.** 3 demo entries (Acme HQ, Acme Warehouse, Trade Show Booth — Las Vegas) appear in the same suggestions dropdown when the input is focused-empty. Each row shows a "SAVED" badge. Typing switches to autocomplete results, with saved-matches grouped under "From your saved addresses" if any. Bottom of the saved list has "Manage saved" link (out-of-prototype scope). When fields are open, a "Save this address for future orders" checkbox at the bottom reveals an optional label field on check.
  - **#6 In-hands optional.** The prominent amber block is replaced with a compact toggle: "🗓 Need this by a specific date? [Add in-hands date]". Date picker appears inline when toggled. "Remove" link reverts.
  - **#6 Disclaimer moved.** "Heads up: arrival dates assume…" + carrier-responsibility line now appears **above** the shipping options list — users see it before choosing.
  - **#7 Business days alongside arrival dates.** Each option shows "Arrives Tue, May 26 · 5 business days" (with the days in muted secondary text). When an in-hands date is set, also shows buffer text.
  - **#8 Badges replaced.** "Cheapest" removed. FedEx Ground gets a green "Most popular" badge (B-CHK017 still satisfied — cheapest is the default). FedEx Overnight gets a navy "Fastest" badge.
  - **#9 Card icons cleaned up.** Static `VISA / MC / AMEX / DISC` strip removed entirely from the top of the CC frame. Inside the card-number input on the right, a real Visa/MC/Amex/Discover mark SVG appears only when a card type is detected. Empty input → no logo.
  - **#10 Secure-Transaction banner + modal copied from admin.promotionpros.com.** Same trigger styling, same modal content (Trust Guard seal + "Your payment is protected by 256-bit SSL encryption…" + View certificate link to app.trustguard.com). Placed in **two locations**: inside the CC frame (replaces the previous "Encrypted & PCI-DSS compliant" label) and directly below the Place Order button in the right rail. Modal closes on backdrop click, X button, or Escape.
  - **#11 Artwork reframed.** Summary chip label changed from "Artwork" → **"Artwork needed"** with a tooltip explaining the 24-hour proof window. Block H4 changed from "No artwork uploaded yet" → "Add your artwork". Section hint changed to "We'll proof your design within 24 hours of receiving it."
  - **#12 Order details → Notes.** Section header renamed; helper text emphasises **Optional**.
  - **Decoration cleanup:** removed the gold chip ::before/::after decoration on the CC frame — the security trigger is the primary signal now, the chip was ambiguous (per the earlier audit).
  - **Stacking fix:** address sections lift to `z-index: 100` while their suggestions dropdown is open, so it renders above subsequent sections.

## v3 verification

Playwright structural check: 6 sections present, 3 payment tabs, 4 shipping options (all wired to in-hands meetability), address fields collapsed by default, billing fields collapsed by default, bottom CTA present, step indicator emits as `<a>`, summary artwork chip reflects "Not uploaded yet" by default. Quote-tab click swaps both top + bottom CTA labels to "Request quote — no charge" and the icon to envelope. No JS console errors.

## v4 verification

Playwright check: address search placeholder matches admin checkout, in-hands toggle button present (date input hidden by default), "Most popular" + "Fastest" badges present, no "Cheapest" badge, brand-mark element present, static brand strip removed, 2 secure-transaction triggers (CC + summary), trust modal present, section 6 header reads "Notes", summary artwork label reads "Artwork needed", artwork H4 reads "Add your artwork", billing has its own search input. Focus-on-empty in the shipping address opens the saved-addresses dropdown showing 3 entries; the section lifts above subsequent sections to render cleanly.
