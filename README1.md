# Abu Khater Menu (customer ordering app)

The customer-facing menu and ordering app for Abu Khater restaurant: browse the menu, build a cart, place a delivery or pickup order, pay, and track it.
Used by customers on their phones, as a website and as an Android app wrapped by Capacitor.
It has no server of its own. It is a static React build that talks to Supabase directly.

## Architecture

- React 19, Vite 7, Tailwind 4, React Router 7, `@supabase/supabase-js` (`package.json`).
- Path to the database: page → `src/services/api/*` → `src/services/supabase/supabaseClient.js` → Supabase project `htpnxizfqmnnkhemvmdz`, authenticated with the anon key from `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (`src/core/config/index.js`; it also accepts `REACT_APP_SUPABASE_URL` and `VITE_SUPABASE_KEY` as fallbacks).
- No API layer and no server routes. Every write is a Postgres function called with `supabase.rpc(...)`, a Storage upload, or a Supabase Auth OTP call.
- The real business logic is in the database functions `create_order`, `get_customer_order_tracking`, `get_customer_recent_orders`, `submit_reservation` and `submit_feedback`. Their SQL is committed in the dashboard repository under `supabase/`, not here.
- What lives here is display logic: `src/core/utils/pricingEngine.js` decides an item's commercial type and its price text, and `src/core/utils/calculations.js` computes the delivery and service fees for the customer to see.

## System map (identical in both repositories)

Both apps are static clients for the same Supabase project, `htpnxizfqmnnkhemvmdz`. Neither app calls the other. Everything they share, they share through this database.

| Entity | Written by | Read by | Owned in the database by |
| --- | --- | --- | --- |
| `menu_items` | Dashboard (`createMenuItem`, `updateMenuItem`, `deleteMenuItem`, `updateMenuItemStatus`) | Menu (nested select), Dashboard | direct table writes; `update_menu_item_status`, `toggle_menu_item_availability`, `get_menu_items_admin` |
| `categories` | Dashboard (`createCategory`, `updateCategory`, `deleteCategory`) | Menu (joined through `menu_items`), Dashboard | direct table writes |
| `menu_item_variants`, `menu_item_option_groups`, `menu_item_options` | nothing in either repository | Menu (nested select) | none |
| `orders`, `order_items` | Menu (`create_order`), Dashboard (`create_manual_order`, `transition_order_status`, `verify_order_payment`, pilot RPCs) | Dashboard (`fetchOrders` with `order_items`), Menu (tracking RPCs, and a realtime subscription on `orders` in the tracking modal) | `create_order`, `create_manual_order`, `transition_order_status` |
| `delivery` (pilots) | Dashboard (insert/update/delete, `toggle_pilot_shift`, `assign_order_to_pilot`) | Dashboard | `toggle_pilot_shift`, `assign_order_to_pilot` |
| `shifts` | Dashboard (`createShift`, `open_shift`, `close_shift`) | Dashboard; `create_order` attaches the open shift | `open_shift`, `close_shift`, `assign_shift_to_order_trigger` |
| `reservations` | Menu (`submit_reservation`) | Dashboard (`fetchReservations`, `updateReservationStatus`, `deleteReservation`) | `submit_reservation` |
| `feedback` | Menu (`submit_feedback`) | Dashboard (`fetchFeedbacks`, `deleteFeedback`) | `submit_feedback` |
| `restaurant_settings` | Dashboard (`updateRestaurantSetting`) | Menu (`settingsService.fetchRestaurantSettings`), Dashboard | `_get_setting` (read helper) |
| `app_config` | Dashboard (`updateAppConfig`) | Dashboard only | none |
| `delivery_zones` | nothing in either repository | Menu (`fetchDeliveryZones`), `create_order` | none |
| `staff_roles` | nothing in either repository (accounts made in the database) | Dashboard (`get_my_staff_profile`, direct read as fallback) | `get_my_staff_profile`, `current_staff_role` |
| `applied_mutations` | database only | database only | `_claim_mutation`, `_finish_mutation` |
| `order_status_history`, `order_assignments` | database only | nothing in either repository | `_log_order_status`, `transition_order_status`, `assign_order_to_pilot` |
| `telegram_logs` | database only | nothing in either repository | `send_telegram_message` |
| Storage bucket `payment-screenshots` | Menu (order and reservation receipts), Dashboard (reservation receipts) | Dashboard (signed URLs) | policies in `supabase/migrations/20261001_phase5_private_storage.sql` |

Rules that hold across both apps:

- The anon key is the only credential either client has. Every server-side rule must be an RPC or an RLS policy; the browser is not trusted.
- Money is computed twice: in the browser for display, and again inside `create_order` for the amount charged. The database wins.
- Order status is one state machine, `_canonical_order_status` in `supabase/canonical_order_state_machine.sql` of the dashboard repo: `pending` → `preparing` → `ready` → `driver_assigned` → `out_for_delivery` → `delivered`, with `failed_delivery` and `cancelled` as exits.
- Neither repository contains a `CREATE TABLE` for `orders`, `order_items`, `menu_items`, `categories`, `menu_item_variants`, `shifts`, `delivery`, `reservations`, `feedback`, `order_status_history` or `order_assignments`. The schema lives in the database, not in git.

## Routes

- `/` `src/pages/MenuPage.jsx`: the menu grouped by category, with search and the cart bar. Reads `menu_items` with `categories`, `menu_item_variants`, `menu_item_option_groups` and `menu_item_options`, plus `restaurant_settings` and `delivery_zones` through `CartContext`. Writes nothing.
- `/review` `src/pages/ReviewPage.jsx`: cart review and quantity edits, local state only.
- `/customer` `src/pages/CustomerPage.jsx`: name, two phones, order type, address, and location by GPS, map or a fixed area (`locationMethod` in `src/core/context/CartContext.jsx:15`). Writes nothing.
- `/payment` `src/pages/PaymentPage.jsx`: payment method, optional transfer screenshot, phone OTP, then `create_order`. The screenshot goes to the `payment-screenshots` bucket; the OTP uses `supabase.auth.signInWithOtp` and `verifyOtp` in `src/components/common/PhoneOtpModal.jsx`.
- `/track` `src/pages/TrackPage.jsx`: `get_customer_order_tracking` and `get_customer_recent_orders`, behind the same OTP modal.
- Modals outside the routes: `ReservationModal` (`submit_reservation`), `FeedbackModal` (`submit_feedback`), `OrderTrackingModal` (live status by a realtime subscription on `orders`).

## Modules that matter

- `src/services/api/menuService.js`: fetches the menu, caches it for 60 seconds, and maps each row (image URL, category, variants, option groups).
- `src/services/api/orderService.js`: `submitOrder` uploads the receipt and calls `create_order`; also the two tracking RPCs.
- `src/services/api/settingsService.js`: `restaurant_settings` and `delivery_zones` with a 60 second cache, and a realtime subscription on those two tables only.
- `src/services/api/reservationService.js`, `src/services/api/feedbackService.js`: RPC wrappers for the two modals.
- `src/core/utils/pricingEngine.js`: classifies items from hardcoded Arabic name sets, normalises weight variants, formats card prices and line names.
- `src/core/utils/cartUtils.js`: the cart key (product + variant + sorted options) and the unit price (variant price + option deltas).
- `src/core/utils/calculations.js`: haversine distance, delivery fee and service fee, for display.
- `src/core/utils/googleDrive.js`: rewrites Google Drive links into `drive.google.com/thumbnail?id=...&sz=w400`.
- `src/core/context/CartContext.jsx`: cart, location method, and the totals shown on the review and payment pages.
- `src/components/common/TurnstileWidget.jsx`: Cloudflare Turnstile; the token is sent to the RPCs as `p_turnstile_token`.
- `capacitor.config.json` and `android/`: the Android shell, which loads the deployed site instead of a bundled copy.

## Local setup

Environment variables actually read by the code: `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (required), `VITE_TURNSTILE_SITE_KEY` (optional, the widget only). `.env.example` is the template.

```bash
npm install
npm run dev      # vite
npm run build    # vite build -> dist/
npm run preview
npm run lint
```

Deployment: `vercel.json` rewrites every path to `index.html`. `capacitor.config.json` points the Android app at `https://abu-khater-menu.vercel.app` with `cleartext` and `allowNavigation` for that host. `.github/workflows/build-apk.yml` builds the APK on every push to `main` and needs the repository secrets `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

## Known issues (verified in this repository)

- Variants and options are never charged. `create_order` prices each line from `menu_items.price` and stores `menu_items.name`; the `selected_variant` and `selected_options` that `src/services/api/orderService.js:69` sends are not read by the SQL. A quarter-kilo grill or a sandwich with an add-on is charged the base price.
- Item notes are dropped. `orderService.js` sends `notes` on each line; the current `create_order` (dashboard repo, phase 11 migration) inserts `order_items` without a notes column.
- The fixed-area delivery fee never applies. The app sends `location_method: 'fixed'` (`CartContext.jsx:15`, `CustomerPage.jsx:107`) and `create_order` takes the zone branch only when the value is `'fixed_zone'`, so a customer who picks an area falls through to the GPS branch or the base fee.
- The Turnstile secret reaches the browser. `settingsService.fetchRestaurantSettings` selects `key, value` for every row of `restaurant_settings`, and the secret is stored there as `turnstile_secret_key` (dashboard repo, phase 9 migration).
- The fee shown can differ from the fee charged. `calculations.js:44` rounds to the nearest step with `Math.round`; `create_order` rounds up with `ceil` by the same step.
- Commercial type depends on exact Arabic item names. `pricingEngine.js` classifies from hardcoded sets (`WEIGHT_PRODUCT_NAMES`, `PORTION_PRODUCT_NAMES`, category names such as `مشويات` and `سندوتشات`). Renaming an item in the dashboard changes its type and its price text with no code change.
- A bread option group is removed when the item also has variants (`menuService.js:152`, the `نوع العيش` filter), so those items lose the bread choice.
- Menu images are always 400 px wide (`googleDrive.js`, `sz=w400`).
- A line can be priced from a different item. When the id lookup misses, `create_order` falls back to `OR name = trim(...)`, so a matching name wins.
- The captcha is off unless the database says otherwise. `_verify_turnstile` returns true when `turnstile_enabled` is not `'true'` or the secret is empty.

## Intended but not implemented

- A complete immutable snapshot of each order line (variant, options, notes). Only name, quantity, unit price and total are stored, and the variant survives only as text inside the name.
- A client fallback that inserts the order and its items directly when the RPC fails. `submitOrder` throws; there is no fallback and no offline queue.
- Live availability. The app subscribes to `restaurant_settings`, `delivery_zones` and `orders`, never to `menu_items`, so an item going out of stock is noticed on the next menu fetch.
