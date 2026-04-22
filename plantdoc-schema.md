# PlantDoc — MongoDB Schema

**Conventions used across every collection:**
- Every document has `_id` (ObjectId), `created_at`, `updated_at`, `deleted_at` (null unless soft-deleted).
- Relationships use `ObjectId` references (reference-based, not embedded), except where embedding a small sub-array is clearly a win (noted inline).
- Images stored as `BinData` directly on the doc, with a `content_type` sibling field (e.g., `"image/jpeg"`).
- Enum values are written as lowercase strings.
- Timestamps are ISODate.

---

## 1. `users` — base auth record for all roles

One collection for authentication, with a `role` discriminator. Role-specific data lives in its own collection (`farmers`, `experts`, `companies`, `drivers`) and references the user via `user_id`.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `full_name` | String | from register form |
| `email` | String | unique index |
| `phone` | String | |
| `password_hash` | String | bcrypt/argon2 — never store plain |
| `role` | String | enum: `farmer`, `expert`, `company`, `driver`, `company_owner` |
| `avatar` | { data: BinData, content_type: String } | nullable |
| `is_active` | Boolean | default true |
| `last_login_at` | ISODate | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ email: 1 }` unique, `{ role: 1 }`

---

## 2. `farmers` — farmer-specific profile

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `user_id` | ObjectId → users | unique |
| `location` | String | e.g., "Willamette Valley, OR" |
| `bio` | String | |
| `joined_at` | ISODate | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ user_id: 1 }` unique

---

## 3. `fields` — farmer's individual plots/sectors

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `farmer_id` | ObjectId → farmers | |
| `name` | String | e.g., "Sector B" |
| `crop_type` | String | e.g., "Tomato", "Corn" — free text or enum |
| `area_acres` | Number | |
| `location` | String | |
| `crops_count` | Number | e.g., 12,500 plants monitored |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ farmer_id: 1 }`

---

## 4. `experts` — expert-specific profile

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `user_id` | ObjectId → users | unique |
| `specialization` | String | locked after creation (e.g., "Pharma") |
| `years_experience` | Number | |
| `bio` | String | |
| `location` | String | |
| `expertise_tags` | [String] | embedded — small, always read with expert |
| `cases_reviewed` | Number | denormalized counter |
| `accuracy_rate` | Number | denormalized, 0–100 |
| `is_verified` | Boolean | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ user_id: 1 }` unique, `{ expertise_tags: 1 }`

---

## 5. `companies` — company-specific profile (acts as the warehouse)

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `owner_user_id` | ObjectId → users | the company_owner account |
| `name` | String | e.g., "AgriChem Co." |
| `address` | String | |
| `phone` | String | |
| `email` | String | |
| `description` | String | |
| `logo` | { data: BinData, content_type: String } | |
| `is_verified` | Boolean | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ owner_user_id: 1 }`, `{ name: 1 }`

---

## 6. `drivers` — delivery drivers (belong to a company)

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `user_id` | ObjectId → users | unique |
| `company_id` | ObjectId → companies | |
| `driver_code` | String | e.g., "DRV-017" |
| `vehicle_type` | String | enum: `truck`, `van`, `motorcycle` |
| `vehicle_plate` | String | e.g., "PLT-8832" |
| `license_number` | String | |
| `is_available` | Boolean | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ user_id: 1 }` unique, `{ company_id: 1 }`, `{ driver_code: 1 }` unique

---

## 7. `products` — master catalog (shared across companies)

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `name` | String | e.g., "Copper Shield Max" |
| `category` | String | enum: `fungicide`, `pesticide`, `herbicide`, `fertilizer`, `nutrient_booster`, `other` |
| `active_ingredient` | String | |
| `description` | String | |
| `form` | String | enum: `liquid`, `powder`, `granular`, `concentrate` |
| `unit` | String | e.g., "L", "kg", "ml" |
| `default_image` | { data: BinData, content_type: String } | |
| `tags` | [String] | e.g., `["organic_certified", "fast_acting"]` |
| `treats_diseases` | [String] | e.g., `["Early Blight", "Downy Mildew"]` |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ name: 1 }`, `{ category: 1 }`, `{ treats_diseases: 1 }`, `{ tags: 1 }`

---

## 8. `product_listings` — per-company pricing & stock

This is the marketplace layer. Same product, many companies, different prices/stock.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `product_id` | ObjectId → products | |
| `company_id` | ObjectId → companies | |
| `sku` | String | company-specific SKU |
| `price` | Number | |
| `currency` | String | default "USD" |
| `stock_quantity` | Number | company = warehouse |
| `stock_status` | String | enum: `in_stock`, `low_stock`, `out_of_stock` — derived/denormalized |
| `is_active` | Boolean | company can pause a listing |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ product_id: 1, company_id: 1 }` unique compound, `{ company_id: 1 }`, `{ stock_status: 1 }`

---

## 9. `diagnoses` — the AI diagnosis record (the heart of the platform)

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `farmer_id` | ObjectId → farmers | |
| `field_id` | ObjectId → fields | nullable — farmer may not specify |
| `plant_image` | { data: BinData, content_type: String } | the upload |
| `crop_type` | String | |
| `ai_result` | Object | see below |
| `ai_result.disease_name` | String | e.g., "Early Blight" |
| `ai_result.confidence` | Number | 0–100 |
| `ai_result.severity` | String | enum: `low`, `medium`, `high`, `critical` |
| `ai_result.symptoms` | [String] | e.g., `["Concentric ring spots", "Lower leaf yellowing"]` |
| `ai_result.suggested_action` | String | |
| `ai_result.analyzed_at` | ISODate | |
| `status` | String | enum: `ai_only`, `pending_expert`, `expert_reviewed`, `archived` |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ farmer_id: 1, created_at: -1 }`, `{ status: 1 }`, `{ "ai_result.disease_name": 1 }`, `{ "ai_result.severity": 1 }`

---

## 10. `expert_reviews` — expert's verification of a diagnosis

Separate from the diagnosis because one diagnosis *could* eventually support multiple reviews or revisions, and it keeps the AI-only path clean.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `diagnosis_id` | ObjectId → diagnoses | |
| `expert_id` | ObjectId → experts | |
| `decision` | String | enum: `approved`, `rejected`, `edited` |
| `confirmed_disease` | String | expert's final call |
| `confirmed_severity` | String | enum: `low`, `medium`, `high`, `critical` |
| `expert_notes` | String | |
| `reviewed_at` | ISODate | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ diagnosis_id: 1 }`, `{ expert_id: 1, created_at: -1 }`

---

## 11. `treatment_requests` — farmer asks an expert to verify

Created when the farmer opts to confirm an AI diagnosis with an expert. This is the "pending case" in the expert's queue.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `farmer_id` | ObjectId → farmers | |
| `diagnosis_id` | ObjectId → diagnoses | |
| `assigned_expert_id` | ObjectId → experts | nullable — set when expert picks it up from pool |
| `expert_review_id` | ObjectId → expert_reviews | nullable — set when reviewed |
| `priority` | String | enum: `low`, `medium`, `high`, `urgent` — derived from AI severity |
| `status` | String | enum: `pending_review`, `approved`, `rejected` |
| `farmer_message` | String | optional note from farmer |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ status: 1, priority: -1, created_at: 1 }` (for expert queue), `{ farmer_id: 1 }`, `{ assigned_expert_id: 1 }`

---

## 12. `chats` — one chat per treatment request (farmer ↔ expert)

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `treatment_request_id` | ObjectId → treatment_requests | unique — one chat per case |
| `farmer_id` | ObjectId → farmers | |
| `expert_id` | ObjectId → experts | |
| `last_message_at` | ISODate | for sorting chat list |
| `is_resolved` | Boolean | expert marks resolved |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ treatment_request_id: 1 }` unique, `{ farmer_id: 1, last_message_at: -1 }`, `{ expert_id: 1, last_message_at: -1 }`

---

## 13. `messages` — individual chat messages

Kept as a separate collection (not embedded) because message counts can grow unbounded and blow the 16MB doc limit.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `chat_id` | ObjectId → chats | |
| `sender_id` | ObjectId → users | |
| `sender_role` | String | enum: `farmer`, `expert`, `system` |
| `content_type` | String | enum: `text`, `image`, `ai_analysis` |
| `text` | String | nullable |
| `image` | { data: BinData, content_type: String } | nullable |
| `ai_analysis` | Object | nullable — snapshot of AI result shown inline |
| `is_read` | Boolean | |
| `sent_at` | ISODate | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ chat_id: 1, sent_at: 1 }`

---

## 14. `carts` — persistent per-farmer cart

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `farmer_id` | ObjectId → farmers | unique |
| `items` | [CartItem] | embedded — small, always read together |
| `updated_at` / `created_at` / `deleted_at` | ISODate | |

**CartItem (embedded):**
| Field | Type | Notes |
|---|---|---|
| `product_listing_id` | ObjectId → product_listings | |
| `quantity` | Number | |
| `added_at` | ISODate | |
| `price_snapshot` | Number | price at time of adding, for display |

**Indexes:** `{ farmer_id: 1 }` unique

---

## 15. `orders` — the order itself

Created when farmer checks out from cart.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `order_code` | String | human-readable, e.g., "ORD-2023-089" — unique |
| `farmer_id` | ObjectId → farmers | |
| `company_id` | ObjectId → companies | orders are split by company if cart spans multiple |
| `related_treatment_request_id` | ObjectId → treatment_requests | nullable — set if order came from approved request flow |
| `status` | String | enum: `pending`, `processing`, `shipped`, `on_the_way`, `arriving`, `delivered`, `cancelled` |
| `subtotal` | Number | |
| `total` | Number | |
| `currency` | String | default "USD" |
| `shipping_address` | Object | { street, city, state, zip, country } |
| `contact_phone` | String | |
| `estimated_delivery_at` | ISODate | |
| `placed_at` | ISODate | |
| `delivered_at` | ISODate | nullable |
| `notes` | String | e.g., "Deliver between 4–6 PM only" |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ order_code: 1 }` unique, `{ farmer_id: 1, placed_at: -1 }`, `{ company_id: 1, status: 1 }`, `{ status: 1 }`

---

## 16. `order_items` — line items on an order

Separate collection (not embedded on order) because you'll want to query product-level sales stats across orders.

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `order_id` | ObjectId → orders | |
| `product_listing_id` | ObjectId → product_listings | |
| `product_id` | ObjectId → products | denormalized for easier querying |
| `product_name_snapshot` | String | |
| `sku_snapshot` | String | |
| `quantity` | Number | |
| `unit_price` | Number | price at time of order |
| `subtotal` | Number | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ order_id: 1 }`, `{ product_id: 1 }`

---

## 17. `deliveries` — delivery record (one per order)

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `order_id` | ObjectId → orders | unique |
| `company_id` | ObjectId → companies | |
| `driver_id` | ObjectId → drivers | nullable until assigned |
| `status` | String | enum: `pending`, `picked_up`, `on_the_way`, `arriving`, `delivered`, `failed` |
| `status_timeline` | [TimelineEvent] | embedded |
| `eta` | ISODate | |
| `picked_up_at` | ISODate | |
| `delivered_at` | ISODate | |
| `delivery_notes` | String | |
| `proof_of_delivery` | { data: BinData, content_type: String } | photo |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**TimelineEvent (embedded):**
| Field | Type | Notes |
|---|---|---|
| `step` | String | enum: `order_received`, `picked_up`, `in_transit`, `arrived` |
| `occurred_at` | ISODate | |
| `note` | String | |

**Indexes:** `{ order_id: 1 }` unique, `{ driver_id: 1, status: 1 }`, `{ company_id: 1, status: 1 }`

---

## 18. `ratings` — product & company ratings per order

One rating doc per (order, target) — farmer can submit up to 2 ratings per order (the product, the company).

| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `order_id` | ObjectId → orders | |
| `farmer_id` | ObjectId → farmers | |
| `target_type` | String | enum: `product`, `company` |
| `target_id` | ObjectId | points to products OR companies depending on `target_type` |
| `stars` | Number | 1–5 |
| `review` | String | nullable |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ order_id: 1, target_type: 1 }` unique compound (prevents duplicate ratings of same target per order), `{ target_type: 1, target_id: 1 }` (for aggregating averages)

---

## 19. Notifications — four separate collections per role

### `farmer_notifications`
| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | |
| `farmer_id` | ObjectId → farmers | |
| `type` | String | enum: `expert_reply`, `treatment_due`, `order_status`, `diagnosis_ready`, `system` |
| `title` | String | |
| `body` | String | |
| `related_id` | ObjectId | nullable — id of the related diagnosis/order/chat |
| `related_type` | String | enum: `diagnosis`, `order`, `chat`, `treatment_request` |
| `is_read` | Boolean | |
| `created_at` / `updated_at` / `deleted_at` | ISODate | |

**Indexes:** `{ farmer_id: 1, is_read: 1, created_at: -1 }`

### `expert_notifications`
Same shape as above but `expert_id` and types: `new_case_assigned`, `new_message`, `case_resolved`, `system`.

### `company_notifications`
Same shape but `company_id` and types: `new_order`, `new_treatment_request`, `low_stock`, `system`.

### `delivery_notifications`
Same shape but `driver_id` and types: `new_delivery_assigned`, `route_update`, `delivery_cancelled`, `system`.

---

## Relationship Map (bird's-eye view)

```
users ─┬─ farmers ──┬─ fields
       │            ├─ diagnoses ── expert_reviews
       │            ├─ treatment_requests ── chats ── messages
       │            ├─ carts
       │            ├─ orders ── order_items
       │            │         └─ deliveries
       │            ├─ ratings
       │            └─ farmer_notifications
       │
       ├─ experts ──── expert_reviews, chats, expert_notifications
       │
       ├─ companies ┬─ drivers
       │            ├─ product_listings ── products (catalog)
       │            ├─ orders (as seller)
       │            ├─ deliveries
       │            └─ company_notifications
       │
       └─ drivers ──── deliveries, delivery_notifications
```

---

## Open items / things I made default decisions on

1. **Password reset tokens** — not modeled; typical approach is a short-lived `password_reset_tokens` collection with TTL index. Let me know if you want it added.
2. **Sessions / JWT** — assumed stateless JWT (no sessions collection). If you want server-side sessions, we'll need one.
3. **Cart splits by company at checkout** — if a cart has items from 3 companies, checkout creates 3 orders. Assumed this is the intended behavior.
4. **`sender_id` in messages** points to `users` because either a farmer or expert can send; `sender_role` disambiguates.
5. **Denormalized counters** (expert.cases_reviewed, expert.accuracy_rate) — these need to be updated in app code whenever reviews are created. Alternative is computing on read via aggregation — pricier but always accurate.
6. **Stock status** on `product_listings` is derived but stored — update whenever stock_quantity changes (thresholds TBD, e.g., low_stock when < 20).
