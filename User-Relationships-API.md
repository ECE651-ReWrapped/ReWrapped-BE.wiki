# User Relationships Endpoints

This section of the documentation details the endpoints for searching users, following/unfollowing users, and checking if a user is followed.

## Search Users

### `POST /searchUser`

Searches for users by name or email.

#### Body Parameters

- `query`: The search string used to match user names or email addresses.

#### Responses

- **200 OK**: Returns a list of users matching the query.
- **500 Internal Server Error**: Indicates a server error.

## Follow User

### `POST /followUser`

Allows a user to follow another user.

#### Body Parameters

- `targetID`: The ID of the user to be followed.

#### Responses

- **200 OK**: Follow successful.
- **401 Unauthorized**: Indicates the source user ID extraction failed.
- **404 Not Found**: Source or target user does not exist.
- **409 Conflict**: User is already followed or attempting to follow themselves.
- **500 Internal Server Error**: Unexpected server error.

## Unfollow User

### `DELETE /unfollowUser`

Allows a user to unfollow another user.

#### Body Parameters

- `targetID`: The ID of the user to be unfollowed.

#### Responses

- **200 OK**: User unfollowed successfully.
- **400 Bad Request**: Unable to unfollow user (e.g., user not currently followed).
- **401 Unauthorized**: Cannot unfollow self or source user ID extraction failed.
- **500 Internal Server Error**: Unexpected server error.

## Check Follow Status

### `GET /isFollowed`

Checks if the currently authenticated user is following another user.

#### Query Parameters

- `targetID`: The ID of the user to check follow status against.

#### Responses

- **200 OK**: Returns a boolean indicating follow status.
- **401 Unauthorized**: Indicates the source user ID extraction failed.
- **500 Internal Server Error**: Server error.

## Notes

- The `extract` function is used internally to determine the ID of the requesting user based on JWT tokens stored in cookies. This function is critical for identifying the source user in follow-related actions.
- The endpoints rely on proper authentication and the presence of a valid JWT token in the user's cookies for identifying the requestor.
- Error handling includes specific cases for database constraints (e.g., attempting to follow a user that is already followed) and verification of user existence.

This documentation outlines the core functionality for managing user relationships within the application, including endpoints for searching for users, managing follow relationships, and verifying the status of these relationships.
