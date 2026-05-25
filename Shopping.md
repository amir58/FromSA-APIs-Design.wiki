# API Design (Based on `lib/contracts`)

## Base Response Contract

For any contracts endpoint, response should be:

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

## Get Shopping

**Source model:** `ShoppingEntity` (`lib/contracts/shopping.dart`)

### Endpoint (assumed)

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

**Source model:** `StoreEntity` (`lib/contracts/store.dart`)

### Endpoint (assumed)

`GET /stores/{storeId}`

### Request

No body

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
        "createdAt": "2026-05-25T18:39:00.000Z",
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
        "isFavorite": true,
        "productName": "string",
        "brandName": "string",
        "priceAfterDiscount": 99.99,
        "priceBeforeDiscount": 149.99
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

## Notes

- Field names match the current Dart contract models exactly.
- Endpoints are inferred because `lib/contracts` only defines entities and no endpoint constants currently exist for these contracts.
- `createdAt` should be returned as an ISO 8601 string and parsed into `DateTime`.
