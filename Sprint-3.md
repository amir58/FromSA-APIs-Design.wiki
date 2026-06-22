# Sprint 3 API Design

Based on `AUTH_API_DESIGN.md`, `SHOPPING_API_DESIGN.md`, and the Dart contracts in `lib/contracts/sprint3`.

## Base Response Contract

All endpoints should use the same response envelope used by the auth, profile, and shopping API designs.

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

## Get Home

**Source models:**

- `HomeEntity` (`lib/contracts/sprint3/home.dart`)
- `MainBannerEntity` (`lib/contracts/sprint3/home.dart`)
- `MainCategoruEntity` (`lib/contracts/sprint3/home.dart`)
- `ProductEntity` (`lib/features/store/domain/entities/product_entity.dart`)
- `BrandEntity` (`lib/contracts/shopping.dart`)

### Endpoint

`GET /home`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Home data loaded",
  "data": {
    "mainBanners": [
      {
        "id": "string",
        "imageUrl": "string",
        "title": "string",
        "description": "string",
        "buttonUrl": "string"
      }
    ],
    "bestSellers": [ // Max 10 Products
      {
        "id": "string",
        "name": "string",
        "storeName": "string",
        "description": "string",
        "price": 120.0,
        "priceAfterDiscount": 99.0,
        "images": [
          "string"
        ],
        "isFavorite": false
      }
    ],
    "mainCategories": [
      {
        "id": "string",
        "imageUrl": "string",
        "title": "string"
      }
    ],
    "giftsForYou": [ Max 10 Products
      {
        "id": "string",
        "name": "string",
        "storeName": "string",
        "description": "string",
        "price": 120.0,
        "priceAfterDiscount": 99.0,
        "images": [
          "string"
        ],
        "isFavorite": false
      }
    ],
    "singleBanner": {
      "id": "string",
      "imageUrl": "string",
      "title": "string",
      "description": "string",
      "buttonUrl": "string"
    },
    "sliderBanners": [
      {
        "id": "string",
        "imageUrl": "string",
        "title": "string",
        "description": "string",
        "buttonUrl": "string"
      }
    ],
    "stores": [ Max 8 Stores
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
  "message": "Unable to load home data"
}
```

---

## Get Favorite Stores

**Source models:**

- `FavoriteStoresEntity` (`lib/contracts/sprint3/favorite_stores.dart`)
- `BrandEntity` (`lib/contracts/shopping.dart`)

### Endpoint

`GET /favorites/stores`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Favorite stores loaded",
  "data": {
    "stores": [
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
  "message": "Unable to load favorite stores"
}
```

---

## Get Favorites

**Source models:**

- `FavoriteEntity` (`lib/contracts/sprint3/favorite.dart`)
- `ProductEntity` (`lib/features/store/domain/entities/product_entity.dart`)

### Endpoint

`GET /favorites`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Favorites loaded",
  "data": {
    "products": [
      {
        "id": "string",
        "name": "string",
        "storeName": "string",
        "description": "string",
        "price": 120.0,
        "priceAfterDiscount": 99.0,
        "images": [
          "string"
        ],
        "isFavorite": true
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
  "message": "Unable to load favorites"
}
```

---

## Get Product Details

**Source model:** `ProductEntity` (`lib/contracts/sprint3/product_details.dart`)

### Endpoint

`GET /products/{productId}`

### Request

Path parameters:

```json
{
  "productId": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Product loaded",
  "data": {
    "id": "string",
    "name": "string",
    "storeName": "string",
    "storeId": "string",
    "description": "string",
    "price": 120.0,
    "priceAfterDiscount": 99.0,
    "images": [
      "string"
    ],
    "isFavorite": false,
    "sku": "string",
    "ratingCount": 42,
    "averageRate": 4.5,
    "canReview": true,
    "specs": [
      {
        "id": "string",
        "name": "string",
        "isRequired": true,
        "values": [
          {
            "id": "string",
            "name": "string",
            "hexColor": "#000000"
          }
        ]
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
  "message": "Unable to load product"
}
```

---

## Get Product Reviews

**Source models:**

- `ProductReviewsEntity` (`lib/contracts/sprint3/product_reviews.dart`)
- `ReviewEntity` (`lib/contracts/store.dart`)

### Endpoint

`GET /products/{productId}/reviews`

### Request

Path parameters:

```json
{
  "productId": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Product reviews loaded",
  "data": {
    "ratingCount": 42,
    "averageRate": 4.5,
    "oneStarPercentage": 2.0,
    "twoStarPercentage": 5.0,
    "threeStarPercentage": 10.0,
    "fourStarPercentage": 28.0,
    "fiveStarPercentage": 55.0,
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
    ]
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load product reviews"
}
```

---

## Add Review

**Source model:** `AddReviewRequest` (`lib/contracts/sprint3/add_review.dart`)

### Endpoint

`POST /products/{productId}/reviews`

### Request

Path parameters:

```json
{
  "productId": "string"
}
```

`multipart/form-data` body:

| Field     | Type     | Required | Notes                          |
|-----------|----------|----------|--------------------------------|
| `rate`    | `number` | Yes      | Review rating                  |
| `comment` | `string` | Yes      | Review text                    |
| `images`  | `file[]` | No       | Optional; max 3 image uploads |

Example fields (not JSON — sent as form parts):

```
rate=4.5
comment=Great product
images=<file>
images=<file>
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Review submitted"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to submit review"
}
```

---

## Add To Cart

**Source model:** `AddToCartEntity` (`lib/contracts/sprint3/add_to_cart.dart`)

### Endpoint

`POST /cart/items`

### Request

```json
{
  "productId": "string",
  "specs": {
    "specId": "specValueId"
  }
}
```

`specs` maps each selected specification id to its chosen value id (e.g. color and size).

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Product added to cart"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to add product to cart"
}
```

---

## Get Products May Like You

**Source models:**

- `ProductsMayLikeYouEntity` (`lib/contracts/sprint3/products_may_like_you.dart`)
- `ProductEntity` (`lib/features/store/domain/entities/product_entity.dart`)

### Endpoint

`GET /products/{productId}/may-like-you`

### Request

Path parameters:

```json
{
  "productId": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Recommendations loaded",
  "data": {
    "productsMayLikeYou": [
      {
        "id": "string",
        "name": "string",
        "storeName": "string",
        "description": "string",
        "price": 120.0,
        "priceAfterDiscount": 99.0,
        "images": [
          "string"
        ],
        "isFavorite": false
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
  "message": "Unable to load recommendations"
}
```

---

## Get Products From The Same Store

**Source models:**

- `ProductsFromTheSameStoreEntity` (`lib/contracts/sprint3/products_store.dart`)
- `ProductEntity` (`lib/features/store/domain/entities/product_entity.dart`)

### Endpoint

`GET /products/{productId}/same-store`

### Request

Path parameters:

```json
{
  "productId": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Store products loaded",
  "data": {
    "productsFromTheSameStore": [
      {
        "id": "string",
        "name": "string",
        "storeName": "string",
        "description": "string",
        "price": 120.0,
        "priceAfterDiscount": 99.0,
        "images": [
          "string"
        ],
        "isFavorite": false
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
  "message": "Unable to load store products"
}
```

---

## Notes

- Field names match the current Dart contracts exactly.
- Endpoints are inferred from contract names and grouped by home, favorites, products, reviews, and cart.
- `HomeEntity.stores` is backed by `BrandEntity` and should return at most 8 stores, per the contract comment.
- Two `ProductEntity` shapes exist in Sprint 3:
  - **List/card product** (`lib/features/store/domain/entities/product_entity.dart`) — used on home, favorites, recommendations, and same-store lists.
  - **Product details** (`lib/contracts/sprint3/product_details.dart`) — extended payload with `storeId`, `sku`, ratings, `canReview`, and `specs`.
- `product_details.dart` declares `specs` as an untyped `List`; the API payload above follows the existing `SpecEntity` / `SpecValueEntity` shape used elsewhere in the app (color and size options).
- `AddReviewRequest` is sent as `multipart/form-data`, not JSON, because it accepts up to 3 optional image files.
- `POST /favorites` (add product to favorites) is documented in `SHOPPING_API_DESIGN.md`; `GET /favorites` in this document lists the user's saved products.
