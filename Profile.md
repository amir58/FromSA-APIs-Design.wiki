# API Design (Based on `lib/features/features/profile`)

## Base Response Contract

For any profile feature that **does not have an Entity model**, response should be:

```json
{
  "success": true,
  "data": null,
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

### Endpoint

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

## Update Profile

**Source model:** `UpdateProfileParams` (`lib/features/features/profile/update_profile_params.dart`)

### Endpoint

`PUT /profile`

### Request

```json
{
  "firstName": "string",
  "lastName": "string",
  "email": "string"
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": {
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "phoneNumber": "string",
    "gender": "string",
    "imageUrl": "string"
  }
  "message": "Profile updated successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Invalid profile data"
}
```

---

## Update Profile Image

**Source models:**

- `UpdateProfileImageParams` (`lib/features/features/profile/update_profile_image_params.dart`)
- `UpdateProfileImageEntity` (`lib/features/features/profile/update_profile_image_entity.dart`)

### Endpoint

`PUT /profile/image`

### Request

`multipart/form-data`

```json
{
  "image": "file"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Profile image updated",
  "data": {
    "imageUrl": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unsupported image format"
}
```

---

## Update Notification Center

**Source models:**

- `NotificationCenterParams` (`lib/features/features/profile/notification_center_params.dart`)
- `NotificationCenterEntity` (`lib/features/features/profile/notification_center_entitiy.dart`)

### Endpoint

`PUT /profile/notification-center`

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

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Notification preferences updated",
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
  "message": "Unable to update notification preferences"
}
```

---

## Get Notification Center

**Source model:** `NotificationCenterEntity` (`lib/features/features/profile/notification_center_entitiy.dart`)

### Endpoint

`GET /profile/notification-center`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Notification preferences loaded",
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
  "message": "Unable to load notification preferences"
}
```

---

## Get Privacy Policy

**Source model:** `PrivacyPolicyEntity` (`lib/features/features/profile/privacy_policy_entity.dart`)

### Endpoint

`GET /profile/privacy-policy`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Privacy policy loaded",
  "data": [
    {
      "id": 1,
      "title": "string",
      "paragraphs": [
        "string"
      ]
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null,
  "message": "Unable to load privacy policy"
}
```

---

## Get Social Media Links

**Source model:** `SocialMediaEntity` (`lib/features/features/profile/social_media_entity.dart`)

### Endpoint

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

## ContactUs

### Endpoint

`POST /profile/contact-us`

### Request

No body

### Response

Success:

```json
{
  "success": true,
  "data": {
     "whatsapp":"+966512345678"
  },
  "message": "ContactUs successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null,
  "message": "Failed to get data"
}
```

---

## Get Delete Account Reasons

**Source model:** `DeleteAccountReasonEntity` (`lib/features/features/profile/delete_account_reason_entity.dart`)

### Endpoint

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

### Endpoint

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

### Endpoint

`POST /profile/logout`

### Request

No body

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

- Field names match your current Dart profile models exactly.
- Endpoints are inferred from model names and grouped under `/profile`.
- `logout_params.dart` has an empty params model, so request body is documented as empty.
- File name `notification_center_entitiy.dart` is kept as-is in references to match source.
