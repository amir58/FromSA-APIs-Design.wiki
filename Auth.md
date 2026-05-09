# API Design (Based on `lib/features`)

## Base Response Contract

For any feature that **does not have an Entity model**, response should be:

```json
{
  "success": true,
  "data": object
  "message": "Operation completed successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null
  "message": "Reason of failure"
}
```

---

## Register

**Source model:** `RegisterParams` (`lib/features/register_params.dart`)

### Endpoint

`POST /auth/register`

### Request

```json
{
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "phoneNumber": "string",
  "gender": "string",
  "dateOfBirth": "date"
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null
  "message": "Registration request created"
}
```

Failure:

```json
{
  "success": false,
  "data": null
  "message": "Phone number already exists"
}
```

---

## Resend OTP

**Source model:** `ResendOtpParams` (`lib/features/resend_otp_params.dart`)

### Endpoint

`POST /auth/resend-otp`

### Request

```json
{
  "phoneNumber": "string"
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "data": null
  "message": "OTP sent successfully"
}
```

Failure:

```json
{
  "success": false,
  "data": null
  "message": "Too many attempts, try later"
}
```

---

## Verify OTP

**Source models:**

- `VerifyOtpParams` (`lib/features/verify_otp_params.dart`)
- `VerifyOtpEntity` (`lib/features/verify_otp_entity.dart`)

### Endpoint

`POST /auth/verify-otp`

### Request

```json
{
  "phoneNumber": "string",
  "otp": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "OTP verified",
  "data": {
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "phoneNumber": "string",
    "gender": "string",
    "dateOfBirth": "date",
    "token": "string",
    "refreshToken": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "data": null
  "message": "Invalid OTP"
}
```

---

## Login

**Source model:** `LoginParams` (`lib/features/login_params.dart`)

### Endpoint (assumed)

`POST /auth/login`

### Request (assumed)

```json
{
  "phoneNumber": "string"
}
```

### Success Response

```json
{
  "success": true,
  "data": null
  "message": "Login request accepted",
}
```

### Failure Response

```json
{
  "success": false,
  "data": null
  "message": "User not found"
}
```

---

## Onboarding

**Source model:** `OnboardingEntity` (`lib/features/onboarding_entity.dart`)

### Endpoint

`GET /onboarding`

### Request

No body

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Onboarding loaded",
  "data": [
    {
      "id": number
      "title": "string",
      "description": "string",
      "mediaType": "string", => image || video
      "mediaUrl": "string"
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "data": null
  "message": "Unable to load onboarding data"
}
```

---

## Notes

- Field names match your current Dart models exactly.
- Features without an entity return only `{ success, message }`.
- Login request shape is marked **assumed** because there is no `LoginParams` model currently.
