# User Management Endpoints

This documentation provides details on the endpoints available for managing user authentication, registration, and account management.

## Table of Contents

- [Register a New User](#register-a-new-user)
- [Log In](#log-in)
- [Delete User](#delete-user)
- [Log Out](#log-out)
- [Verify Token](#verify-token)
- [Reset Password](#reset-password)
  - [Request Reset](#request-reset)
  - [Set New Password](#set-new-password)
- [Validate Token for Password Reset](#validate-token-for-password-reset)

## Register a New User

### `POST /register`

Registers a new user with the system.

#### Body Parameters

- `email`: User's email address.
- `name`: User's chosen name.
- `password`: User's chosen password.
- `confirmPassword`: Confirmation of the user's chosen password.

#### Responses

- **200 OK**: Successfully created account.
- **401 Unauthorized**: User already exists or passwords do not match.
- **500 Internal Server Error**: Server error.

## Log In

### `POST /login`

Logs in an existing user and returns a JWT token.

#### Body Parameters

- `email`: User's email address.
- `password`: User's password.

#### Responses

- **200 OK**: Successfully logged in.
- **401 Unauthorized**: User does not exist or incorrect password.
- **500 Internal Server Error**: Server error.

## Delete User

### `DELETE /delete`

Deletes an existing user from the system.

#### Body Parameters

- `email`: User's email address to be deleted.

#### Responses

- **200 OK**: User successfully deleted.
- **401 Unauthorized**: User does not exist.
- **500 Internal Server Error**: Server error.

## Log Out

### `POST /logout`

Logs out the user and clears the JWT token cookie.

#### No Body Parameters

#### Responses

- **200 OK**: Successfully logged out.
- **401 Unauthorized**: No token found or authentication failed.
- **400 Bad Request**: Authentication failed.
- **500 Internal Server Error**: Server error.

## Verify Token

### `GET /verifyToken`

Verifies if the provided JWT token is valid.

#### No Body Parameters

#### Responses

- **200 OK**: Token is valid.
- **404 Not Found**: No token found.
- **400 Bad Request**: Invalid token.
- **500 Internal Server Error**: Server error.

## Reset Password

### Request Reset

#### `POST /reset-password`

Requests a password reset and sends a token for resetting the password.

#### Body Parameters

- `email`: User's email address.

#### Responses

- **200 OK**: Password reset token sent.
- **401 Unauthorized**: Email does not exist.
- **500 Internal Server Error**: Server error.

### Set New Password

#### `PUT /reset-password`

Sets a new password using the token sent to the user's email.

#### Body Parameters

- `token`: Password reset token.
- `password`: New password.
- `confirmPassword`: Confirmation of the new password.

#### Responses

- **200 OK**: Password successfully reset.
- **400 Bad Request**: Token invalid or passwords do not match.
- **500 Internal Server Error**: Server error.

## Validate Token for Password Reset

### `GET /reset-password/:token`

Validates the token for password reset.

#### URL Parameters

- `token`: Password reset token from the user's email.

#### Responses

- **200 OK**: Token is valid.
- **400 Bad Request**: Invalid token.
- **500 Internal Server Error**: Server error.
