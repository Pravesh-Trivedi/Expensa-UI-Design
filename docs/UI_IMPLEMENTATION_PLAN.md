# Expensa Tracker — UI Implementation Plan

**Revision 3 — 12 December 2026**  
**Status:** Planning document only. No application implementation, source code modification, Gradle changes, design file modification, or project configuration changes are authorized.

---

## 0. How to Read This Document

| Tag | Meaning |
|-----|---------|
| **[V]** | Verified directly from available design/project evidence |
| **[C]** | Confirmed owner decision |
| **[A]** | Assumption |
| **[R]** | Recommendation |
| **[P]** | Proposed decision requiring owner approval |
| **[E]** | Existing design/reference evidence |

### Source Documents
- **Revision 2:** `D:\Expensa Tracker\UI_IMPLEMENTATION_PLAN_REVISION_2.md`
- **Revision 3 Correction Patch:** `D:\Expensa Tracker\Expensa_UI_Implementation_Plan_Revision_3_Correction_Patch.md`
- **Owner-approved decisions:** Documented in this prompt (Sections 5–16)

### Source-of-Truth Hierarchy
1. Explicit owner-approved decisions in this prompt
2. Explicit corrections in the Revision 3 correction patch
3. Existing Revision 2 document
4. Verified project/design evidence
5. Unresolved assumptions (marked [P] or [A])

### Scope and Limitations
- This is a **planning document only**. No implementation is authorized.
- Only the requested Markdown file at `D:\Expensa Tracker\Project\ExpensaTracker\docs\UI_IMPLEMENTATION_PLAN.md` may be created or updated.
- No Kotlin, Java, XML, Compose, Gradle, Manifest, or configuration files may be modified.
- All 28 original design mappings from Revision 2 are preserved.
- Unapproved proposals remain marked [P] and are not treated as requirements.

---

## A. Executive Summary

### Product Scope
Expensa Tracker is a personal, offline, sideloaded Android expense tracker. Package: `com.expensa.tracker`. Stack: Kotlin, Jetpack Compose (Material 3), Room database. No INTERNET permission. No backend. No cloud. Not for the Play Store.

### Core Approved Decisions
| Area | Decision | Tag |
|------|----------|-----|
| Architecture | Fully offline-first: Room + local preferences, no login, no backend, no network dependency | [C] |
| Privacy | No raw SMS storage/logging/retention. Strict OTP/security-message exclusion. No sender/account/balance storage without approval. | [C] |
| SMS Detection | Detect qualifying bank debit SMS when received. No ₹500 threshold. No amount threshold. Creates UNREVIEWED pending transaction. Manual entry always available. No alternative auto-capture. | [C] |
| Navigation | **Four bottom tabs: Home, History, Insights, Settings** (supersedes three-tab proposal) | [C] |
| Home/Dashboard | Month selector, Expense/Income/Net summaries, Expense-by-category donut, Recent Activity, prominent Add Transaction | [C] |
| History | Separate from Home. Expense/Income tabs. Independent filters and search. Transaction detail navigation. | [C] |
| Insights | **Approved for V1** (not deferred). Monthly trends, previous-month comparison, category analysis, patterns, summaries. Only reviewed data. | [C] |
| Settings | Appearance, Category Management, Notifications, Privacy, About | [C] |
| Theme | Light default. Dark supported. Toggle on every screen (top-right). Persists across restarts. | [C] |
| Undo Duration | **Exactly 7 seconds** (supersedes 4-second proposal) | [C] |
| Expense Seed Categories | **Exactly five:** Food, Transport, Shopping, Bills, Other. Health NOT approved. | [C] |
| Income Seed Category | **Only Salary** approved. No Business, Freelance, Investment, Gift, Other. | [C] |
| Uncategorized Categories | Locked system categories: Uncategorized Expense, Uncategorized Income. Not deletable/renameable. | [C] |
| Needs Review | Dedicated location for pending SMS transactions. Review amount/type/category. Confirm & Save or Dismiss. Independent handling. Excluded from normal lists/totals/Insights. | [C] |
| Notifications | One generic private notification per detection. No amount/sender/bank/category. Intent carries only Long row ID. Unique PendingIntent identity. Permission denial does not lose pending transactions. | [C] |
| Splash | Android native system splash with Expensa logo. No second custom animated splash. | [C] |
| Data Model | `amountPaise` is `Long?` (null only for UNREVIEWED). Never display null as zero. Manual: source=MANUAL, reviewState=REVIEWED, amount>0. | [C] |

### Excluded V1 Features
Budgets, CSV export, search history, backup/restore, cloud sync, archive, foreground services, SYSTEM_ALERT_WINDOW overlay, countdown overlay, 18s autosave, alternative auto-capture, unapproved payment integrations.

---

## B. Design System Extraction

### B.1 Source Verification
- **[V]** All 28 HTML files embed an identical Tailwind token config (same hash), matching `expensa_design_system.md`. Token values below are verified.
- **[V]** The design system references a `components/` folder (button, card, chip, input-field, typography sticker sheets) that does not exist in the repo. Component specs below are derived from the screens.

### B.2 Color Tokens (Material 3 Role Names)

| Role | Light | Dark |
|------|-------|------|
| primary | #003B1B | #27845B |
| on-primary | #FFFFFF | #FFFFFF |
| primary-container | #14532D | #193D2D |
| on-primary-container | #FFFFFF | #A8E0BD |
| secondary | #4D6451 | #A9B5AD |
| on-secondary | #FFFFFF | #101113 |
| secondary-container | #CCE7CE | #193D2D |
| on-secondary-container | #1F3525 | #A8E0BD |
| tertiary | #591D28 | #8B94A3 |
| on-tertiary | #FFFFFF | #101113 |
| tertiary-container | #75333E | #222725 |
| on-tertiary-container | #FFFFFF | #A9B5AD |
| error | #BA1A1A | #F87171 |
| on-error | #FFFFFF | #101113 |
| error-container | #FFDAD6 | #3B181C |
| on-error-container | #93000A | #F87171 |
| background | #F8FAF4 | #101113 |
| on-background | #191C19 | #F3F4F6 |
| surface | #F8FAF4 | #191C1B |
| surface-dim | #D8DBD5 | #101113 |
| surface-bright | #F8FAF4 | #222725 |
| surface-container-lowest | #FFFFFF | #101113 |
| surface-container-low | #F2F4EE | #191C1B |
| surface-container | #ECEFE9 | #222725 |
| surface-container-high | #E7E9E3 | #222725 |
| surface-container-highest | #E1E3DD | #2A313B |
| on-surface | #191C19 | #F3F4F6 |
| surface-variant | #DCE5DA | #222725 |
| on-surface-variant | #404941 | #A9B5AD |
| outline | #717970 | #8B94A3 |
| outline-variant | #C0C9BE | #2A313B |
| inverse-surface | #2E312D | #F3F4F6 |
| inverse-on-surface | #EFF2EB | #101113 |
| inverse-primary | #96D5A3 | #A8E0BD |
| primary-pressed | — | #1F704C |

**Semantic Extras (not in Material 3 ColorScheme):**

| Role | Light | Dark |
|------|-------|------|
| attention / accent | #D97706 | #FCD34D |
| on-attention / on-accent | #2A2A2A | #101113 |
| attention-container | #FEF3C7 | #2D2412 |
| on-attention-container | #78350F | #FCD34D |
| success | #15803D | #4ADE80 |
| on-success | #FFFFFF | #101113 |
| success-container | #DCFCE7 | #122B1E |
| on-success-container | #14532D | #4ADE80 |

**[R]** Provide these via a small extended-color holder exposed through a CompositionLocal. Light calls the role "accent", dark calls it "attention" — unify the name to **attention** in code.

**[V] Splash-only colors (reference only; native splash replaces it):** canvas #101113 → #090A0B radial; glow rgba(24,56,45); wordmark #F3F0E8; tagline #A7B0AA; logo glyph fills #141816 / #18382D / #F3F0E8 / #8FB8A6 / #D9C5A0.

**[V] Category color swatches (5-column grid, 10 options, same in light and dark):** Teal #0F766E, Lime #4D7C0F, Rose #BE123C, Amber #B45309, Cyan #0E7490, Indigo #4338CA, Forest #14532D, Terracotta #9A3412, Slate #334155, Plum #7E22CE.

**[C] Contrast findings that affect implementation:**

| Pair | Ratio | Implication |
|------|-------|-------------|
| Light amber #D97706 text on #F8FAF4 | 3.03 | Fails 4.5:1 for normal text. Do not use amber as small text on paper. Use as icon/indicator, or text on attention-container (8.15). |
| Light outline #717970 on #F8FAF4 | 4.28 | Fine for borders/icons; borderline for small text. |
| Dark primary #27845B as text on #101113 | 4.08 | Do not use primary as small text in dark. White on #27845B (button) = 4.63, OK. |
| Light on-primary on primary | 12.79 | OK |
| Light success #15803D on #F8FAF4 | 4.77 | OK |
| Light error #BA1A1A on #F8FAF4 | 6.14 | OK |
| Dark on-surface-variant on surface | 8.09 | OK |
| Dark error on surface | 6.21 | OK |
| Dark attention on surface | 11.91 | OK |

**[R]** Where the light `tertiary` (wine #591D28) and dark `tertiary` (blue-grey #8B94A3) are actually used was not traced; they differ in hue between modes. Check usage before mapping.

### B.3 Typography

**Fonts [V]:** Space Grotesk (amounts, titles; weights loaded 500/600/700), Instrument Sans (UI text; 400/500/600/700), Space Mono (monospace; 400/700).

| Style | Font | Size / line | Weight | Letter-spacing |
|-------|------|-------------|--------|----------------|
| display-lg | Space Grotesk | 40 / 48 | 700 | -0.5 |
| display-lg-mobile | Space Grotesk | 32 / 38 | 700 | -0.5 |
| headline-lg | Space Grotesk | 24 / 30 | 600 | -0.25 |
| headline-md | Space Grotesk | 20 / 26 | 600 | -0.15 |
| title-md | Space Grotesk | 16 / 22 | 600 | 0 |
| body-lg | Instrument Sans | 16 / 24 | 400 | 0 |
| body-md | Instrument Sans | 14 / 20 | 400 | 0 |
| body-sm | Instrument Sans | 12 / 16 | 400 | 0.1 |
| label-lg | Instrument Sans | 14 / 20 | 600 | 0.1 |
| label-md | Instrument Sans | 12 / 16 | 600 | 0.2 |
| label-sm | Instrument Sans | 11 / 14 | 600 | 0.3 |
| mono-md | Space Mono | 13 / 18 | 400 | 0 |
| mono-sm | Space Mono | 11 / 16 | 400 | 0 |

**[R]** Space Mono was used for raw SMS strings and account numbers. With those removed it has little remaining use — bundle it only if a screen still needs it.

**[R]** Amounts use tabular figures (design system says `tabular-nums`); verify the chosen font files support them.

### B.4 Spacing, Shapes, Motion, Layout

| Token | Value | Source |
|-------|-------|--------|
| gutter-xs / sm / md / lg / xl | 4 / 8 / 12 / 16 / 24 | [V] |
| section | 32 | [V] |
| page-margin | 16 | [V] |
| radius sm / default=md / lg / xl / full | 6 / 12 / 12 / 16 / 24 / 9999 | [V] |

**Usage [V]:** 16 on cards (and the retired overlay), 12 on inputs and primary buttons, full pill on chips and badges. Card padding 16, vertical gap 12.

**Motion [V]:** chip tap 100 ms ease-out; overlay enter 220 ms cubic-bezier(0.2,0,0,1); overlay exit 150 ms cubic-bezier(0.3,0,1,1). The splash CSS also honors `prefers-reduced-motion` (reference only). **[R]** Keep chip-tap timing; drop overlay timings; honor the system "remove animations" setting.

**Layout [V]:** the design frame is the 390 px mobile target (`max-w-md` = 448 px container, min-height 884 px). Treat px as dp **[E]**.

### B.5 Component Specs Derived from Markup

| Component | Verified Details |
|-----------|------------------|
| Top bar | Sticky, surface at 95% opacity, bottom hairline outline-variant, horizontal 16, vertical 12 |
| Bottom navigation | Sticky bottom, surface-container-lowest, top hairline, **4-column grid** (Home, History, Insights, Settings), padding 16/8 |
| Primary action (Add Transaction) | Icon + label-lg, radius 16, primary fill, shadow, padding 16/12; extended-FAB-like |
| Cards | surface-container-lowest, 1 px outline-variant border, radius 16, padding 16 |
| Chips | Pill radius; selected state shows leading check icon; filter, action and with-icon variants |
| Inputs | Radius 12; helper/error text beneath; character counters (note 100, category name 20) |
| Elevation | Tonal layering + hairline borders; soft shadows only on floating items |

Pixel heights of bars/buttons/touch targets are **[E]**; measure against 48 dp minimum touch targets during implementation.

### B.6 Icons and External Dependencies

**[V] External CDN dependencies in the designs:**
1. `cdn.tailwindcss.com` (script) — all 28 files
2. `fonts.googleapis.com` — Instrument Sans, Space Grotesk, Space Mono — all 28 files
3. `fonts.googleapis.com` — Material Symbols Outlined (variable weight/fill axes) — 26 files (not the 2 splash files, which use inline SVG)

**[V]** 54 distinct Material Symbols are used across the designs. **[R]** Classification:

| Group | Icons |
|-------|-------|
| Mock-only (simulated phone status bar) — not needed | `signal_cellular_alt`, `wifi`, `battery_full` |
| Removed by privacy/architecture decisions | `content_copy`, `mark_email_read`, `timer`, `screen_lock_portrait`, `sensors`, `expand_less`, `expand_more` |
| Retained (≈44) | `account_balance_wallet`, `add`, `arrow_back`, `backspace`, `bolt`, `calendar_today`, `category`, `check`, `check_circle`, `close`, `date_range`, `delete`, `delete_sweep`, `directions_bus`, `directions_subway`, `done_all`, `donut_small`, `drag_indicator`*, `edit`, `fitness_center`, `flight`, `folder_open`, `help_outline`, `home`, `local_cafe`, `lock`, `medical_services`, `movie`, `notifications`, `payments`, `pending_actions`, `receipt_long`, `restaurant`, `schedule`, `school`, `search`, `search_off`, `shield_lock`, `shopping_bag`, `sms`, `subscriptions`, `task_alt`, `tune`, `warning` |

\* only if drag reordering is approved (J-6).

A few additional Material Symbols will be needed for income categories and the direction toggle — chosen after J-4 is approved (same icon source, no new library).

**[R] Offline strategy (the app has no INTERNET permission, so downloadable fonts cannot work):**
- **Fonts:** bundle the three families as font resources (only the weights used). To my knowledge these fonts are open-licensed (OFL) — **verify licenses before bundling**.
- **Icons:** export the ~45–50 used symbols as static vector resources (outlined style). This avoids adding the large extended-icons library; adding it would be a new dependency and needs approval.
- **Tailwind:** not applicable on Android; tokens are re-expressed in Kotlin theme objects.
- **Outcome:** no network resource is needed at runtime (AC-OFF).

Icon fill/weight settings are inconsistent in the markup (inline `font-variation-settings` appears in 8 places); selected-state fill vs outline must be checked per screen when icons are exported.

### B.7 Responsive Guidance **[R]**
Portrait phone first. Content is width-flexible with 16 dp margins and a **maximum content width of ~448 dp, centered** on wider windows (matching the design frame). Must survive font scale up to 200% and display-size changes without clipping; lists and forms scroll. Android 15+ edge-to-edge is expected at the project's target SDK, so insets are handled explicitly **[E — confirm in P1]**. Orientation handling is proposed default **J-10**.

---

## C. Screen Inventory and Mapping (All 28 Design References)

Compose names are proposals **[R]**. Dark twins were verified to have identical text to their light twin **[V]**; their difference is the color tokens in B.2.

| # | File (folder) | Variant | Purpose and Main Components | Retain | Remove / Change | Compose Target | Phase |
|---|---------------|---------|----------------------------|--------|-----------------|----------------|-------|
| 1 | `launch_splash_screen` | Light (charcoal canvas) | Branded launch: ledger-glyph logo, "Expensa", tagline, glow, staged animation | Colors and logo mood (reference only) | **Replaced entirely by Android native system splash [A]**; no second animated splash; tagline not shown | Splash theme resources (no composable); launcher-mark vector | P1 |
| 2 | `launch_splash_screen_dark` | Dark (charcoal canvas; same text, different keyframes) | Same as #1 | Same | Same | Same as #1 | P1 |
| 3 | `expense_history_home` | Light | Home/History: header (wallet + "Expensa" + offline chip), period tabs Today/Week/Month, summary card, review banner, search field, category chips (All/Food/Transport/Bills/Uncategorized n), day-grouped rows with day totals, extended action button, bottom nav | Header pattern, period tabs, summary card, chip row, day grouping with day totals, row anatomy (category icon tile, name, source badge, note • time, amount), bottom nav | "Offline • CBoI" → generic "Offline"/privacy label without bank; remove `A/c XX5319` chip; **summary shows Expense, Income and Net (Income − Expense)** over REVIEWED non-discarded rows only; banner "auto-saved as Uncategorized" → **"N transactions need review"** (count of UNREVIEWED non-discarded + sum of known `amountPaise`, labeled "not included in totals"; links to Needs Review); **the list contains only REVIEWED non-discarded rows**; remove "Auto-saved after 18s" text and inline "Edit" on uncategorized rows; source badge from `source` → "Manual"/"From SMS" (design's "CASH"/"SMS"); action label "Add Cash" → "Add Transaction" | `HomeScreen` (Dashboard), `PeriodTabs`, `SummaryCard`, `NeedsReviewBanner`, `TransactionRow`, `DayHeader` | P2b (banner wiring P3c) |
| 4 | `expense_history_home_dark` | Dark | Dark twin of #3 | — | Same changes as #3 | Same | P2b |
| 5 | `expense_deleted_undo_snackbar` | Light only (no dark twin) | Home with **7 s** "Transaction deleted — Undo" snackbar (icon `delete_sweep`, Undo) | Snackbar with Undo, **≈7 s duration** [C], bottom placement above nav | "Expense deleted" → direction-neutral **"Transaction deleted"**; delete sets `discardedAt`, Undo clears it [A: soft-delete/Undo]; numeric countdown dropped [R] | `UndoSnackbar` over `HomeScreen` / `HistoryScreen` | P2b |
| 6 | `search_filters` | Light only | Search: back arrow, query field with clear, "Recent" chips, filter row (date range, category, source, status), active-filter chips with "Clear all", result count, date-grouped results, no-results state | Layout, active-filter chips, Clear-all, no-results state ("No matching expenses…" reworded direction-neutral) | **Remove "Recent:" [A]**; **results are REVIEWED non-discarded only**, so the **"Confirmed" status filter is removed** (it would be meaningless); add **direction filter (Expense/Income)**; source filter "Bank SMS" → "From SMS" (values from `source`); result count wording direction-neutral | `SearchScreen`, `FilterChipRow`, `ActiveFilters` | P2b |
| 7 | `uncategorized_filter` | Light only | History with "Uncategorized (n)" chip selected: header total, hint "Tap any item to assign a category", rows, "Everything categorized" empty state | Chip-filter behavior, hint, empty state | Not a separate screen — a **filter state of History**; covers both Uncategorized Expense and Uncategorized Income; counts REVIEWED non-discarded rows only; unrelated to UNREVIEWED; SMS-specific wording removed | Filter state in `HistoryScreen` + `EmptyState` | P2b |
| 8 | `manual_cash_entry` | Light | Add transaction: close ✕, title, "CASH" badge, amount (Rs. + custom keypad 0–9 . ⌫, Clear, "Indian numbering" hint), optional category chips (6 + Add New Category with inline name field), note (0/100), date, time, Save Expense / Cancel | Custom keypad, amount display with error text, optional category, note counter, date/time rows, button pair | Title → "Add Transaction"; add **Expense/Income toggle (`direction`, default Expense)**; subtitle "Record a cash transaction" → generic; "CASH" badge → "Manual" (`source` = MANUAL) — any `paymentMethod` treatment is J-12; categories shown for the selected direction; **toggling direction resets category to the matching Uncategorized**; native date/time inputs → **Material 3 date/time picker dialogs** (`occurredAt`); saves `source` = MANUAL, `reviewState` = REVIEWED, `amountPaise` > 0 required | `AddTransactionScreen` (direction toggle), `AmountKeypad`, `CategoryChipGroup`, `DateTimeRow` | P2b |
| 9 | `manual_cash_entry_dark` | Dark | Dark twin of #8 | — | Same changes as #8 | Same | P2b |
| 10 | `edit_expense` | Light | Edit: back, title, Save; "Pending Review" banner (SMS • CBoI); amount with `A/c XX5319` label; category chips; note 29/100; date; time; collapsible **Original Bank SMS**; Save Changes | Amount/category/note/date/time layout, validation text "Enter a valid amount greater than Rs. 0.00", banner pattern | **Delete the Original Bank SMS section and the "Sender: CBoI/received" line**; remove `A/c XX5319` and "SMS • CBoI"; **two modes:** *edit* (REVIEWED) and *review* (UNREVIEWED, reached from Needs Review or the notification); review banner "Detected from SMS — needs review"; primary button **"Confirm"** in review mode (sets `reviewState` = REVIEWED) and "Save changes" in edit mode; **direction can be changed in both modes — a change resets the category to the matching Uncategorized and shows a one-line notice [A]**; secondary **Discard** in review mode (sets `discardedAt`, Undo available); `amountPaise` empty (never 0) when null; this screen **is** the Review screen | `EditTransactionScreen` (mode: edit / review) | P2b (edit), P3c (review mode) |
| 11 | `edit_expense_dark` | Dark | Dark twin of #10 | — | Same changes as #10 | Same | P2b / P3c |
| 12 | `edit_expense_unsaved_changes_dialog` | Light only | Dialog "Discard unsaved changes?" with Keep Editing / Discard / Save Changes | Wording and three-action structure | Body text direction-neutral; also triggered when only the direction toggle changed; in review mode the "save" action is labelled consistently with that mode's primary button ("Confirm") [R] | `ConfirmationDialog` (3-action variant), triggered by the back handler when dirty | P2b |
| 13 | `transaction_detail` | Light | Detail: back, edit icon, category icon tile + name, amount, date • time, "Confirmed" badge, rows Category/Note/Date/Time/Source, **Original Bank SMS** collapsible + Copy SMS, Delete Expense, Edit Expense | Header block, status badge, label/value rows, delete + edit buttons | **Remove Original Bank SMS and Copy SMS**; Source "Bank SMS (CBoI)" → **"From SMS"/"Manual"** (`source`); "Confirmed" → **"Reviewed"**; show `direction`; income presentation added; Delete = soft-delete + Undo; **opens only for REVIEWED rows** — UNREVIEWED rows open Review instead | `TransactionDetailScreen`, `StatusBadge` | P2b |
| 14 | `transaction_detail_dark` | Dark | Dark twin of #13 | — | Same changes as #13 | Same | P2b |
| 15 | `manage_categories` | Light | Manage Categories: back, title, Add; "Shown in Popup 4/4 max" draggable list (icon, name, n transactions, edit); "In More" list; empty "No custom categories yet"; locked "Uncategorized — System category" | List rows, icons, counts, locked system row, empty state | **"Popup" concept removed (no overlay)**; add **Expense/Income segmented control**; single ordered list; drag-reorder only if J-6 approved; **delete-with-reassignment** (E10, conditional on J-5); **no archive**; both Uncategorized categories locked | `ManageCategoriesScreen`, `CategoryRow` | P2c |
| 16 | `category_management_dark` | Dark | Dark twin of #15 | — | Same as #15 | Same | P2c |
| 17 | `add_edit_category_sheet` | Light | Bottom sheet: title, "Switch to Edit", live preview tile, name (6/20) with "cannot be empty" error, icon grid (12), color grid (10), Cancel / Save Category | Live preview, icon + color pickers, counters, error text | Remove "4 / 4 in popup" header chip; add **duplicate-name validation** (E11, [R]); show the direction the category belongs to; delete action in edit mode (opens E10 flow) | `CategorySheet` (modal bottom sheet) | P2c |
| 18 | `add_category_dark` | Dark | Dark twin of #17 | — | Same as #17 | Same | P2c |
| 19 | `permissions_setup` | Light | Setup tab: header, "SMS Listener Active — Foreground service • Local Room DB" toggle card, permissions list (SMS Access, Display Over Other Apps, Battery Optimization), "CBoI SMS Pattern" panel with regex + Test Overlay, "Local Backup / Export CSV", bottom nav | Setup as a tab; status-row pattern with granted/attention states; card layout | **Remove:** foreground-service/listener toggle, Display-Over-Other-Apps, Battery Optimization (re-add only if P3d proves a need), CBoI regex panel, Test Overlay, Local Backup/Export CSV, "Local Room DB" text. **Add/replace:** SMS detection status (granted / denied / restricted), Notification permission status, **Categories entry**, Privacy information entry, **Appearance (theme) entry** | `SettingsScreen`, `PermissionStatusRow`, `PrivacyInfoScreen`, `AppearanceSettingsScreen` | P2c (shell + Categories), P3c (permissions, privacy info, appearance) |
| 20 | `permissions_setup_dark` | Dark | Dark twin of #19 | — | Same as #19 | Same | same |
| 21 | `sms_quick_log_overlay` | Light | Overlay mock: simulated underlying UPI app + status bar; floating window with bank badge, auto-save countdown, close, amount (editable), category chips, hidden custom-category field, note (not autofocused), Save, **raw SMS snippet**, hint bar | **Reference only.** Reusable patterns: editable amount fallback, chip selection, note not autofocused, optional-note hint | **Retired as an implemented screen [A]:** overlay window, countdown, auto-save, raw SMS snippet, bank badge, `XX5319`, reference number, "Payment Successful" claim | No Compose target (patterns folded into `EditTransactionScreen` review mode) | — (not built) |
| 22 | `sms_quick_log_overlay_dark` | Dark | Dark twin of #21 | Reference only | Retired as #21 | None | — |
| 23 | `sms_popup_states_b2_b7` | Light only | Overlay states: B2 category selected (timer), B3 amount not detected ("Couldn't read the amount. Please enter it."), B4 numeric entry (timer paused), B5 more categories, B6 creating category, B7 note editing | State ideas only | Timer/paused states dropped. **B3 → "amount missing" state in review mode** (`amountPaise` null); B4 → keypad amount input; B5/B6 → category chips + inline Add New; B7 → note field | Review-mode states inside `EditTransactionScreen`, `AmountKeypad`, `CategoryChipGroup` | P3c |
| 24 | `sms_popup_states_b8_b13b` | Light only | B8 validation error, B9 saved, B10 auto-saved, B11 queue "1 of 3", B12 discarded (4 s Undo), B13a locked-phone held, B13b overlay-unavailable notification ("Rs. 31.00 saved as Uncategorized") | B8 text "Enter a valid amount greater than zero."; B12 Undo strip → Undo snackbar | **B10 auto-save removed**; B11 queue → handled by the Needs Review list (no queue UI); B13a not applicable (no overlay); **B13b replaced by a generic private notification (no amount, no category, no SMS-derived text) whose only payload is the row ID (D.4)** | `UndoSnackbar`, validation error text, private notification (Android notification, not a composable) | P3b/P3c |
| 25 | `needs_review` | Light | Needs Review list: back, title, cards with "Amount missing" warning, "CBoI SMS" label, time, **raw SMS snippet**, category chip, Edit Amount; empty "All caught up!" | Card list, warning treatment, empty state | **Remove raw SMS snippet and "CBoI SMS" label.** List = all UNREVIEWED, non-discarded rows (not only missing-amount). Card shows `occurredAt`, `amountPaise` (or "Amount missing"), `direction`; actions **Review** (opens review mode) and **Discard** (sets `discardedAt` + Undo) | `NeedsReviewScreen`, `ReviewItemCard`, `EmptyState` | P3c |
| 26 | `needs_review_dark` | Dark | Dark twin of #25 | — | Same as #25 | Same | P3c |
| 27 | `spending_insights` | Light | Insights tab: header, Daily/Weekly/Monthly toggle, "December Spend" count + total, daily average, category-breakdown card with SVG donut + center total, category list with % and **"Budget ₹…"**, "Top" badge, "Local Room DB" label | Period toggle, hero total, daily average, donut + legend, "Top" badge | **Remove budget text [A] and "Local Room DB"**; remove offline-CBoI chip; **hero shows Expense, Income and Net (Income − Expense)**; donut/breakdown covers **expenses only** [R]; all figures REVIEWED non-discarded only; show "N need review — not included" note linking to Needs Review; add empty state; period navigation (previous/next) required | `InsightsScreen`, `SpendDonut` (Canvas, no chart library), `CategoryBreakdownRow` | **P2d (moved from P4 — Insights approved for V1)** |
| 28 | `spending_insights_dark` | Dark | Dark twin of #27 | — | Same as #27 | Same | **P2d** |

**Coverage check:** 28 files listed (11 light/dark pairs = 22 files, plus 6 light-only: #5, #6, #7, #12, #23, #24). Light-only screens have no dark designs; **[R]** derive dark versions from the tokens in P2d, covering the 6 gaps. No separate "other category-related" files exist beyond #15–#18 **[V]**.

**Note on obsolete designs:** Files #21–24 (SMS overlay designs) are preserved in this inventory as **reference only** and are **NOT APPROVED for V1 implementation**. A design reference does not authorize implementation.

---

## D. Final Navigation Proposal

### D.1 Four-Tab Bottom Navigation [C]

The approved bottom navigation has exactly four tabs:
1. **Home** — Dashboard (month selector, summaries, donut chart, recent activity, Add Transaction)
2. **History** — Transaction lists, search, filters, detail navigation
3. **Insights** — Monthly trends, comparison, category analysis, patterns, summaries
4. **Settings** — Appearance, Category Management, Notifications, Privacy, About

This supersedes the three-tab proposal in Revision 2. Do not revert to three tabs.

### D.2 Destination Map

| Destination | Type | Reached From |
|-------------|------|--------------|
| Home (Dashboard) | **Top-level tab** | Launch; tab bar |
| History | **Top-level tab** | Tab bar |
| Insights | **Top-level tab** | Tab bar |
| Settings | **Top-level tab** | Tab bar |
| Add Transaction (Expense/Income toggle) | Nested, full-screen route | Action button on Home; ✕ returns |
| Edit Transaction (REVIEWED) | Nested, full-screen | Detail → Edit; Uncategorized-filter row tap |
| Transaction Detail (REVIEWED only) | Nested | History row, Search result |
| Needs Review list | Nested | History banner; notification fallback (D.4); Insights note |
| Review (Edit screen, review mode) | Nested | Needs Review "Review"; notification (D.4) |
| Search & Filters | Nested, full-screen | History search field |
| Manage Categories | Nested | Settings → Category Management |
| Add/Edit Category | **Modal bottom sheet** | Manage Categories |
| Privacy Information | Nested | Settings → Privacy |
| Appearance (Theme) | Nested | Settings → Appearance |
| Notification Settings | Nested | Settings → Notifications |
| Date/time pickers, Discard dialog, Delete-category dialog | Modals | Within the above |
| Uncategorized filter | **Not a destination** — chip state of History | History chips |

### D.3 Behavior Rules [R]
- Add Income and Add Expense are **one screen with a direction toggle**; default Expense. No separate Income tab or screen.
- Changing direction on Add, Edit or Review **resets the category to the Uncategorized category of the new direction [A]** and marks the form dirty.
- Tabs keep their own state (scroll, filters) when switching; re-tapping the active tab scrolls to top.
- Back from nested screens returns to the originating tab; back from a tab root exits the app.
- Dirty Add/Edit/Review screens intercept Back/✕ with the Unsaved-changes dialog.
- No URI deep links, no bank-specific destinations, nothing outside V1.
- **Theme toggle** (small, top-right) present on every screen; persists selection.

### D.4 Notification Navigation [A for rules; R for handling details]

**Notification content:** generic and private. No amount, sender, bank, category or SMS-derived text.

**PendingIntent:** opens `MainActivity` and carries **exactly one extra: the transaction's `Long` row ID**. Nothing else is passed — no SMS content, sender, bank details, amount, or any other SMS-derived data. **[R]** Use an explicit-component, immutable PendingIntent.

**Handling on arrival (cold start or already running, via the activity's new-intent path) [A]:**

| Step | Rule |
|------|------|
| 1. Read | Read the extra as untrusted input. If it is absent, treat as a normal launch (Home). |
| 2. Validate | The value must be a valid positive `Long`. Invalid or malformed → go to the fallback below. |
| 3. Confirm existence | Look the row up through the data layer off the main thread. It must **exist**, have `discardedAt` = null, and be `UNREVIEWED`. |
| 4. Open | Only if all checks pass → open **Review** for that row. |
| 5. Fallback | If the row no longer exists, was discarded, is already `REVIEWED`, or the ID is invalid → open the **Needs Review list** (shows "All caught up" when empty). No error dialog, and nothing about the failure is exposed. |
| 6. Consume | Handle the extra once and clear it so rotation or recreation does not re-trigger it [R]. |

**[R]** Because `MainActivity` is the launcher activity and can receive Intents from other apps, validating the ID means an external Intent can only ever cause the UI to open an existing UNREVIEWED row in the owner's own app; nothing is returned to the sender.

**Activity Delivery and Reuse [R] (from correction patch):**
- Configure `MainActivity` so a notification tap is correctly handled both when the Activity is not running and when its existing instance is at the top of the task.
- `singleTop` is an acceptable approach when consistent with the app's task/navigation behavior; otherwise use an equivalent explicit launch-mode/Intent-flag strategy.
- Handle both the cold-start Intent and the `onNewIntent` path. Do not assume `onNewIntent` is called unless the launch behavior is configured to deliver it.
- Consume the notification row-ID request once. Preserve the existing rotation/recreation protection.

**Distinct PendingIntent Identity [R] (from correction patch):**
- Every transaction notification must have a distinct PendingIntent identity so tapping notification A cannot open transaction B.
- Use a distinct request code derived from the transaction row ID, or another correctly distinct Intent identity.
- Do not rely on Intent extras alone to distinguish PendingIntents; extras are not generally part of PendingIntent identity matching.
- Keep the PendingIntent explicit and immutable.
- Verify multiple simultaneously displayed notifications open their respective rows.

**Privacy Invariant [A] (from correction patch):**
The only app-provided Intent extra is the transaction's `Long` row ID. Do not add SMS body, sender, bank, amount, category, account details or any other SMS-derived data. Keep notification text generic and private.

**Multiple detections [P, J-13]:** proposed default is **one generic notification per detected transaction, each carrying its own row ID**, so the ID maps 1:1 to the row opened. A single updating "N need review" notification is the alternative; it would carry no ID and open the Needs Review list.

---

## E. Missing Screens and States

| # | Case | UI Requirement | V1 Classification |
|---|------|----------------|-------------------|
| E1 | **Income entry/edit** | Same Add/Edit screens with the direction toggle; categories shown for the selected direction; income amounts displayed distinctly (e.g. success tone [R]); default Uncategorized Income | **Mandatory [C]** |
| E2 | **First-run empty home** | Friendly empty state with one action ("Add your first transaction"); mention review only when detection is enabled | **Mandatory** |
| E3 | **Empty insights** | "No data for this period" with period navigation still usable | **Mandatory** |
| E4 | **SMS permission rationale** | Plain-language explainer before the system dialog: what is read, what is never stored (no raw SMS, sender, account, balances); opened from Settings, not forced at first launch | **Mandatory** (before P3 release) |
| E5 | **Permission denied** | Settings status row shows "Not allowed" with "Open settings"; app fully usable manually | **Mandatory** |
| E6 | **Permission restricted (sideload)** | Distinct status with step-by-step guidance (App info → ⋮ → Allow restricted settings). Actual behavior on the target Android version is to be established in P3d | **Mandatory** |
| E7 | **Notification permission denied/unavailable** | Detection still saves UNREVIEWED; the History banner and Needs Review still show it so nothing is lost; Settings explains notifications are off | **Mandatory** |
| E8 | **No pending transactions** | Needs Review empty state "All caught up" (exists in design) | **Mandatory** |
| E9 | **Missing/unparseable amount (`amountPaise` null)** | Review mode: amount empty (never 0), badge "Amount missing", Confirm disabled until a valid amount > 0 is entered, error text "Enter a valid amount greater than Rs. 0.00" | **Mandatory [C]** |
| E10 | **Category deletion** | **Proposed [P, J-5]:** If approved, only custom categories can be deleted. If transactions use the category, ask for confirmation and reassign them to the matching Uncategorized category before deletion. System Uncategorized categories remain locked. No archive field or archive concept. | **Proposed; do not implement until J-5 is approved.** |
| E11 | **Duplicate category name** | **Recommendation [R]:** Show an inline duplicate-name error; compare case-insensitively within the same direction. | **Recommendation, not approved.** |
| E12 | **Date/time picker** | Material 3 date and time picker dialogs for `occurredAt`; future-date rule is proposed default **J-11** | **Mandatory** (rule [P]) |
| E13 | **Save failure** | **Recommendation [R]:** Show an error such as "Couldn't save. Try again." Preserve entered data and provide retry where safe. | **Recommendation, not approved as a specific UI behavior.** |
| E14 | **Offline behavior** | The app never shows connectivity UI; nothing requires the network. Treat any "Offline" chip as a static privacy label or drop it | **Mandatory** (as "nothing requires network") |
| E15 | **Settings and privacy info** | Privacy page (what is stored, what is never stored, local-only; no account, no analytics). Theme override and other settings are proposed default **J-8** | **Privacy info mandatory [C]; Appearance mandatory [C]; Notifications mandatory [C]** |
| E16 | **Loading states** | Skeleton/blank only if queries exceed ~300 ms [E] | Deferred unless measured |
| E17 | **Dark variants for light-only screens** | **Proposed implementation [P]:** Derive the six light-only screens from the established dark tokens if both-theme coverage is approved for those screens. | **Do not label this independently approved solely because it is desirable.** |
| E18 | **Direction change while editing** | Toggle available in Edit and Review modes; on change the category resets to the corresponding Uncategorized category, a one-line notice says so, and the form becomes dirty; the user may then pick a category of the new direction | **Mandatory [C]** |
| E19 | **Notification target gone/invalid** | D.4 fallback: land on Needs Review list, no error | **Mandatory** |

Items explicitly **not** added (outside V1): budgets, CSV export, search history, backup/restore, widgets, overlay mode, multi-bank settings UI, analytics, category archive.

---

## F. Reusable Compose Components

No implementation code is included. Names are proposals **[R]**.

| Component | Purpose | Inputs / State | Used By |
|-----------|---------|----------------|---------|
| `AppTopBar` | Title, back/close, trailing action (incl. theme toggle) | title, navigation action, action slot | Add, Edit, Detail, Search, Needs Review, Manage Categories, Settings, Insights |
| `HomeHeader` | Wallet + "Expensa" + privacy chip | none | Home, History, Insights, Settings |
| `BottomNavBar` | **4 tabs** (Home, History, Insights, Settings) | selected tab, callbacks | Shell |
| `PeriodTabs` | Month selector (Home); Daily/Weekly/Monthly (Insights) | selected period, options | Home, Insights |
| `AmountText` | Indian-grouped ₹ amount, tabular figures, direction tone; renders "Amount missing" for null | `amountPaise` (`Long?`), direction, size | Rows, Detail, Summary, Review, Needs Review |
| `SummaryCard` | Period totals: **Expense, Income, Net (Income − Expense)** | three paise totals, period | Home, Insights |
| `NeedsReviewBanner` | Pending count and known-amount sum, "not included in totals" | count, sum, count without amount | Home, Insights |
| `TransactionRow` | One ledger row | category, note, `occurredAt`, `source`, direction, `amountPaise` | History, Search, Uncategorized filter |
| `DayHeader` | Day label with **separate daily Expense and Income totals**; never a combined daily spend figure [P, J-15] | label, expense total (paise), income total (paise) | History, Search (totals only if approved) |
| `CategoryIcon` | Colored icon tile | icon, color, size | Rows, Detail, Manage Categories, Sheet |
| `CategoryChipGroup` | Single-select category chips + Add New; shows only categories of the current direction | categories, selected, direction, callbacks | Add, Edit/Review |
| `FilterChip` / `ActiveFilters` | Filter selection and removal | options, selection | History, Search |
| `StatusBadge` | Reviewed / Manual / From SMS | kind | Detail, Rows |
| `PrimaryButton` / `SecondaryButton` / `TextButton` | CTAs | label, enabled, icon | Everywhere |
| `AppTextField` | Text input with counter and error | value, label, error, max length | Note, Category name, Search |
| `AmountKeypad` | Custom 0–9 . ⌫ Clear keypad producing a value convertible to paise without floating point, capped so it cannot overflow `Long` [R] | current text, callbacks; accessibility labels | Add, Edit/Review |
| `DateTimeRow` + pickers | Date/time display and Material 3 pickers (`occurredAt`) | value, callbacks | Add, Edit |
| `DirectionToggle` | Expense / Income segmented control; triggers category reset | direction | Add, Edit/Review, Manage Categories, Search |
| `EmptyState` | Icon, title, body, optional action | content | Home, History, Insights, Needs Review, Search, Manage Categories |
| `ConfirmationDialog` | 2- and 3-action dialogs | title, body, actions | Unsaved changes, Delete category (reassign), Discard |
| `UndoSnackbar` | Soft-delete Undo (**exactly 7 seconds** [C]); Undo clears `discardedAt` | message, action | Home, History, Detail, Needs Review |
| `PermissionStatusRow` | Granted / denied / restricted state + action | state, action | Settings |
| `CategorySheet` | Modal add/edit category | category, direction, callbacks | Manage Categories |
| `SpendDonut` | Canvas donut, no chart library | slices, total | Insights |
| `ThemeToggle` | Small theme toggle (Light/Dark) for top-right of every screen | current theme, callback | Every screen via `AppTopBar` |
| **Private notification** (Android notification, not Compose) | Generic prompt after a detected debit | channel, generic text, private visibility, PendingIntent with row-ID extra only | SMS detection (P3b) |

**Private notification content [C]:**
- Title: app name. Body: generic, e.g. "A transaction needs your review". **No amount, sender, bank, category or any SMS-derived text.**
- Lock-screen visibility private; any public version is equally generic.
- Tap behavior exactly as in D.4: opens `MainActivity` with the `Long` row ID as the only extra; validated before Review opens.
- Own notification channel with a neutral name. The runtime notification permission case is handled by E7.
- One notification per detection [P, J-13].

---

## G. Data and UI State Alignment

### G.1 Approved Transaction Model [C — supplied by the owner]

| Field | Type (as supplied) | UI Use |
|-------|-------------------|--------|
| `id` | `Long`, primary key | Stable list keys; the only value carried by the notification Intent |
| `direction` | `EXPENSE` / `INCOME` | Direction toggle; Expense/Income labels; tone; category set |
| `amountPaise` | `Long?` — null only for `UNREVIEWED` | Displayed via `AmountText`; input via `AmountKeypad`; must be > 0 for `REVIEWED` |
| `paymentMethod` | Present in the approved schema; exact type, allowed values and semantics have not been specified | **No UI treatment assumed; see J-12.** |
| `bankLabel` | Present in the approved schema; exact type, allowed values and semantics have not been specified | **No UI treatment assumed; never shown as app branding; see J-12.** |
| `categoryId` | reference to a category | Category chip/icon/name; reset on direction change; reassigned on category deletion |
| `occurredAt` | timestamp | Date/time pickers; day grouping; ordering |
| `source` | `MANUAL` / `SMS` | Badge "Manual" / "From SMS"; Source filter |
| `reviewState` | `UNREVIEWED` / `REVIEWED` | Controls list, totals and Needs Review membership |
| `discardedAt` | nullable timestamp | Non-null = soft-deleted (hidden everywhere); Undo clears it |
| `note` | text | Note field (100-character counter from the design); optional |
| `createdAt` / `updatedAt` | timestamps | Not shown; ordering tie-breaker for equal `occurredAt` [R] |

**[Correction patch §3]:** Do not describe either `paymentMethod` or `bankLabel` as absent from the supplied schema. They are present; their types/semantics remain unspecified. No UI treatment is assumed for V1.

### G.2 Visibility Matrix [C]

| `reviewState` | `discardedAt` | Normal List, Search, Detail | Totals / Insights | Needs Review + Banner | Notes |
|---------------|---------------|----------------------------|-------------------|----------------------|-------|
| `REVIEWED` | null | **Yes** | **Yes** | No | |
| `UNREVIEWED` | null | **No** | **No** | **Yes** | Reached only via Needs Review, its History banner, and the notification |
| any | non-null | No | No | No | Restorable only through Undo (clears `discardedAt`) |

**Totals rule (testable):** every figure in Home, History, Search and Insights is computed over rows where `reviewState` = REVIEWED and `discardedAt` is null, by `direction`.
- Expense total = sum of `amountPaise` where `direction` = EXPENSE.
- Income total = sum of `amountPaise` where `direction` = INCOME.
- **Net = Income − Expense**, computed in paise; the sign is shown explicitly (+/−) so color is never the only cue.

### G.3 UI Representation of Each Concept

| Concept | UI Representation |
|---------|-------------------|
| `direction` EXPENSE / INCOME | Direction toggle on Add/Edit/Review (changeable during editing); label in Detail; expense = default text tone, income = success tone [R]; separate category sets |
| Direction change while editing | **Category resets to Uncategorized Expense or Uncategorized Income matching the new direction [C]**; one-line notice; form becomes dirty; applies on Add, Edit and Review |
| `source` MANUAL / SMS | Badge "Manual" / "From SMS". Never shows the bank name or sender |
| `reviewState` REVIEWED | Appears in normal list, Search, Detail, totals |
| `reviewState` UNREVIEWED | Appears only in Needs Review and banner; Review screen shows "Confirm" and "Discard"; Confirm sets REVIEWED (requires `amountPaise` > 0) |
| Discarded (`discardedAt` non-null) | Hidden everywhere; Undo snackbar restores by clearing `discardedAt`; applies to both reviewed and unreviewed rows. The UI makes no assumption about later purging; after 7 s deletion becomes permanent [C]. |
| Nullable `amountPaise` | "Amount missing" with warning styling; never rendered as 0; cannot be confirmed without a value > 0; Needs Review sum counts only non-null amounts |
| Uncategorized Expense / Uncategorized Income | **Locked system categories [C]**, one per direction (confirmed by the direction-change rule). Default for Manual entries with no category chosen, and the reset target on direction change and on category deletion (if J-5 approved) |
| Pending review count and amount | Banner/Needs Review header: **count** of UNREVIEWED non-discarded rows; **amount** = sum of non-null `amountPaise`, labeled "not included in totals"; plus "+ N without amount" when some are null [R] |

### G.4 Invariants the UI Must Preserve
1. `amountPaise` is null only for `UNREVIEWED`; Confirm and every manual save require `amountPaise` > 0.
2. Missing or unparseable amounts never silently become 0.
3. Manual saves create `source` = MANUAL and `reviewState` = REVIEWED.
4. Amount entry converts to paise without floating-point arithmetic and rejects values that would overflow `Long` [R].
5. Changing `direction` always resets the category to the matching Uncategorized category.

### G.5 Category Requirements Implied by the Designs
The Category entity was not part of the supplied field list. The designs require, per category: a name (≤20 characters), an icon (12 options), a color (10 swatches), an order, membership in one direction, and a usage count. The designs and rule E10 also require an Uncategorized category for each direction. How these map onto the Category entity is to be reconciled in P2a; this plan assumes no field names and adds none.

**[Correction patch §4]:** **Initial seeded expense categories [A]:** Food, Transport, Shopping, Bills and Other. The design files also show Health, but **Health is not part of the approved initial seed list**. Adding Health as a seeded category requires owner approval under J-14. Do not silently expand the seed list. This does not prevent a user from creating a custom Health category if the category-management rules permit it.

The Category entity's storage fields remain to be reconciled in P2a. Do not invent schema fields.

**[Correction patch §13]:** **Approved Income category [C]:** Only Salary. No Business, Freelance, Investment, Gift, Other, or additional Income categories without owner approval.

---

## H. Phase-wise Implementation Order

### P1 — Theme and Project Foundation
**Depends on:** the project builds (Gradle/AGP/Kotlin/Compose compatibility proven first).
**Scope:** color schemes (light/dark, **Light default with user override [C]**, not follow-system-only), extended colors, typography with bundled fonts, shapes and spacing, vector icon set, launcher icon (simplified wallet/receipt mark, adaptive safe zone, monochrome layer) [C], native system splash [C], single-Activity shell with **4 tabs**, edge-to-edge insets, Navigation Compose skeleton.
**Note [R]:** the workflow has no Android Studio, so Compose previews are unavailable. Verification is on the emulator/device; a debug-only component gallery is a suggestion, not part of the approved scope.
**Done when:** app builds and runs on the device; both themes render; fonts/icons work in airplane mode; the system splash appears; adaptive and themed icons render correctly; the 4-tab shell navigates.

### P2a — Data Layer
**Depends on:** P1.
**UI-facing needs (from Sections C, G):**
- Normal list/Search: `reviewState` = REVIEWED and `discardedAt` null, ordered by `occurredAt` (ties by `createdAt`/`id` [R]), grouped by local day.
- Totals per period for EXPENSE and INCOME (paise), with Net derived.
- Needs Review: UNREVIEWED and `discardedAt` null; pending count, sum of non-null `amountPaise`, count with null amount.
- Lookup by `id` returning existence, `discardedAt`, `reviewState` (for D.4 validation).
- Category lists per direction with usage counts; reassignment of `categoryId`; Uncategorized per direction; duplicate-name check per direction.
- Soft-delete (`discardedAt`) and restore.
- **Preserve the approved initial five expense seed categories: Food, Transport, Shopping, Bills and Other [C].**
- **Do not seed Health without approval under J-14 [C].**
- **Category deletion-with-reassignment must wait for approval of J-5 [P].**
**Done when:** each query exists and the totals provably exclude UNREVIEWED and discarded rows.

### P2b — Manual Ledger UI
**Depends on:** P1, P2a.
**Scope:** Home (Dashboard: reviewed-only summary Expense/Income/Net; donut chart; recent activity; banner shell), History (reviewed-only list; independent Expense/Income tabs; independent filters and search), Add (direction toggle), Edit (with direction change + category reset), Detail, Search/Filters, delete + **7-second Undo [C]**, unsaved-changes dialog, empty states, date/time pickers, save-failure handling.
**Done when:** every flow in AC-NAV, AC-INC and AC-LIST passes on the device in both themes; no UNREVIEWED row can appear in any list or total.

### P2c — Category Management
**Depends on:** P2b.
**Scope:** Manage categories (per direction), add/edit sheet, duplicate validation [R], **delete-with-reassignment conditional on J-5 approval [P]**, locked system categories, Settings shell (Categories + Privacy info + Appearance + Notifications entries).
**Done when:** category changes reflect in Add/Edit/History; reassignment verified; no transaction is left without a valid category.

### P2d — Insights Screen (Approved for V1) [C]
**Depends on:** P2a, P2b.
**Scope:** Insights tab (period navigation, donut chart for expenses only, Expense/Income/Net hero, category breakdown, empty state, previous-month comparison, patterns, spending summaries). **Dark variants for the 6 light-only screens derived from tokens [P, E17].**
**Done when:** Insights renders correctly in both themes; all figures use only REVIEWED non-discarded data; "N need review" note links to Needs Review.

### Manual-Use Checkpoint
**Exit checklist:** use manually for a period of your choosing; add, edit (including direction changes), delete + Undo, search, both directions; verify Expense/Income/Net against a manual calculation; airplane-mode run; both themes; no crashes. **Gate:** P3 starts only after your approval.

### P3a — SMS Classifier (No UI)
**Done when:** rules documented and tested with synthetic samples including OTP/security exclusions; nothing from a message is stored, logged or exposed.

### P3b — Receiver, Dedup, Save, Notification
**Depends on:** P3a, P2a. **UI part:** the private notification, its channel and its PendingIntent (D.4).
**Done when:** a detected debit creates one UNREVIEWED row without raw content; notification text is generic; the PendingIntent opens `MainActivity` carrying only the `Long` row ID; no foreground service. Manifest changes are limited to what the roadmap requires and are reviewed at this phase.
- **Test distinct PendingIntent identities with multiple notifications [R].**
- **Test both cold-start and existing-Activity delivery paths [R].**
- **Confirm the only app-provided Intent extra remains the Long transaction row ID [R].**

### P3c — Review Flow
**Depends on:** P3b, P2b, P2d. **Scope:** Needs Review list, review mode on Edit, History banner, **notification-ID validation and fallback (D.4)**, Settings permission states (granted/denied/restricted), SMS rationale, Privacy info, Appearance settings, Notification settings, E7–E9, E18, E19.
**Done when:** Confirm turns an UNREVIEWED row into REVIEWED and it enters totals exactly once; Discard + Undo works; a missing amount cannot be confirmed as 0; invalid/stale notification IDs land on Needs Review without errors.

### P3d — Real-Device Verification
**Scope:** the target device: permission grant path (including the restricted case), SMS with data off, notification denied, notification tap from cold start and background, stale-ID taps, dedup, process-death behavior, battery behavior (re-add battery guidance only if tests show a need).
**Done when:** results recorded as evidence, including failures.

### P4 — Polish, Accessibility, Privacy Audit
**Scope:** accessibility pass, performance pass, **privacy audit** (logs, notifications, Intents, persisted data).
**Done when:** AC-PRIV, AC-A11Y, AC-PERF all pass.

---

## I. Acceptance Criteria

Format: **ID — testable statement.** Criteria that depend on an unapproved proposal are marked **[P, J-x]** and apply only if that proposal is approved.

### Light / Dark Mode
- **AC-LD-1** — Light is the default theme at launch [C]; user can switch to Dark via toggle on every screen [C]; selection persists after app restart [C].
- **AC-LD-2** — Every screen in Section C renders with the correct token set in both modes; no hard-coded colors.
- **AC-LD-3** — The contrast findings in B.2 are respected: amber not used as small text on light; dark primary not used as small text.
- **AC-LD-4** — The 6 formerly light-only screens have dark versions derived from tokens **[P, E17]**.

### Offline Operation
- **AC-OFF-1** — With airplane mode on, all screens render with correct fonts and icons.
- **AC-OFF-2** — The built app declares no network permission and makes no network requests (manifest check plus traffic check).
- **AC-OFF-3** — No CDN or remote resource is referenced in the app.

### Privacy
- **AC-PRIV-1** — No screen shows raw SMS text, sender, account suffix, balance or reference number.
- **AC-PRIV-2** — The database contains no raw SMS, sender, account suffix, balance or unmatched message (inspected on a test device).
- **AC-PRIV-3** — Logcat during SMS tests contains no SMS content.
- **AC-PRIV-4** — The notification contains only generic text with private lock-screen visibility, and its PendingIntent targets `MainActivity` with **exactly one extra: the `Long` row ID** (verified by inspecting the Intent).
- **AC-PRIV-5** — An OTP/password/PIN/CVV test message produces no stored record, no notification, no log line.
- **AC-PRIV-6** — No search history is persisted.
- **AC-PRIV-7** — No foreground service and no overlay permission in the manifest.

### Navigation
- **AC-NAV-1** — **Four tabs** preserve their state when switching.
- **AC-NAV-2** — Every destination in D.2 is reachable by the described path and Back returns to the origin.
- **AC-NAV-3** — Dirty Add/Edit/Review shows the unsaved-changes dialog on Back/✕; clean exits do not.
- **AC-NAV-4** — Tapping the notification opens Review for the row when the ID is valid, the row exists, is not discarded and is UNREVIEWED — verified from cold start and from the background.
- **AC-NAV-5** — For a missing extra, a malformed ID, a non-existent row, a discarded row and an already-REVIEWED row, the app does not crash, shows no error detail, and lands on Home (missing extra) or Needs Review (all other cases).
- **AC-NAV-6** — The extra is handled once; rotating the device after handling does not re-open Review.

### Normal List, Totals and Income/Expense Correctness
- **AC-LIST-1** — The normal list, Search, Detail and Insights show only `REVIEWED`, non-discarded rows. An UNREVIEWED row never appears in them.
- **AC-LIST-2** — Needs Review shows exactly the UNREVIEWED, non-discarded rows.
- **AC-INC-1** — For a test set, the Home summary, History summary, day totals and Insights Expense, Income and Net each equal an independent manual calculation in paise.
- **AC-INC-2** — **Net = Income − Expense** everywhere it is shown; Expense and Income are never combined into a single "spend" figure; the sign of Net is explicit and not conveyed by color alone.
- **AC-INC-3** — Amounts display with two decimals; Indian digit grouping (e.g. ₹1,00,000.00) **[P, J-9]**.
- **AC-INC-4** — Editing amount, category, date or direction updates all totals immediately.
- **AC-INC-5** — Changing `direction` in Add, Edit or Review resets the category to the matching Uncategorized category and shows the notice; saving persists both changes together.
- **AC-INC-6** — Amount entry converts to paise without rounding errors (e.g. 0.10 + 0.20 sums to exactly 30 paise) and rejects overflow.

### Pending Review Behavior
- **AC-PEND-1** — An UNREVIEWED row never changes any displayed total.
- **AC-PEND-2** — The banner and Needs Review show the correct count and known-amount sum, and "+ N without amount" when `amountPaise` is null.
- **AC-PEND-3** — Confirming moves the row into totals exactly once; discarding removes it; Undo restores it to UNREVIEWED.
- **AC-PEND-4** — With a null amount, Confirm is blocked; the field is empty, never 0.
- **AC-PEND-5** — No auto-confirmation or timer exists anywhere.

### History Day Totals
- **AC-HIST-1** — **If J-15 is approved [P],** each History day header displays Expense and Income totals separately; no combined daily spend figure is shown.
- **AC-HIST-2** — History summary Expense, Income and Net calculations include only REVIEWED, non-discarded transactions [C].

### Categories
- **AC-CAT-1** — **If J-5 is approved [P],** deleting a custom category with associated transactions requires confirmation; after confirmation, those transactions are reassigned to the corresponding Uncategorized category before deletion.
- **AC-CAT-2** — Duplicate names within the same direction are rejected inline **[R]**. This remains a recommendation until approved.
- **AC-CAT-3** — No category archive field or archive concept is introduced [C].

### Notifications
- **AC-NOTIF-1** — Each transaction notification has a distinct PendingIntent identity and opens its corresponding row. The only app-provided Intent extra is the Long row ID **[R]**.
- **AC-NOTIF-2** — Verify cold-start and existing-Activity notification delivery, including `onNewIntent` when the configured launch behavior uses it **[R]**.

### Accessibility
- **AC-A11Y-1** — Works at 200% font scale without clipped or overlapping text.
- **AC-A11Y-2** — Touch targets are at least 48 dp.
- **AC-A11Y-3** — All icons and keypad keys have content descriptions; TalkBack reads each transaction row as one meaningful summary (direction, category, amount, time).
- **AC-A11Y-4** — State is never conveyed by color alone (direction, status, Net sign, errors).
- **AC-A11Y-5** — The system "remove animations" setting is respected.

### Screen Size Adaptation
- **AC-SIZE-1** — Usable from 320 dp to a large phone width; content centered with a maximum width on wider windows.
- **AC-SIZE-2** — Landscape does not break any screen (scrolls; no dedicated layout) **[P, J-10]**.
- **AC-SIZE-3** — Insets (status bar, navigation bar, keyboard) are handled on Add/Edit.

### Performance (proposed targets; baseline unmeasured [E])
- **AC-PERF-1** — History scrolls smoothly with ~5,000 test transactions.
- **AC-PERF-2** — Time from launch to Home content is measured on the target device and recorded as a baseline.
- **AC-PERF-3** — Totals are computed by database queries, not in the UI layer.

### Empty / Error States
- **AC-STATE-1** — Each empty state in Section E renders correctly (home, history, insights, search no-results, Needs Review, categories).
- **AC-STATE-2** — A simulated save failure shows the error without losing entered data **[R]**.
- **AC-STATE-3** — Permission denied/restricted/notification-off states render with correct guidance; manual use is unaffected.

---

## J. Decisions

### J.1 Resolved by the Owner's Corrections (Confirmed Decisions) [C]

| # | Decision | Resolution |
|---|----------|------------|
| J-1 | Where do UNREVIEWED items appear? | Not in the normal list or totals. Only through Needs Review and its History banner. |
| J-2 | Summary composition | Expense, Income and Net (Income − Expense). |
| J-3 | Changing direction while editing | Allowed. Category resets to the corresponding Uncategorized Expense/Income category. |
| J-12 | UI treatment of `paymentMethod` and `bankLabel` | Do not display either in V1 until their values and intent are specified; "Manual"/"From SMS" badges come from `source` only. |
| J-13 | Notification granularity | One notification per detected transaction (each with its own row ID). |

**J-5 (Category deletion) was moved out of resolved decisions** — it remains a proposed behavior requiring approval (see J.2).

### J.2 Proposed Defaults — Require Owner Approval (Not Treated as Approved)

| # | Decision | Proposed Default |
|---|----------|------------------|
| J-4 | Income default categories (and any new Material Symbols). The designs only contain expense categories (Food, Transport, Shopping, Bills, Other, Health). | Supply or approve a short list; plus Uncategorized Income |
| J-5 | **Category deletion** | Delete custom category with reassignment of its transactions to the matching Uncategorized category. This is a recommendation requiring owner approval. No archive field or archive concept. |
| J-6 | Category reordering: drag-and-drop (custom implementation, no library), move up/down controls, or none in V1 | Move up/down controls, or defer reordering |
| J-7 | Insights tab before P4: empty state, hidden tab, or minimal real Insights early | **Superseded** — Insights is now approved for V1 (P2d) |
| J-8 | Theme: follow system only in V1, or include a user override | **Superseded** — Light default with user override on every screen, persisted [C] |
| J-9 | Locale: INR only with Indian digit grouping regardless of device locale | Yes |
| J-10 | Orientation: lock to portrait, or allow rotation with no landscape design | Allow rotation, scrollable, no dedicated layout |
| J-11 | Date rule: may transactions be dated in the future | Allow only today or earlier |
| J-14 | Additional seeded expense category | Keep the approved initial seed list as Food, Transport, Shopping, Bills and Other. Adding Health requires owner approval. |
| J-15 | History day totals | Show daily Expense and Income totals separately. Do not combine them into one daily spend/expense figure. Net remains in the overall summary. |

**J-5, J-14, and J-15 are proposals, not approved requirements.** J-4, J-6, J-9, J-10, J-11 remain proposed decisions as already recorded. J-12 and J-13 are confirmed in J.1.

---

## Appendix X — Revision 3 Change Log

1. **Navigation changed from three tabs to four tabs** (Home, History, Insights, Settings) per owner decision. All references to three-tab shell updated throughout.
2. **Home and History are now separate screens** (Home = Dashboard; History = transaction lists). Updated Sections A, C, D, E, F, G, H, I.
3. **Insights moved from P4 to P2d** and fully specified as an approved V1 screen. Removed "deferred" language.
4. **Undo duration changed from 4 seconds to exactly 7 seconds** [C]. Updated Sections C (#5), D.3, F, G.3, H (P2b), I.
5. **Theme: Light is default [C] with user toggle on every screen [C], persisted across restarts [C]**. Supersedes follow-system-only proposal (J-8). Updated Sections A, D.3, E (E15), F, H (P1), I (AC-LD-1).
6. **Five approved Expense seed categories** (Food, Transport, Shopping, Bills, Other) [C]. **Health NOT approved** [C]. Updated Sections A, C (#15, #17), G.5, H (P2a), J.1/J.2.
7. **Only Salary approved as Income seed category** [C]. No Business, Freelance, Investment, Gift, Other. Updated Sections A, G.5.
8. **Uncategorized Expense and Uncategorized Income are locked system categories** [C]. Not deletable/renameable. Updated Sections A, C (#7, #15), G.3.
9. **`paymentMethod` and `bankLabel` wording corrected** [C] — they are present in the approved schema; types/semantics unspecified; no UI treatment assumed; never shown as app branding. Source badges from `source` only. Updated Sections A, C (#3, #8, #10, #13), G.1, J.1.
10. **Separate daily Expense and Income totals proposed under J-15 [P]**. No combined daily spend figure permitted. Updated Sections C (#3, #6), F (`DayHeader`), G, H (P2b), I (AC-HIST-1/2), J.2.
11. **Notification Activity reuse and distinct PendingIntent identity** specified as implementation recommendations [R] (correction patch §7). Updated Sections D.4, F, H (P3b), I (AC-NOTIF-1/2).
12. **J-5 moved from resolved to proposed** (category deletion-with-reassignment requires approval). Updated J.1, J.2, H (P2a, P2c), I (AC-CAT-1).
13. **E10, E11, E13, E17 reclassified** per correction patch §8: E10 [P, J-5], E11 [R], E13 [R], E17 [P]. Updated Section E.
14. **All 28 screen mappings preserved** with updated Compose targets and phases. SMS overlay designs (#21–#24) retained as reference only, marked NOT APPROVED.
15. **No new database fields, transaction statuses, permissions, dependencies, or implementation authorization introduced.**
16. **Unresolved decisions explicitly marked**: Category reordering (J-6), Orientation (J-10), Future-date rule (J-11), Category deletion (J-5), INR-only formatting (J-9), Dark variants for light-only screens (E17/J-15), additional Income categories (J-4).

---

## Verification Checklist (Pre-Save)

- [x] Complete Revision 2 was read.
- [x] Complete correction patch was read.
- [x] All Revision 2 sections preserved or explicitly reconciled.
- [x] All 28 screen mappings present.
- [x] Four-tab navigation used everywhere (Home, History, Insights, Settings).
- [x] Home and History are distinct.
- [x] Insights is approved and fully described (P2d).
- [x] Light is the default theme.
- [x] Theme toggle appears on every screen (top-right).
- [x] Theme selection persists across restarts.
- [x] Undo duration is exactly 7 seconds.
- [x] Expense categories are exactly Food, Transport, Shopping, Bills, Other.
- [x] Salary is the only approved Income category.
- [x] Health is not included as a seed category.
- [x] Uncategorized Expense and Uncategorized Income are locked.
- [x] No ₹500 threshold exists anywhere.
- [x] No alternative automatic capture mechanism introduced.
- [x] No raw SMS storage/logging introduced.
- [x] OTP/security SMS exclusion explicit.
- [x] Notifications generic and private.
- [x] Notification intent contains only row ID.
- [x] Unique PendingIntent identity requirements applied.
- [x] Permission denial does not lose pending transactions.
- [x] Pending transactions excluded from normal totals and Insights.
- [x] Manual transaction entry remains available.
- [x] Offline-first architecture consistent throughout.
- [x] No cloud/backend/login dependency introduced.
- [x] Category deletion remains pending (J-5).
- [x] Unresolved decisions not presented as confirmed.
- [x] `paymentMethod` and `bankLabel` UI treatment follows patch.
- [x] All patch corrections incorporated.
- [x] No source code or Gradle files modified.
- [x] Only the requested Markdown document created/updated.

---

**End of Document**  
**File:** `D:\Expensa Tracker\Project\ExpensaTracker\docs\UI_IMPLEMENTATION_PLAN.md`  
**Revision:** 3 — 12 December 2026  
**Status:** Planning document only.