# Contracts API Design

Based on `AUTH_API_DESIGN.md`, `PROFILE_API_DESIGN.md`, and the Dart contracts in `lib/contracts`.

## Base Response Contract

All endpoints should use the same response envelope used by the auth and profile API designs.

Success:

```json
{
  "success": true,
  "data": {},
  "message": "Operation completed successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Reason of failure"
}
```

---

## Get Shopping Data

**Source model:** `ShoppingEntity` (`lib/contracts/shopping.dart`)

### Endpoint

`GET /shopping`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Shopping data loaded",
  "data": {
    "brands": [
      {
        "id": 1,
        "name": "string",
        "image": "string"
      }
    ],
    "categories": [
      {
        "id": 1,
        "name": "string",
        "image": "string"
      }
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load shopping data"
}
```

---

## Get Store

**Source models:**

- `StoreEntity` (`lib/contracts/store.dart`)
- `StoreProductEntity` (`lib/contracts/store.dart`)
- `ReviewEntity` (`lib/contracts/store.dart`)

### Endpoint

`GET /stores/{storeId}`

### Request

Path parameters:

```json
{
  "storeId": 1
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Store loaded",
  "data": {
    "id": 1,
    "name": "string",
    "image": "string",
    "isFollowing": true,
    "about": "string",
    "reviews": [
      {
        "id": 1,
        "userName": "string",
        "createdAt": "2026-05-25T00:00:00.000Z",
        "comment": "string",
        "rating": 4.5,
        "images": [
          "string"
        ]
      }
    ],
    "products": [
      {
        "id": 1,
        "images": [
          "string"
        ],
        "isFavorite": false,
        "productName": "string",
        "brandName": "string",
        "priceAfterDiscount": 99.0,
        "priceBeforeDiscount": 120.0
      }
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load store"
}
```

---

## Get Products By Category

**Source models:**

- `ProductByCategoryRequest` (`lib/contracts/products_by_category.dart`)
- `ProductsByCategoryEntity` (`lib/contracts/products_by_category.dart`)
- `StoreProductEntity` (`lib/contracts/store.dart`)

### Endpoint

`GET /categories/{categoryId}/products`

### Request

Path parameters:

```json
{
  "categoryId": 1
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Products loaded",
  "data": {
    "products": [
      {
        "id": 1,
        "images": [
          "string"
        ],
        "isFavorite": false,
        "productName": "string",
        "brandName": "string",
        "priceAfterDiscount": 99.0,
        "priceBeforeDiscount": 120.0
      }
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load products"
}
```

---

## Add To Favorite

**Source model:** `AddToFavoriteRequest` (`lib/contracts/add_to_favorite.dart`)

### Endpoint

`POST /favorites`

### Request

```json
{
  "productId": 1
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Product added to favorites"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to add product to favorites"
}
```

---

## Get Search Init

**Source models:**

- `SearchInitEntity` (`lib/contracts/search_init.dart`)
- `StoreProductEntity` (`lib/contracts/store.dart`)

### Endpoint

`GET /search/init`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Search init loaded",
  "data": {
    "suggestions": [
      "string"
    ],
    "productsWatchedPreviously": [
      {
        "id": 1,
        "images": [
          "string"
        ],
        "isFavorite": false,
        "productName": "string",
        "brandName": "string",
        "priceAfterDiscount": 99.0,
        "priceBeforeDiscount": 120.0
      }
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load search init"
}
```

---

## Get Search Filters

**Source models:**

- `SearchInitEntity` (`lib/contracts/search_filter.dart`)
- `MainCategory` (`lib/contracts/search_filter.dart`)
- `SubCategory` (`lib/contracts/search_filter.dart`)
- `ColorEntity` (`lib/contracts/search_filter.dart`)
- `SizeEntity` (`lib/contracts/search_filter.dart`)

### Endpoint

`GET /search/filters`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Search filters loaded",
  "data": {
    "mainCategories": [
      {
        "id": 1,
        "name": "string",
        "subCategories": [
          {
            "id": 1,
            "name": "string"
          }
        ]
      }
    ],
    "colors": [
      {
        "id": 1,
        "name": "string",
        "hexCode": "#000000"
      }
    ],
    "sizes": [
      {
        "id": 1,
        "name": "string"
      }
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load search filters"
}
```

---

## Search Products

**Source models:**

- `SearchResultRequest` (`lib/contracts/search_result.dart`)
- `SearchResultEntity` (`lib/contracts/search_result.dart`)
- `StoreProductEntity` (`lib/contracts/store.dart`)

### Endpoint

`GET /search`

### Request

Query parameters:

```json
{
  "query": "string",
  "categoryId": "string",
  "colorId": "string",
  "sizeId": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Search results loaded",
  "data": {
    "products": [
      {
        "id": 1,
        "images": [
          "string"
        ],
        "isFavorite": false,
        "productName": "string",
        "brandName": "string",
        "priceAfterDiscount": 99.0,
        "priceBeforeDiscount": 120.0
      }
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to search products"
}
```

---

## Notes

- Field names match the current Dart contracts exactly.
- Endpoints are inferred from contract names and grouped by shopping, stores, favorites, categories, and search.
- `search_init.dart` and `search_filter.dart` both define a `SearchInitEntity`; API consumers should treat them as separate endpoint payloads until the Dart contracts are renamed.
