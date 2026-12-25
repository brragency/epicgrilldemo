# Epic Market & Grill — Backend & Dashboards Implementation Plan

> **Scope:** Planning document only (no application code changes yet).  
> **Target Stack:** Static multi-page HTML + vanilla JS + `@supabase/supabase-js` (zero build step, matching the current repo) backed by **Supabase** (Postgres, Auth, Storage, Edge Functions, Realtime).  
> **Payments:** **Not handled online in v1** (pay at pickup). Schema includes nullable/defaulted columns so **Square** can be added later with minimal migration effort.

---

## 1. Confirmed Architecture Decisions

| Area | Decision |
|---|---|
| Frontend structure | Static multi-page HTML + shared vanilla CSS/JS modules + Supabase JS SDK (no build step) |
| Checkout access | Both **guest checkout** (name + phone) and **logged-in client checkout** |
| After-hours ordering | **Allowed by default** and auto-tagged for the next open prep window, with an **admin kill-switch** (`accept_after_hours_orders`) and offline hours manager |
| Menu & media | Include **Admin Menu CRUD** (items, prices, availability, modifiers, and image uploads to Supabase Storage) |
| Notifications & auth | **Email/password auth** (Supabase Auth) and **in-app Supabase Realtime** status updates only for v1 (no paid SMS/email provider yet) |
| Payments | **Pay at pickup only** (`payment_status = 'pay_at_pickup'`). Square-ready placeholder fields only |
| Error tracking | Keep existing **Sentry** browser SDK initialized across all new pages |

---

## 2. Proposed File & Page Architecture

Keep `index.html` as the public storefront and organize shared assets plus role-specific pages cleanly:

```text
epicgrilldemo/
├── index.html                    # Public landing page, menu board & pickup bag (wired to Supabase)
├── IMPLEMENTATION_PLAN.md        # This plan
├── assets/
│   ├── css/
│   │   ├── tokens.css            # Extracted design tokens & light/dark theme from index.html
│   │   ├── base.css              # Typography, buttons, forms, badges, focus rings, layout helpers
│   │   └── app.css               # Dashboard shell (sidebar/topbar, tables, KPI cards, status pills)
│   └── js/
│       ├── config.js             # Public SUPABASE_URL, SUPABASE_ANON_KEY, store constants
│       ├── supabase-client.js    # Initialized Supabase client + auth/session helpers
│       ├── auth-guard.js         # Page guards (requireAuth, requireAdmin, banned/restricted checks)
│       ├── hours.js              # Business-hours evaluation & after-hours prep-window calculator
│       ├── ui.js                 # Shared header/nav injection, toasts, modals, formatters
│       └── menu-store.js         # Menu fetch + cache helper (with graceful fallback)
├── auth/
│   ├── login.html                # Email/password login (+ logs event to login_history)
│   ├── signup.html               # Customer registration (+ creates profile row)
│   └── logout.html               # Ends session, clears local auth state, redirects home
├── account/
│   └── profile.html              # General user profile (name, phone, avatar upload, password change)
├── client/
│   ├── dashboard.html            # Active order tracker (Realtime), quick stats, recent orders
│   ├── orders.html               # Client order management/history, detail ticket view, cancel pending
│   ├── favorites.html            # Saved favorite foods (add/remove, one-click add to pickup bag)
│   └── repeat-orders.html        # One-click reorder from any past order (loads into bag/checkout)
├── admin/
│   ├── dashboard.html            # Live KPIs, active queue snapshot, after-hours prep summary
│   ├── queue.html                # Live Orders Board: received -> ready/made -> completed toggles
│   ├── orders.html               # Full Order History + search, filters, after-hours schedule view
│   ├── menu.html                 # Menu CRUD (categories, items, prices, modifiers, Storage photos)
│   ├── users.html                # Customer directory, login history, restrict/ban/remove controls
│   ├── reporting.html            # Sales/order volume, prep-time analytics, peak hours, CSV export
│   └── settings.html             # Business hours, holiday/offline overrides, after-hours kill-switch
└── supabase/                     # Managed with Supabase CLI
    ├── config.toml
    ├── migrations/
    │   ├── 0001_initial_schema.sql
    │   ├── 0002_rls_policies.sql
    │   └── 0003_functions_triggers.sql
    ├── seed.sql                  # Seeds current menu items (M), categories, and business hours
    └── functions/
        ├── place-order/index.ts         # Validates hours, prices, user status; creates order server-side
        ├── admin-manage-user/index.ts   # Ban/restrict/unban/delete user (uses service_role key)
        ├── log-login/index.ts           # Records login event with IP/user-agent metadata
        └── repeat-order/index.ts        # Rebuilds cart snapshot with live menu prices/availability
```

### Page-by-Page Map

#### General User Pages
- **`/auth/signup.html`**: Full name, email, phone (10-digit), password. Validates input, registers in `auth.users`, triggers `profiles` row creation, logs initial sign-in.
- **`/auth/login.html`**: Email + password login. Calls `log-login` Edge Function on success. Checks `profiles.account_status`; if `banned`, signs out immediately and shows a clear support message. Redirects `admin` → `/admin/dashboard.html`, `customer` → `/client/dashboard.html`.
- **`/auth/logout.html`**: Calls `supabase.auth.signOut()`, clears client state (optional prompt to keep/clear pickup bag), shows confirmation and link back to `/index.html`.
- **`/account/profile.html`**: Edit full name, phone, preferred language (`en`/`es`), upload/remove avatar (`avatars` Storage bucket), change password, view personal account status (e.g., restricted warning banner if applicable) and recent login history.

#### Client Pages
- **`/client/dashboard.html`**: Live active order card (Realtime subscription showing `Submitted → Received → Ready / Made → Completed` + pickup time/prep window), quick links to Repeat Orders & Favorites, recent order summary.
- **`/client/orders.html`**: Client order history with search/status filter, itemized receipt/ticket modal, timestamps (`submitted_at`, `ready_at`, `completed_at`), and ability to cancel only while status is `pending` (before kitchen marks `received`).
- **`/client/favorites.html`**: Grid of saved menu items linked to the user's account (`favorite_items` table), toggle heart/save, quick-add directly into the pickup bag.
- **`/client/repeat-orders.html`**: Past orders list with one-click **Reorder** button that checks current menu availability/prices and pushes items into `emg-bag` (opening checkout on `index.html` or inline checkout drawer).

#### Admin Pages
- **`/admin/dashboard.html`**: KPI cards (Orders Today, Active Queue, After-Hours Scheduled, Avg Prep Time, Estimated Revenue), live incoming queue preview, quick toggle for **After-Hours Ordering / Store Override**.
- **`/admin/queue.html`** *(Kitchen / Orders Management)*: Real-time queue board grouped by status (`Pending` → `Received` → `Ready / Made` → `Completed`). Each ticket shows:
  - Order number (`#E1042`) and badge (`LIVE`, `AFTER HOURS`, `BEFORE HOURS`, `NEXT DAY`)
  - Customer name + clickable `tel:` contact number
  - Submitted timestamp + **live elapsed timer** (e.g., `12m 34s`)
  - Requested pickup time / scheduled prep window
  - Itemized dishes, modifiers, extras, special instructions
  - One-tap status toggles: **Mark Received**, **Mark Ready / Made**, **Mark Completed** (plus **Cancel**)
  - When marked Ready, displays locked **Ready in Xm** prep time (`ready_at - submitted_at`).
- **`/admin/orders.html`** *(All Orders + After-Hours Schedule)*:
  - **History tab**: Full searchable/filterable table of all historical orders (date range, status, guest vs. registered, after-hours flag, customer phone/name), expandable ticket details, audit log (`order_status_history`).
  - **After-Hours Schedule tab**: Compiled schedule grouped by **next open prep window** (e.g., *Monday 7:00 AM–7:30 AM*, *7:30 AM–8:00 AM*) showing every order placed after hours, before hours, or for the next day so the kitchen can batch-prep at open.
- **`/admin/menu.html`**: Full CRUD for `menu_categories` and `menu_items`: add/edit/archive dishes, set prices, tags, modifiers (`Meat`, `Protein`), extras, `is_available` (86'd toggle), `is_featured` (hero favorites rail), sort order, and drag/drop photo upload to `menu-images` Storage bucket.
- **`/admin/users.html`**: Customer directory with search, order count, last login, status badge (`active`, `restricted`, `banned`), per-user **Login History** drawer, and actions: **Restrict** (can log in & view history, blocked from placing new orders), **Ban** (blocked from login & ordering), **Unban/Restore**, and **Remove/Delete** (invokes `admin-manage-user` Edge Function with confirmation modal).
- **`/admin/reporting.html`**: Date-range selector (`Today`, `7d`, `30d`, `Custom`), total orders, estimated pay-at-pickup revenue (excl./incl. 6% VA tax), average/median/p95 **prep time**, on-time vs. slow orders, after-hours order share, top-selling items, peak ordering hours heatmap/bar chart (lightweight inline SVG or Chart.js CDN), and **CSV export**.
- **`/admin/settings.html`**:
  - Weekly business hours editor (Mon–Sun open/close/closed, seeded from current `CONFIG.hours`: Mon–Fri 7AM–5PM, Sat 7AM–4PM, Sun Closed)
  - Holiday / offline blackout date overrides (`store_overrides`)
  - Global ordering toggles: `accept_online_orders` (emergency pause), `accept_after_hours_orders` (allow queuing outside business hours), `default_prep_minutes` (default 15), `slot_interval_minutes` (default 15), `tax_rate` (default `0.06` Loudoun County VA)
  - Store announcement banner message toggle (syncs with `#announce` on `index.html`).

---

## 3. Database Schema (Supabase Postgres)

### Core Tables

1. **`profiles`** (extends `auth.users`, 1:1 on `id`)
   - `id` (`uuid` PK, FK → `auth.users.id` ON DELETE CASCADE)
   - `email` (`text`, mirrored for admin lookup)
   - `full_name` (`text` NOT NULL)
   - `phone` (`text`)
   - `avatar_url` (`text`)
   - `role` (`text` NOT NULL DEFAULT `'customer'`, CHECK IN `('customer', 'admin')`)
   - `account_status` (`text` NOT NULL DEFAULT `'active'`, CHECK IN `('active', 'restricted', 'banned')`)
   - `status_reason` (`text`)
   - `status_updated_at` (`timestamptz`)
   - `status_updated_by` (`uuid` FK → `profiles.id` ON DELETE SET NULL)
   - `preferred_lang` (`text` NOT NULL DEFAULT `'en'`, CHECK IN `('en', 'es')`)
   - `created_at` (`timestamptz` DEFAULT `now()`), `updated_at` (`timestamptz` DEFAULT `now()`)

2. **`login_history`**
   - `id` (`uuid` PK DEFAULT `gen_random_uuid()`)
   - `user_id` (`uuid` FK → `profiles.id` ON DELETE SET NULL) — `SET NULL` preserves audit history if a user is removed
   - `email_attempted` (`text`)
   - `event_type` (`text` NOT NULL, CHECK IN `('login_success', 'login_blocked_banned', 'logout')`)
   - `ip_address` (`inet` / `text`)
   - `user_agent` (`text`)
   - `logged_in_at` (`timestamptz` NOT NULL DEFAULT `now()`)

3. **`menu_categories`**
   - `id` (`text` PK — e.g., `'bk'`, `'gr'`, `'hs'`, `'sl'`)
   - `name_en` (`text` NOT NULL), `name_es` (`text`)
   - `tip_en` (`text`), `tip_es` (`text`)
   - `sort_order` (`int` NOT NULL DEFAULT 0)
   - `is_active` (`boolean` NOT NULL DEFAULT true)

4. **`menu_items`**
   - `id` (`text` PK — slug matching current `M[].id`, e.g., `'burrito'`, `'pupusa'`)
   - `category_id` (`text` FK → `menu_categories.id`)
   - `name` (`text` NOT NULL)
   - `description` (`text`)
   - `favorite_blurb` (`text`)
   - `price_cents` (`int` NULLABLE — `NULL` means "Price at counter")
   - `tags` (`text[]` DEFAULT `'{}'`)
   - `modifier_group_name` (`text`) — e.g., `'Meat'`, `'Protein'`
   - `modifier_options` (`text[]` DEFAULT `'{}'`)
   - `extras_options` (`text[]` DEFAULT `'{}'`)
   - `image_path` (`text`) — path inside `menu-images` Storage bucket
   - `image_url` (`text`) — public URL or fallback sample URL
   - `is_featured` (`boolean` NOT NULL DEFAULT false)
   - `is_available` (`boolean` NOT NULL DEFAULT true) — quick 86/out-of-stock toggle
   - `in_store_only` (`boolean` NOT NULL DEFAULT false) — maps to current `nobag`
   - `sort_order` (`int` NOT NULL DEFAULT 0)
   - `created_at`, `updated_at` (`timestamptz`)

5. **`favorite_items`**
   - `user_id` (`uuid` FK → `profiles.id` ON DELETE CASCADE)
   - `menu_item_id` (`text` FK → `menu_items.id` ON DELETE CASCADE)
   - `saved_at` (`timestamptz` DEFAULT `now()`)
   - Primary Key: `(user_id, menu_item_id)`

6. **`orders`**
   - `id` (`uuid` PK DEFAULT `gen_random_uuid()`)
   - `order_number` (`text` UNIQUE NOT NULL — e.g., `'E1001'`, generated via Postgres sequence)
   - `user_id` (`uuid` NULLABLE FK → `profiles.id` ON DELETE SET NULL) — `NULL` for guest orders
   - `customer_name` (`text` NOT NULL)
   - `customer_phone` (`text` NOT NULL)
   - `is_guest` (`boolean` NOT NULL DEFAULT true)
   - `status` (`text` NOT NULL DEFAULT `'pending'`, CHECK IN `('pending', 'received', 'ready', 'completed', 'cancelled')`)
   - `placed_window` (`text` NOT NULL, CHECK IN `('during_hours', 'before_hours', 'after_hours', 'next_day', 'offline_override')`)
   - `is_after_hours` (`boolean` NOT NULL DEFAULT false)
   - `requested_pickup_label` (`text` NOT NULL — e.g., `'ASAP'`, `'Today 12:15PM'`, `'Tomorrow 7:15AM'`)
   - `scheduled_for` (`timestamptz` NOT NULL) — exact timestamp for compiling prep schedules
   - `prep_window_start` (`timestamptz`) — start of target kitchen prep window (next open if placed after hours)
   - `prep_window_end` (`timestamptz`)
   - `submitted_at` (`timestamptz` NOT NULL DEFAULT `now()`)
   - `received_at` (`timestamptz`)
   - `ready_at` (`timestamptz`)
   - `completed_at` (`timestamptz`)
   - `cancelled_at` (`timestamptz`)
   - `prep_duration_seconds` (`int` GENERATED/computed: `EXTRACT(EPOCH FROM (ready_at - submitted_at))::int` or updated by trigger when `ready_at` is set)
   - `subtotal_cents` (`int` NOT NULL)
   - `tax_rate` (`numeric(5,4)` NOT NULL DEFAULT `0.0600`)
   - `tax_cents` (`int` NOT NULL)
   - `total_cents` (`int` NOT NULL)
   - `has_unpriced_items` (`boolean` NOT NULL DEFAULT false)
   - `notes` (`text`)
   - **Future Square-ready fields (unused in v1):**
     - `payment_status` (`text` NOT NULL DEFAULT `'pay_at_pickup'`, CHECK IN `('pay_at_pickup', 'unpaid', 'paid', 'refunded')`)
     - `payment_provider` (`text` NULLABLE — future: `'square'`)
     - `external_payment_id` (`text` NULLABLE)
   - `created_at`, `updated_at` (`timestamptz`)

7. **`order_items`**
   - `id` (`uuid` PK DEFAULT `gen_random_uuid()`)
   - `order_id` (`uuid` NOT NULL FK → `orders.id` ON DELETE CASCADE)
   - `menu_item_id` (`text` FK → `menu_items.id` ON DELETE SET NULL)
   - `item_name` (`text` NOT NULL) — snapshot at order time (preserves history even if menu changes)
   - `unit_price_cents` (`int` NULLABLE) — snapshot at order time
   - `quantity` (`int` NOT NULL CHECK (`quantity > 0`))
   - `selected_option` (`text`)
   - `extras` (`text[]` DEFAULT `'{}'`)
   - `special_instructions` (`text`)
   - `line_total_cents` (`int` NOT NULL DEFAULT 0)

8. **`order_status_history`** (immutable audit log)
   - `id` (`uuid` PK DEFAULT `gen_random_uuid()`)
   - `order_id` (`uuid` NOT NULL FK → `orders.id` ON DELETE CASCADE)
   - `from_status` (`text`)
   - `to_status` (`text` NOT NULL)
   - `changed_by` (`uuid` FK → `profiles.id` ON DELETE SET NULL)
   - `note` (`text`)
   - `changed_at` (`timestamptz` NOT NULL DEFAULT `now()`)

9. **`business_hours`**
   - `day_of_week` (`smallint` PK, `0` = Sunday … `6` = Saturday)
   - `is_open` (`boolean` NOT NULL)
   - `open_time` (`time` NULLABLE — e.g., `'07:00'`)
   - `close_time` (`time` NULLABLE — e.g., `'17:00'`)
   - `updated_at` (`timestamptz` DEFAULT `now()`)

10. **`store_overrides`** (holidays, snow days, early closes, special hours)
    - `id` (`uuid` PK DEFAULT `gen_random_uuid()`)
    - `override_date` (`date` UNIQUE NOT NULL)
    - `is_closed` (`boolean` NOT NULL DEFAULT true)
    - `open_time` (`time` NULLABLE)
    - `close_time` (`time` NULLABLE)
    - `reason` (`text`)
    - `created_by` (`uuid` FK → `profiles.id` ON DELETE SET NULL)
    - `created_at` (`timestamptz` DEFAULT `now()`)

11. **`store_settings`** (singleton row, `id = 1`)
    - `id` (`smallint` PK DEFAULT `1` CHECK (`id = 1`))
    - `timezone` (`text` NOT NULL DEFAULT `'America/New_York'`)
    - `accept_online_orders` (`boolean` NOT NULL DEFAULT true)
    - `accept_after_hours_orders` (`boolean` NOT NULL DEFAULT true)
    - `default_prep_minutes` (`int` NOT NULL DEFAULT 15)
    - `slot_interval_minutes` (`int` NOT NULL DEFAULT 15)
    - `tax_rate` (`numeric(5,4)` NOT NULL DEFAULT `0.0600`)
    - `tax_label` (`text` NOT NULL DEFAULT `'VA sales tax (6%)'`)
    - `announcement_enabled` (`boolean` NOT NULL DEFAULT true)
    - `announcement_text` (`text`)
    - `updated_at` (`timestamptz` DEFAULT `now()`)

### Key Indexes & Views
- Indexes: `orders(status, scheduled_for)`, `orders(user_id, submitted_at DESC)`, `orders(is_after_hours, prep_window_start)`, `orders(submitted_at DESC)`, `login_history(user_id, logged_in_at DESC)`.
- View `v_after_hours_schedule`: aggregates orders where `is_after_hours = true` and `status IN ('pending', 'received')`, grouped by `prep_window_start` / `prep_window_end` with item counts.
- View `v_daily_order_metrics`: powers `/admin/reporting.html` (count, revenue cents, avg prep seconds, after-hours count per date in `America/New_York`).

---

## 4. Supabase Storage Buckets

| Bucket | Visibility | Purpose | Upload Rules | Read Rules |
|---|---|---|---|---|
| `menu-images` | **Public** | Dish photos for storefront & menu CRUD (replaces Unsplash samples gradually) | Admin only, `image/jpeg`, `image/png`, `image/webp`, max 5 MB | Public read |
| `avatars` | **Public** (or signed) | User profile avatars | Authenticated user can write only to `<user_id>/*`, max 2 MB | Public read (or owner + admin) |

---

## 5. Supabase Edge Functions

| Function | Auth | Purpose |
|---|---|---|
| `place-order` | Public (guest) **or** Bearer JWT (client) | Validates store status & `accept_online_orders` / `accept_after_hours_orders`; rejects `restricted`/`banned` logged-in users; computes authoritative prices/tax server-side from `menu_items`; classifies `placed_window` (`during_hours`, `before_hours`, `after_hours`, `next_day`, `offline_override`); computes `prep_window_start`/`end`; inserts `orders`, `order_items`, and initial `order_status_history`; returns order ticket payload. |
| `log-login` | Bearer JWT | Writes login/logout event into `login_history` using server-visible IP header (`x-forwarded-for`) and `user-agent`. |
| `admin-manage-user` | Admin JWT only (checked server-side) | Uses `service_role` key to **restrict**, **ban** (sets `account_status = 'banned'` + Supabase Auth `ban_duration`), **unban**, or **delete** (`auth.admin.deleteUser()`) a user while preserving anonymized order/login history via `ON DELETE SET NULL`. |
| `repeat-order` | Client JWT only | Reads a past order owned by the user, joins against current `menu_items`, flags any unavailable/archived items, and returns an up-to-date bag array for reorder. |

---

## 6. Row-Level Security (RLS) Policy Matrix

Enable RLS on **every** table. Use a helper SQL function `public.is_admin()` (`SECURITY DEFINER`, checks `profiles.role = 'admin' AND account_status = 'active'`).

| Table | Anon (Guest) | Authenticated Client | Admin |
|---|---|---|---|
| `profiles` | None | `SELECT`/`UPDATE` own row (cannot modify `role` or `account_status`) | Full `SELECT`/`UPDATE` |
| `login_history` | None | `SELECT` own rows only | `SELECT` all |
| `menu_categories` | `SELECT` active | `SELECT` active | Full CRUD |
| `menu_items` | `SELECT` | `SELECT` | Full CRUD |
| `favorite_items` | None | Full CRUD on own rows | `SELECT` all |
| `orders` | Insert via `place-order` Edge Function only; no direct table read | `SELECT` own orders; cancel own while `status = 'pending'` | Full `SELECT`/`UPDATE` |
| `order_items` | None | `SELECT` items of own orders | Full `SELECT` |
| `order_status_history` | None | `SELECT` for own orders | `SELECT`/`INSERT` |
| `business_hours` | `SELECT` | `SELECT` | Full CRUD |
| `store_overrides` | `SELECT` | `SELECT` | Full CRUD |
| `store_settings` | `SELECT` | `SELECT` | `UPDATE` |

---

## 7. Realtime & Order Lifecycle

### Status Flow
```text
pending (submitted) ──► received (kitchen accepted) ──► ready (made & waiting) ──► completed (picked up)
       │                        │
       └──► cancelled           └──► cancelled (admin only)
```

### Timestamps & Prep Time Calculation
- `submitted_at`: set on insert by `place-order`.
- `received_at`: set automatically by DB trigger when status transitions to `'received'`.
- `ready_at`: set automatically by DB trigger when status transitions to `'ready'`.
- `completed_at`: set automatically by DB trigger when status transitions to `'completed'`.
- **Prep duration**: `ready_at - submitted_at` (displayed as `Xm Ys` on admin queue/history/reports; live ticking elapsed timer while status is `pending` or `received`).

### Realtime Channels
- **Admin Queue (`admin/queue.html`)**: subscribes to `postgres_changes` on `public.orders` (`INSERT`, `UPDATE`). Plays an optional subtle chime + highlights new incoming orders.
- **Client Dashboard (`client/dashboard.html`)**: subscribes to `postgres_changes` on `public.orders` filtered by `user_id=eq.<uid>`. Status pills update instantly with zero page refresh.

---

## 8. Branding & UI Style Guide (Derived from `index.html`)

All new auth, client, and admin pages **must** reuse the existing **Epic Market & Grill** design language so the dashboards feel like the same neighborhood counter brand—warm, fast, friendly, and no-fuss.

### Brand Voice & Concept
- **Voice:** Warm neighborhood grill — direct, friendly, generous, plain English.
- **Visual metaphor:** The counter menu board + the paper pickup ticket (dashed monospace cards for order tickets).

### Color Palette (CSS Custom Properties — Light & Dark Mode)

Extract these exact tokens from [index.html](file:///c:/Users/rruke/epicgrilldemo/epicgrilldemo/index.html) into `assets/css/tokens.css`:

| Token | Light Mode | Dark Mode | Usage |
|---|---|---|---|
| `--bg` | `#FAF8F5` (Warm Cream) | `#16120F` (Espresso Black) | Page background |
| `--card` | `#FFFFFF` | `#221C18` | Cards, panels, drawers, tables |
| `--soft` | `#F3ECE2` | `#1E1915` | Secondary sections, subtle surfaces |
| `--ink` | `#1C1917` (Charcoal) | `#F3EEE8` (Warm Off-White) | Primary text |
| `--mute` | `#6B625A` | `#B5AA9F` | Secondary labels, timestamps, captions |
| `--line` | `#E8E1D7` | `#3A302A` | Hairline borders & dividers |
| `--chili` | `#C84B31` (Chili Terracotta) | `#E2603F` | Primary CTAs, active indicators, brand accent, errors/ban badges |
| `--herb` | `#2D6A4F` (Herb Green) | `#63B18B` | Open status, Ready/Completed pills, success banners |
| `--amber` | `#E0A23B` | `#E0A23B` | Focus rings, star ratings, Pending/After-Hours warning badges |
| `--dark` | `#1C1917` | `#1C1917` | Utility bars, dark banners, admin sidebar option |

### Typography
- **Brand wordmark:** `Bricolage Grotesque` (700) — `Epic ` in `--ink` + `Market & Grill` in `--chili`.
- **Headings (`h1`, `h2`, `h3`):** `Archivo` (800/900), tight line-height `1.05`.
- **Body & UI:** `Inter` (400/500/600/700), base `16px / 1.55`.
- **Order tickets / order numbers / durations:** `ui-monospace, Menlo, monospace` inside dashed borders (`.ticket` style already in `index.html`).

### Component & Interaction Standards
- **Border radius:** Cards `16px–18px`, inputs `10px`, primary buttons & status pills `999px` (pill).
- **Touch targets:** Minimum `44px`–`48px` height on all buttons, toggles, and inputs (mobile/tablet-friendly for kitchen staff).
- **Focus accessibility:** `outline: 3px solid var(--amber); outline-offset: 2px;`.
- **Order status pill mapping:**
  - `pending`: `--amber` tint + dark amber text
  - `received`: `--ink` soft tint / dark neutral badge
  - `ready`: `--herb` solid background + white text (high visibility for counter pickup)
  - `completed`: `--soft` background + `--mute` text with check icon
  - `cancelled`: `--chili` soft tint + `--chili` text
  - `after_hours` / `before_hours` / `next_day`: outlined `--amber` pill with clock icon
- **Account status pill mapping:**
  - `active`: `--herb` tint
  - `restricted`: `--amber` tint
  - `banned`: `--chili` solid / tint
- **Theme support:** Respect `color-scheme: light dark` and optional `:root[data-theme="light"|"dark"]` toggle in user profile/header.
- **Reduced motion:** Honor `@media (prefers-reduced-motion: reduce)`.

---

## 9. Step-by-Step Implementation Roadmap

### Phase 1: Supabase Project & Database Setup
1. Create a Supabase project (dev + prod recommended) and note `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`.
2. Initialize Supabase CLI locally (`supabase init`) inside the repo.
3. Write `0001_initial_schema.sql` with all 11 tables, sequences (`order_number`), constraints, indexes, and reporting/after-hours views.
4. Write `0002_rls_policies.sql` including `is_admin()` and all policies from Section 6.
5. Write `0003_functions_triggers.sql` for:
   - Auto-creating `profiles` row on `auth.users` signup
   - Auto-updating `updated_at` timestamps
   - Auto-setting `received_at`, `ready_at`, `completed_at`, `cancelled_at`, and `prep_duration_seconds` on status changes
   - Appending to `order_status_history` on every status change
6. Create `seed.sql` migrating all current items from `M` in `index.html`, `CATS`, `TIPS`, and `CONFIG.hours` (Mon–Fri 7–5, Sat 7–4, Sun Closed).
7. Create Storage buckets `menu-images` and `avatars` with bucket RLS policies.
8. Create the first admin account manually via Supabase Auth and promote `profiles.role = 'admin'`.

### Phase 2: Edge Functions
1. Implement & deploy `place-order` (server-side validation, pricing, tax, hours/after-hours classification, prep-window calculation, restricted/banned enforcement).
2. Implement & deploy `log-login` (audit trail into `login_history`).
3. Implement & deploy `admin-manage-user` (restrict, ban, unban, delete via `service_role` key).
4. Implement & deploy `repeat-order` (live price/availability verification for reorder).
5. Enable Supabase Realtime replication on `public.orders`.

### Phase 3: Shared Frontend Foundation & Branding Extraction
1. Extract CSS custom properties and base styles from `index.html` into `assets/css/tokens.css`, `assets/css/base.css`, and `assets/css/app.css`.
2. Create `assets/js/config.js`, `supabase-client.js`, `auth-guard.js`, `hours.js`, `ui.js`, and `menu-store.js`.
3. Update `index.html` to:
   - Load menu, hours, overrides, and announcement banner from Supabase (with static fallback if offline).
   - Add navigation links for **Sign In / Account** (or **Dashboard** when signed in).
   - Wire bag checkout **Submit Order** button to call `place-order` Edge Function instead of demo random order numbers.
   - Pre-fill name/phone for logged-in clients and show heart/favorite toggle on menu items.

### Phase 4: General User Auth & Profile Pages
1. Build `auth/signup.html`, `auth/login.html`, and `auth/logout.html` using the brand design system.
2. Enforce `banned` block on login and log every login/blocked/logout event via `log-login`.
3. Build `account/profile.html` with profile editing, password update, avatar upload to `avatars` bucket, and personal login history.

### Phase 5: Client Dashboards
1. Build `client/dashboard.html` with Realtime active order tracker and recent orders.
2. Build `client/orders.html` with order history, ticket detail modal, and cancel-while-pending action.
3. Build `client/favorites.html` wired to `favorite_items` + add-to-bag button.
4. Build `client/repeat-orders.html` wired to `repeat-order` Edge Function + redirect to bag checkout.

### Phase 6: Admin Dashboards
1. Build `admin/dashboard.html` with live KPI cards, queue snapshot, and quick store/after-hours toggle.
2. Build `admin/queue.html` with Realtime order board, live elapsed timers, customer name/phone, and one-tap **Received / Ready / Completed** toggles.
3. Build `admin/orders.html` with full searchable history + **After-Hours Prep Schedule** tab compiled by next open prep window.
4. Build `admin/menu.html` with full menu item CRUD, modifier editor, 86/availability toggle, and `menu-images` Storage upload.
5. Build `admin/users.html` with user list, login history viewer, and restrict/ban/unban/delete actions calling `admin-manage-user`.
6. Build `admin/reporting.html` with date filters, prep-time analytics, after-hours share, top items, and CSV export.
7. Build `admin/settings.html` with weekly hours, holiday/offline overrides, tax/prep defaults, announcement banner, and ordering kill-switches.

### Phase 7: Verification, Security & Launch Checklist
1. **RLS testing:** Verify anon cannot read `orders`/`profiles`/`login_history`; client A cannot read client B's orders; restricted user cannot place orders; banned user cannot log in.
2. **After-hours testing:** Simulate submitting orders before open, after close, on Sunday, and on a holiday override — confirm `placed_window`, `is_after_hours`, and `prep_window_start` compile properly in `admin/orders.html`.
3. **Kill-switch testing:** Toggle `accept_after_hours_orders = false` and `accept_online_orders = false` and confirm `place-order` rejects gracefully with user-friendly messaging.
4. **Realtime testing:** Place an order from guest/client browser, watch it appear instantly in `admin/queue.html`, toggle `received → ready → completed`, and confirm live updates on `client/dashboard.html` plus accurate `prep_duration_seconds`.
5. **Media & Storage testing:** Upload dish photos and user avatars; confirm size/MIME checks and public display.
6. **Sentry verification:** Trigger a controlled test error on a dashboard page to verify reporting matches `SENTRY_GUIDE.md`.
7. **Deployment:** Deploy static files (Vercel / Netlify / GitHub Pages) and confirm Supabase redirect URLs + CORS origins on Edge Functions match the production domain.

---

## 10. Future Phase: Square Payments Integration (Not in v1)

When ready to add online payments later:
- Reuse `orders.payment_status`, `orders.payment_provider = 'square'`, and `orders.external_payment_id`.
- Add a `create-square-checkout` Edge Function (or Square Web Payments SDK token flow) and a `square-webhook` Edge Function to flip `payment_status` to `'paid'` / `'refunded'` cleanly without refactoring the core order queue or dashboards.
