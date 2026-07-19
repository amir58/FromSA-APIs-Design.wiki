# Sprint 4 API Design

Based on `AUTH_API_DESIGN.md`, `SHOPPING_API_DESIGN.md`, `SPRINT3_API_DESIGN.md`, and the Dart contracts in `lib/contracts/sprint4`.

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

## Get Cart

**Source models:**

- `Cart` (`lib/contracts/sprint4/cart.dart`)
- `CartStore` (`lib/contracts/sprint4/cart.dart`)
- `CartProduct` (`lib/contracts/sprint4/cart.dart`)

### Endpoint

`GET /cart`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Cart loaded",
  "data": {
    "id": "string",
    "addressName": "string",
    "paymentMethod": "string",
    "productsCount": "string",
    "totalPrice": "string",
    "discountPrice": "string",
    "totalPriceAfterDiscount": "string",
    "shippingFee": "string",
    "cartStore": [
      {
        "storeName": "string",
        "totalPrice": "string",
        "copoun": "string",
        "products": [
          {
            "id": 1,
            "image": "string",
            "productName": "string",
            "priceAfterDiscount": 99.0,
            "priceBeforeDiscount": 120.0,
            "colorName": "string",
            "sizeName": "string",
            "quantity": 1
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
  "message": "Unable to load cart"
}
```

---

## Update Cart Item

**Source model:** `UpdateCartItem` (`lib/contracts/sprint4/update_cart_item.dart`)

### Endpoint

`PATCH /cart/items`

### Request

```json
{
  "cartProductId": "string",
  "quantity": 1
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Cart item updated"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to update cart item"
}
```

---

## Delete Cart Item

**Source model:** `DeleteCartItem` (`lib/contracts/sprint4/delete_cart_item.dart`)

### Endpoint

`DELETE /cart/items`

### Request

```json
{
  "cartProductId": "string"
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Cart item removed"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to remove cart item"
}
```

---

## Apply Coupon

**Source model:** `ApplyCopoun` (`lib/contracts/sprint4/copoun.dart`)

### Endpoint

`POST /cart/coupon`

### Request

```json
{
  "storeId": "string",
  "copoun": "string"
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Coupon applied"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to apply coupon"
}
```

---

## Get Payment Methods

**Source model:** `PaymentMethods` (`lib/contracts/sprint4/payment_methods.dart`)

### Endpoint

`GET /payment-methods`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Payment methods loaded",
  "data": [
    {
      "id": "string",
      "name": "string",
      "icon": "string"
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load payment methods"
}
```

---

## Get Addresses

**Source model:** `Address` (`lib/contracts/sprint4/addresses.dart`)

### Endpoint

`GET /addresses`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Addresses loaded",
  "data": [
    {
      "id": "string",
      "lat": 24.7136,
      "lng": 46.6753,
      "city": "string",
      "nationalAddress": "string",
      "district": "string",
      "street": "string",
      "customerFullName": "string",
      "customerPhoneNumber": "string",
      "buildingNo": "string",
      "apartmentNo": "string",
      "landmark": "string",
      "deliveryNotes": "string"
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load addresses"
}
```

---

## Create Address

**Source model:** `Address` (`lib/contracts/sprint4/addresses.dart`)

### Endpoint

`POST /addresses`

### Request

```json
{
  "lat": 24.7136,
  "lng": 46.6753,
  "city": "string",
  "nationalAddress": "string",
  "district": "string",
  "street": "string",
  "customerFullName": "string",
  "customerPhoneNumber": "string",
  "buildingNo": "string",
  "apartmentNo": "string",
  "landmark": "string",
  "deliveryNotes": "string"
}
```

`deliveryNotes` is optional.

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Address created",
  "data": {
    "id": "string",
    "lat": 24.7136,
    "lng": 46.6753,
    "city": "string",
    "nationalAddress": "string",
    "district": "string",
    "street": "string",
    "customerFullName": "string",
    "customerPhoneNumber": "string",
    "buildingNo": "string",
    "apartmentNo": "string",
    "landmark": "string",
    "deliveryNotes": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to create address"
}
```

---

## Update Address

**Source model:** `Address` (`lib/contracts/sprint4/addresses.dart`)

### Endpoint

`PUT /addresses/{addressId}`

### Request

```json
{
  "lat": 24.7136,
  "lng": 46.6753,
  "city": "string",
  "nationalAddress": "string",
  "district": "string",
  "street": "string",
  "customerFullName": "string",
  "customerPhoneNumber": "string",
  "buildingNo": "string",
  "apartmentNo": "string",
  "landmark": "string",
  "deliveryNotes": "string"
}
```

`deliveryNotes` is optional.

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Address updated",
  "data": {
    "id": "string",
    "lat": 24.7136,
    "lng": 46.6753,
    "city": "string",
    "nationalAddress": "string",
    "district": "string",
    "street": "string",
    "customerFullName": "string",
    "customerPhoneNumber": "string",
    "buildingNo": "string",
    "apartmentNo": "string",
    "landmark": "string",
    "deliveryNotes": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to update address"
}
```

---

## Delete Address

**Source model:** `Address` (`lib/contracts/sprint4/addresses.dart`)

### Endpoint

`DELETE /addresses/{addressId}`

### Request

No body

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Address deleted"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to delete address"
}
```

---

## Checkout

**Source models:**

- `Checkout` (`lib/contracts/sprint4/checkout.dart`)
- `CheckoutResponse` (`lib/contracts/sprint4/checkout.dart`)

### Endpoint

`POST /checkout`

### Request

```json
{
  "cartId": "string",
  "addressId": "string",
  "paymentMethodId": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Checkout completed",
  "data": {
    "paymentUrl": "string",
    "orderId": "string"
  }
}
```

`paymentUrl` is returned when paying online; for cash-on-delivery it may be empty. `orderId` is always returned.

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to complete checkout"
}
```

---

## Get Order Details After Checkout

**Source model:** `OrderDetailsAfterCheckout` (`lib/contracts/sprint4/order.dart`)

**Shared model:** `CartProduct` (`lib/contracts/sprint4/cart.dart`)

### Endpoint

`GET /orders/{orderId}`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Order details loaded",
  "data": {
    "orderId": "string",
    "customerFullName": "string",
    "customerPhoneNumber": "string",
    "fullAddressName": "string",
    "products": [
      {
        "id": 1,
        "image": "string",
        "productName": "string",
        "priceAfterDiscount": 99.0,
        "priceBeforeDiscount": 120.0,
        "colorName": "string",
        "sizeName": "string",
        "quantity": 1
      }
    ],
    "totalPrice": "string",
    "discountPrice": "string",
    "totalPriceAfterDiscount": "string",
    "tax": "string",
    "shippingFee": "string",
    "paymentMethod": "string",
    "deliveryNotes": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load order details"
}
```

---

## Notes

- Field names match the current Dart contracts exactly.
- Endpoints are inferred from contract names and grouped by cart, addresses, payment, checkout, and orders.
- `Cart` and `CartStore` monetary summary fields (`totalPrice`, `discountPrice`, `totalPriceAfterDiscount`, `shippingFee`, `productsCount`) are strings in the contract; `CartProduct` prices are doubles.
- `copoun` matches the current Dart field spelling on `CartStore` and `ApplyCopoun`.
- `Address.deliveryNotes` is nullable in the contract and optional on create/update requests.
- `POST /cart/items` (add to cart) is documented in `SPRINT3_API_DESIGN.md`.
