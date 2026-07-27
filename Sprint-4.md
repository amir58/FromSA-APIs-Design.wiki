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

## Get Order Details

**Source models:**

- `OrderDetails` (`lib/contracts/sprint4/my_order_details.dart`)
- `ShipmentTrackingStep` (`lib/contracts/sprint4/my_order_details.dart`)
- `OrderStore` (`lib/contracts/sprint4/order.dart`)
- `OrderProduct` (`lib/contracts/sprint4/order.dart`)

### Endpoint

`GET /orders/{orderId}`

### Request

No body

### Success Response (Entity-backed)

This single resource backs two screens:

- **Order Details** (opened from _My Orders_) — renders the full payload below: the header preview card, the shipment tracking timeline, and the order summary.
- **Checkout-complete** screen — renders only a subset (customer, address, stores, price summary, payment), i.e. the fields modelled by `OrderDetailsAfterCheckout` (`lib/contracts/sprint4/order.dart`).

Products are grouped by virtual store (`متجر افتراضي`). The view is read-only, so `OrderStore`/`OrderProduct` carry only the store name and, per product, the image, name, size, color, quantity, and price — they deliberately do not reuse `CartStore`/`CartProduct` (no before/after-discount price, per-store total, or coupon). The header card is not a separate field: the presentation layer derives it from the first product (`stores[0].products[0]`).

`tracking` is ordered earliest-to-latest. Each step carries a machine `stage` (`confirmed`, `processing`, `shipped`, `delivered`), a `completed` flag (check vs pending clock icon), and an ISO 8601 `dateTime` that is `null` while the step is pending. The presentation layer maps `stage` to a localized title (`طلب مؤكد`, `جاري التجهيز`, `تم الشحن`, `تم التوصيل`) and formats `dateTime` locally.

`status` is a machine value; allowed values: `processing`, `on_the_way`, `delivered`, `handed_over`, `cancelled`.

```json
{
  "success": true,
  "message": "Order details loaded",
  "data": {
    "orderId": "string",
    "orderNumber": "123456",
    "status": "handed_over",
    "tracking": [
      {
        "stage": "confirmed",
        "dateTime": "2026-07-27T10:30:00Z",
        "completed": true
      },
      {
        "stage": "processing",
        "dateTime": "2026-07-27T11:15:00Z",
        "completed": true
      },
      {
        "stage": "shipped",
        "dateTime": "2026-07-27T16:45:00Z",
        "completed": true
      },
      {
        "stage": "delivered",
        "dateTime": null,
        "completed": false
      }
    ],
    "customerFullName": "string",
    "customerPhoneNumber": "string",
    "fullAddressName": "string",
    "stores": [
      {
        "storeName": "string",
        "products": [
          {
            "image": "string",
            "productName": "string",
            "sizeName": "string",
            "colorName": "string",
            "quantity": 1,
            "price": "string"
          }
        ]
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

## Get My Orders

**Source models:**

- `OrdersPage` (`lib/contracts/sprint4/my_orders.dart`)
- `OrderListItem` (`lib/contracts/sprint4/my_orders.dart`)

### Endpoint

`GET /orders`

### Request

Query parameters:

| Param  | Type | Required | Notes                          |
| ------ | ---- | -------- | ------------------------------ |
| `page` | int  | No       | 1-based page index, default `1`. |

No body.

### Success Response (Entity-backed)

The list is paginated. `totalPages` is the authoritative stop signal for
the paged list — it matches the `PaginatedProducts` convention used by the
banner/products endpoints (default to `1` when the field is missing so
pagination halts instead of looping).

Each item is a lightweight preview of one order: the order number, a single
representative product (image, name, size, color) and the order `status`.
The full per-store breakdown is fetched separately via
`GET /orders/{orderId}` (see _Get Order Details After Checkout_).

```json
{
  "success": true,
  "message": "Orders loaded",
  "data": {
    "totalPages": 5,
    "orders": [
      {
        "orderId": "string",
        "orderNumber": "123456",
        "image": "string",
        "productName": "string",
        "sizeName": "XXL",
        "colorName": "string",
        "status": "delivered"
      }
    ]
  }
}
```

`status` is a machine value; allowed values: `processing`, `on_the_way`,
`delivered`, `handed_over`, `cancelled`. The presentation layer maps these
to localized labels (e.g. `في الطريق اليك`, `تم التوصيل`, `تم التسليم`).

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load orders"
}
```

---

## Get Returns

**Source models:**

- `ReturnsPage` (`lib/contracts/sprint4/returns.dart`)
- `ReturnListItem` (`lib/contracts/sprint4/returns.dart`)

### Endpoint

`GET /returns`

### Request

Query parameters:

| Param  | Type | Required | Notes                            |
| ------ | ---- | -------- | -------------------------------- |
| `page` | int  | No       | 1-based page index, default `1`. |

No body.

### Success Response (Entity-backed)

The list is paginated. `totalPages` is the authoritative stop signal for the
paged list — it matches the `PaginatedProducts` convention used by the
banner/products and `GET /orders` endpoints (default to `1` when the field is
missing so pagination halts instead of looping).

Each item is a lightweight preview of one return request: the originating order
number, a single representative product (image, name, size, color) and the
return `status`. It mirrors `OrderListItem` from `GET /orders` but carries a
return-specific status.

```json
{
  "success": true,
  "message": "Returns loaded",
  "data": {
    "totalPages": 5,
    "returns": [
      {
        "returnId": "string",
        "orderNumber": "123456",
        "image": "string",
        "productName": "string",
        "sizeName": "XXL",
        "colorName": "string",
        "status": "approved",
        "refundDays": 3
      }
    ]
  }
}
```

`status` is a machine value; allowed values: `pending`, `approved`, `rejected`,
`refunded`. The presentation layer maps these to localized labels — e.g.
`approved` → `سوف يتم تحويل المبلغ المالي خلال {refundDays} ايام` (green),
`rejected` → `تم رفض الاسترجاع` (red).

`refundDays` is an integer populated only for the `approved` status (it drives
the green "خلال 3 ايام" message) and is `null` for every other status.

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load returns"
}
```

---

## Get Return Details

**Source models:**

- `ReturnDetails` (`lib/contracts/sprint4/return_details.dart`)

### Endpoint

`GET /returns/{returnId}`

### Request

Path parameter: `returnId` — the return's id (from `ReturnListItem.returnId`).

No body.

### Success Response (Entity-backed)

The full read-only details for one return request. The header card carries the
same single-product preview as the list item (order number, image, name, size,
color, `status`); the payload adds the customer/address summary, the price
breakdown, the customer-supplied `returnReason`, and — only when the request
was rejected — the merchant's `rejectionReason`.

```json
{
  "success": true,
  "message": "Return loaded",
  "data": {
    "returnId": "string",
    "orderNumber": "123456",
    "image": "string",
    "productName": "حقيبة يد متوسطة الحجم من فيتوريا مزينة بتطريز",
    "sizeName": "XXL",
    "colorName": "الاسود",
    "status": "rejected",
    "refundDays": null,
    "customerFullName": "ميرنا عادل حلمي",
    "customerPhoneNumber": "+966 55 738 4921",
    "fullAddressName": "شارع الأمير محمد بن عبدالعزيز، حي العليا، الرياض، مبنى 18، شقة 7، الدور الثاني",
    "totalPrice": "770 ر.س",
    "shippingFee": "25 ر.س",
    "tax": "115.5 ر.س",
    "finalTotal": "910.5 ر.س",
    "returnReason": "عيوب في الصناعة والخياطة",
    "rejectionReason": "عند معاينة المنتج لم يتم رؤية اي عيوب تصنيع من المذكورة في سبب الاسترجاع"
  }
}
```

`status` is a machine value; allowed values: `pending`, `approved`, `rejected`,
`refunded` — same mapping as `GET /returns`.

`refundDays` is populated only for the `approved` status and is `null`
otherwise.

`rejectionReason` is populated only for the `rejected` status and is `null`
otherwise. `returnReason` is always present.

`finalTotal` equals `totalPrice + shippingFee + tax`. The monetary fields are
pre-formatted strings, consistent with `OrderDetails`.

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load return"
}
```

---

## Get Returnable Products (Select products to return)

**Source models:**

- `ReturnSelection` (`lib/contracts/sprint4/create_return_selection.dart`)
- `ReturnSelectionStore` (`lib/contracts/sprint4/create_return_selection.dart`)
- `ReturnSelectionProduct` (`lib/contracts/sprint4/create_return_selection.dart`)

### Endpoint

`GET /orders/{orderId}/returnable`

### Request

Path parameter: `orderId` — the order's id (from `OrderListItem.orderId`).

No body.

### Success Response (Entity-backed)

Backs the first step of the create-return flow (المرتجعات): a read-only view of
the order's returnable products grouped by virtual store (`متجر افتراضي`),
plus the order price summary. Each product carries an `orderProductId` so the
app can collect the checkbox selection and pass the chosen ids to `POST /returns`.

The summary fields are pre-formatted strings, consistent with the order/checkout
summaries. `discountPercentage` is a bare number rendered as `الخصم (20%)`, and
`storesCount` drives `الشحن (بناءً على عدد المتاجر: 3)`. `finalTotal` is the
tax-inclusive grand total (`الإجمالي — السعر شامل الضريبة`). Each store carries
its own `totalPrice` (`الإجمالي`).

```json
{
  "success": true,
  "message": "Returnable products loaded",
  "data": {
    "orderId": "string",
    "orderNumber": "123456",
    "totalPrice": "200 ر.س",
    "discountPrice": "200 ر.س",
    "discountPercentage": "20",
    "shippingFee": "200 ر.س",
    "storesCount": 3,
    "finalTotal": "200 ر.س",
    "stores": [
      {
        "storeName": "متجر افتراضي",
        "totalPrice": "35000 ر.س",
        "products": [
          {
            "orderProductId": "string",
            "image": "string",
            "productName": "حقيبة يد متوسطة الحجم من فيتوريا مزينة بتطريز",
            "sizeName": "XXL",
            "colorName": "الاسود",
            "quantity": 2,
            "price": "35000 ر.س"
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
  "message": "Unable to load returnable products"
}
```

---

## Create Return (Submit return request)

**Source model:** `CreateReturn` (`lib/contracts/sprint4/create_return.dart`)

### Endpoint

`POST /returns`

### Request

Backs the second step of the create-return flow (طلب استرجاع). Sent as
`multipart/form-data` (`enableFormData: true`) — the raw photos go up as
`MultipartFile`s in this same request, matching the project's inline image
pattern (`POST /profile/image`), **not** as pre-uploaded URL strings. The
create request has no pre-existing `model_id`, so it does not use the
`core/upload_media` (MediaLibrary) flow.

`Content-Type: multipart/form-data`

| Field               | Type       | Required | Notes                                            |
| ------------------- | ---------- | -------- | ------------------------------------------------ |
| `orderId`           | string     | Yes      | The order being returned.                        |
| `orderProductIds[]` | string[]   | Yes      | Selected line items; at least one.               |
| `reason`            | string     | Yes      | Customer's return reason.                        |
| `images[]`          | file[]     | No       | Product photos as multipart files; may be empty. |

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Return request submitted"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to submit return request"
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
- `GET /orders` returns a paginated preview list (`OrderListItem`); `GET /orders/{orderId}` returns the full details (`OrderDetails`). They are separate contracts.
- `GET /orders/{orderId}` is a single resource shared by two screens: the _Order Details_ screen renders the full `OrderDetails` payload (preview card, tracking timeline, summary); the _checkout-complete_ screen renders only the subset modelled by `OrderDetailsAfterCheckout`. `OrderDetails` reuses `OrderStore`/`OrderProduct` from `order.dart` for the per-store breakdown.
- Shipment `tracking[].dateTime` is ISO 8601 and `null` while the step is pending; the app formats it and localizes `stage`.
- `OrdersPage.totalPages` follows the `PaginatedProducts` pagination convention: it is the stop signal for the paged list and defaults to `1` when absent.
- `GET /returns` returns a paginated preview list (`ReturnListItem`) shaped like `GET /orders`, but each item carries a return-specific `status` (`pending`, `approved`, `rejected`, `refunded`) instead of the order status. `ReturnsPage.totalPages` follows the same `PaginatedProducts` pagination convention.
- `ReturnListItem.refundDays` is nullable and set only for the `approved` status; it renders the "خلال {refundDays} ايام" refund message.
- `GET /returns` returns a paginated preview list (`ReturnListItem`); `GET /returns/{returnId}` returns the full details (`ReturnDetails`). They are separate contracts, mirroring the `GET /orders` ↔ `GET /orders/{orderId}` split.
- `ReturnDetails.rejectionReason` is nullable and set only for the `rejected` status (اسباب رفض الاسترجاع); `returnReason` (سبب استرجاع المنتج) is always present. `finalTotal` = `totalPrice` + `shippingFee` + `tax`.
- The create-return flow is two steps: `GET /orders/{orderId}/returnable` returns the selectable products grouped by store plus the order summary (`ReturnSelection`); `POST /returns` submits the chosen `orderProductIds`, a `reason`, and the `images` (`CreateReturn`). `ReturnSelectionProduct` carries an `orderProductId` (unlike the read-only `OrderProduct`) precisely so the selected line items can be referenced on submit.
- `POST /returns` is `multipart/form-data`: `CreateReturn.images` are raw `File`s sent inline as `MultipartFile`s (matching `UpdateProfileImageParams` / `POST /profile/image`, `enableFormData: true`), **not** pre-uploaded URLs and **not** the `core/upload_media` MediaLibrary flow (which needs an existing `model_id`). The list may be empty. `POST /returns` returns no entity (base response contract), whereas `GET /returns` / `GET /returns/{returnId}` are the read side of the same resource.
