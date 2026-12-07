# Google Business Profile Management

Endpoints for managing Google Business Profile (GBP) listings beyond posting: reviews, location details, attributes, services, menus, photos, and action links.

In v2 the location is in the path: `/v2/accounts/{accountId}/locations/{locationId}/...`, where `accountId` is the Zernio GBP account id (from `GET /v2/accounts`) and `locationId` is Google's numeric location id: the one the account is connected to, or another location its Google login manages. List them with `GET /v2/accounts/{accountId}/destinations` (each item's `id`; `isDefault` marks the connected one).

## Connection flow (headless)

Connect with `POST /v2/connections` (`"platform": "googlebusiness"`). After OAuth the connection is `awaiting_selection`: `GET /v2/connections/{connectionId}` lists the locations as `options`, and `POST /v2/connections/{connectionId}/complete` with `optionIds` selects one. See `connect.md`.

## Reviews

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/reviews?accountId=...` | List reviews (cursor, newest first, includes owner replies) |
| POST   | `/v2/reviews/{reviewId}/replies` | Reply, or replace the reply |
| DELETE | `/v2/reviews/{reviewId}/replies` | Delete the reply |

```bash
curl "https://api.zernio.com/v2/reviews?accountId=ACC&limit=50&include=summary" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

`accountId` takes one account or up to 25 comma separated. `include=summary` adds `totalReviews`, `averageRating`, `ratingCounts` and `withReply` on the first page. Filters: `minRating`, `maxRating`, `hasReply`.

**Across locations** (v1's `gmb-reviews/batch`): pass one GBP `accountId` and `locations=accounts/123/locations/456,accounts/123/locations/789` (up to 50) for other locations its Google user manages. Reviews of those extra locations are read only (no replies) and fire no webhooks.

See `inbox.md` for the review fields.

## Location Details

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/locations/{locationId}` | Hours, description, phone, website, categories, services |
| PATCH  | `/v2/accounts/{accountId}/locations/{locationId}` | Update with a required `updateMask` and `changes` |

GET answers `{ locationId, fetchedAt, details }` from the copy stored at the last read; `refresh=true` reads Google again (at most once a minute). `fields` (comma separated top-level fields, v1's `readMask`) limits `details`.

PATCH proxies Google's Business Information API `locations.patch`: `updateMask` names the Location fields as Google names them, and `changes` carries their new values.

```bash
# Update business hours + holiday closures
curl -X PATCH https://api.zernio.com/v2/accounts/ACC/locations/LOCATION_ID \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "updateMask": "regularHours,specialHours",
    "changes": {
      "regularHours": {
        "periods": [
          { "openDay": "MONDAY", "openTime": "09:00", "closeDay": "MONDAY", "closeTime": "17:00" },
          { "openDay": "SATURDAY", "openTime": "10:00", "closeDay": "SATURDAY", "closeTime": "14:00" }
        ]
      },
      "specialHours": {
        "specialHourPeriods": [
          { "startDate": { "year": 2026, "month": 12, "day": 25 }, "closed": true }
        ]
      }
    }
  }'

# Update categories
# updateMask: "categories", changes.categories.primaryCategory.name = "categories/gcid:laundromat"

# Update the description
# updateMask: "profile.description", changes.profile.description = "..."
```

## Attributes

Amenities / services flags (e.g. `has_delivery`, `has_outdoor_seating`, `pay_credit_card_types_accepted`). Available attributes vary by category.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/locations/{locationId}/attributes` | Current attribute values |
| PATCH  | `/v2/accounts/{accountId}/locations/{locationId}/attributes` | Update with `attributeMask` |

Types: `BOOL` (`values: [true]`), `ENUM`, `URL`, `REPEATED_ENUM` (uses `repeatedEnumValue.setValues` / `unsetValues`). An attribute named in `attributeMask` but missing from `attributes` is cleared.

```bash
curl -X PATCH https://api.zernio.com/v2/accounts/ACC/locations/LOCATION_ID/attributes \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "attributes": [
      { "name": "has_delivery", "values": [true] },
      { "name": "has_takeout",  "values": [true] },
      { "name": "has_outdoor_seating", "values": [false] }
    ],
    "attributeMask": "has_delivery,has_takeout,has_outdoor_seating"
  }'
```

## Services

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/locations/{locationId}/services` | List services |
| PATCH  | `/v2/accounts/{accountId}/locations/{locationId}/services` | **Replace the entire list** (Google does not update single items) |

Each item is either `structuredServiceItem` (Google catalog `serviceTypeId`, e.g. `job_type_id:plumbing_drain_repair`) or `freeFormServiceItem` (custom `category` + `label.displayName`). Both accept an optional `price`.

```bash
curl -X PATCH https://api.zernio.com/v2/accounts/ACC/locations/LOCATION_ID/services \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "serviceItems": [
      {
        "freeFormServiceItem": {
          "category": "categories/gcid:plumber",
          "label": { "displayName": "Pipe Repair", "description": "Emergency and scheduled pipe repair" }
        },
        "price": { "currencyCode": "USD", "units": "150" }
      }
    ]
  }'
```

Always send the full desired list.

## Food Menus

For restaurants / food businesses with menu support.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/locations/{locationId}/food-menus` | Full menu structure |
| PATCH  | `/v2/accounts/{accountId}/locations/{locationId}/food-menus` | `menus`; without `updateMask` Google replaces every menu |

Menus have `labels[]` (localized display name), `sections[]`, and nested `items[]` with `price`, `dietaryRestriction[]` (`VEGETARIAN`, `VEGAN`, `GLUTEN_FREE`, ...), `allergen[]`, etc.

## Media (Photos)

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/locations/{locationId}/media` | List photos / videos (cursor, `limit` max 100) |
| POST   | `/v2/accounts/{accountId}/locations/{locationId}/media` | Upload from URL (`sourceUrl`, `mediaFormat`, `category`, `description`) |
| DELETE | `/v2/accounts/{accountId}/locations/{locationId}/media/{mediaId}` | Delete a media item |

**Categories** (where the photo appears): `COVER`, `PROFILE`, `LOGO`, `EXTERIOR`, `INTERIOR`, `PRODUCT`, `FOOD_AND_DRINK`, `MENU`, `COMMON_AREA`, `ROOMS`, `TEAMS`, `AT_WORK`, `ADDITIONAL`.

```bash
curl -X POST https://api.zernio.com/v2/accounts/ACC/locations/LOCATION_ID/media \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "sourceUrl": "https://example.com/photos/interior.jpg",
    "mediaFormat": "PHOTO",
    "category": "INTERIOR",
    "description": "Dining area with outdoor seating"
  }'
# -> { "id": "...", "format": "PHOTO", "category": "INTERIOR", "url": "...", "thumbnailUrl": "...", ... }
```

## Place Action Links

Booking / ordering / reservation buttons that appear on the listing.

| Method | Path | Purpose |
|--------|------|---------|
| GET    | `/v2/accounts/{accountId}/locations/{locationId}/place-actions` | List action links (cursor) |
| POST   | `/v2/accounts/{accountId}/locations/{locationId}/place-actions` | Create (`uri` + `placeActionType`) |
| PATCH  | `/v2/accounts/{accountId}/locations/{locationId}/place-actions/{placeActionId}` | Update `uri` / `placeActionType` |
| DELETE | `/v2/accounts/{accountId}/locations/{locationId}/place-actions/{placeActionId}` | Delete |

**Action types:** `APPOINTMENT`, `ONLINE_APPOINTMENT`, `DINING_RESERVATION`, `FOOD_ORDERING`, `FOOD_DELIVERY`, `FOOD_TAKEOUT`, `SHOP_ONLINE`.

```bash
curl -X POST https://api.zernio.com/v2/accounts/ACC/locations/LOCATION_ID/place-actions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uri": "https://order.ubereats.com/joespizza", "placeActionType": "FOOD_ORDERING"}'
```

## Performance analytics

For impressions, clicks, calls, direction requests, and top search keywords, see `analytics.md` (`/v2/metrics/...`).
