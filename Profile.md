# Profile API Design (Based on `lib/features/features/profile`)

## Base Response Contract

For any profile feature that **does not have an Entity model**, response should be:

```json
{
  "success": true,
  "data": object,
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

## Get Profile

**Source model:** `ProfileEntity` (`lib/features/features/profile/profile_entity.dart`)

### Endpoint (assumed)

`GET /profile`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Profile loaded",
  "data": {
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "phoneNumber": "string",
    "gender": "string",
    "imageUrl": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load profile"
}
```

---

## Get Notification Center

**Source model:** `NotificationCenterEntity` (`lib/features/features/profile/notification_center_entitiy.dart`)

### Endpoint (assumed)

`GET /profile/notification-center`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Notification settings loaded",
  "data": {
    "orderNotifications": true,
    "offersAndDiscountsNotifications": true,
    "preferredNotifications": true,
    "paymentNotifications": true,
    "generalNotifications": true
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load notification settings"
}
```

---

## Update Notification Center

**Source model:** `NotificationCenterParams` (`lib/features/features/profile/notification_center_params.dart`)

### Endpoint (assumed)

`PATCH /profile/notification-center`

### Request

```json
{
  "orderNotifications": true,
  "offersAndDiscountsNotifications": true,
  "preferredNotifications": true,
  "paymentNotifications": true,
  "generalNotifications": true
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Notification settings updated"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to update notification settings"
}
```

---

## Get Privacy Policy

**Source model:** `PrivacyPolicyEntity` (`lib/features/features/profile/privacy_policy_entity.dart`)

### Endpoint (assumed)

`GET /profile/privacy-policy`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Policy loaded",
  "data": [
    {
      "id": 1,
      "title": "string",
      "paragraphs": ["string"]
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load policy"
}
```

---

## Get Social Media Links

**Source model:** `SocialMediaEntity` (`lib/features/features/profile/social_media_entity.dart`)

### Endpoint (assumed)

`GET /profile/social-media`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Social media links loaded",
  "data": [
    {
      "name": "string",
      "logo": "string",
      "url": "string"
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load social media links"
}
```

---

## Get Delete Account Reasons

**Source model:** `DeleteAccountReasonEntity` (`lib/features/features/profile/delete_account_reason_entity.dart`)

### Endpoint (assumed)

`GET /profile/delete-account/reasons`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Delete account reasons loaded",
  "data": [
    {
      "id": 1,
      "reason": "string"
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load delete account reasons"
}
```

---

## Delete Account

**Source model:** `DeleteAccountReasonParams` (`lib/features/features/profile/delete_account_reason_params.dart`)

### Endpoint (assumed)

`POST /profile/delete-account`

### Request

```json
{
  "reasonId": 1
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Account deleted successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to delete account"
}
```

---

## Logout

**Source model:** `LogoutParams` (`lib/features/features/profile/logout_params.dart`)

### Endpoint (assumed)

`POST /profile/logout`

### Request

```json
{}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null,
  "message": "Logged out successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Unable to logout"
}
```

---

## Notes

- Field names match the current Dart models in `lib/features/features/profile/`.
- Any endpoint marked **assumed** should be aligned with backend routing conventions.
- Features without a dedicated entity return `{ success, data, message }` with `data: null` for action-style operations.
