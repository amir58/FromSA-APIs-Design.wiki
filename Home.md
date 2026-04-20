# API Design (Based on `lib/features`)

## Base Response Contract

For any feature that **does not have an Entity model**, response should be:

```json
{
  "success": true,
  "message": "Operation completed successfully"
}
```

Failure:

```json
{
  "success": false,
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
  "gender": "string"
}
```

### Response

_No entity -> use base response contract._

Success:

```json
{
  "success": true,
  "message": "Registration request created"
}
```

Failure:

```json
{
  "success": false,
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
  "message": "OTP sent successfully"
}
```

Failure:

```json
{
  "success": false,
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
    "token": "string",
    "refreshToken": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
  "message": "Invalid OTP"
}
```

---

## Login

**Source model:** `LoginEntity` (`lib/features/login_entity.dart`)

### Endpoint (assumed)

`POST /auth/login`

### Request (assumed)

```json
{
  "phoneNumber": "string"
}
```

### Success Response (Entity-backed)

```json
{
  "success": true,
  "message": "Login request accepted",
  "data": {
    "phoneNumber": "string"
  }
}
```

### Failure Response

```json
{
  "success": false,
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
      "title": "string",
      "description": "string",
      "imageUrl": "string"
    }
  ]
}
```

### Failure Response

```json
{
  "success": false,
  "message": "Unable to load onboarding data"
}
```

---

## Notes

- Field names match your current Dart models exactly.
- Features without an entity return only `{ success, message }`.
- Login request shape is marked **assumed** because there is no `LoginParams` model currently.
