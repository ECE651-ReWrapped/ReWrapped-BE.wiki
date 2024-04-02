# API Documentation

Welcome to the Spotify Integration API Documentation. This guide provides detailed information on using the API to authenticate Spotify users, fetch recently played tracks, recommend music based on user history, and identify top genres for users.

## Table of Contents

- [Overview](#overview)
- [Base URL](#base-url)
- [Authentication](#authentication)
  - [Login with Spotify](#get-loginspotify)
  - [Spotify Callback](#get-callback)
- [API Endpoints](#api-endpoints)
  - [Recently Played Tracks](#get-apirecently-playeduserid)
  - [Recommended Tracks](#get-apirecommendeduserid)
  - [Top Genres](#get-apitop-genresuserid)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [Sample Request](#sample-request)
- [Additional Information](#additional-information)

## Overview

This API interfaces with Spotify to allow for user authentication, music recommendation based on user preferences, retrieval of recently played tracks, and analysis of top genres.

## Base URL

All API requests should be made to the `[base_url]`. Replace `[base_url]` with the actual URL of the API.

## Authentication

### `GET /loginSpotify`

Begins the Spotify user authentication process.

#### Responses

- **302 Found**: Redirects user to Spotify's authorization page.

### `GET /callback`

Handles redirect from Spotify post-authentication, exchanging an authorization code for an access token.

#### Query Parameters

- `code`: The authorization code received from Spotify.
- `state`: Unique state parameter to protect against CSRF attacks.

#### Responses

- **302 Found**: Redirects to a success or error page based on authentication result.

## API Endpoints

### `GET /api/recently-played/:userId`

Fetches recently played tracks for a specified user.

#### URL Parameters

- `userId`: The user's unique identifier.

#### Success Response

- **200 OK**: JSON array of recently played tracks.

#### Error Response

- **500 Internal Server Error**: Returns an error message in case of failure.

### `GET /api/recommended/:userId`

Retrieves track recommendations for a specified user.

#### URL Parameters

- `userId`: The user's unique identifier.

#### Success Response

- **200 OK**: JSON array of recommended tracks.

#### Error Response

- **500 Internal Server Error**: Returns an error message in case of failure.

### `GET /api/top-genres/:userId`

Identifies the top music genres for a specified user.

#### URL Parameters

- `userId`: The user's unique identifier.

#### Success Response

- **200 OK**: JSON array of top genres.

#### Error Response

- **500 Internal Server Error**: Returns an error message in case of failure.

## Error Handling

Errors are communicated using standard HTTP status codes, along with a JSON response that includes a detailed error message.

- **401 Unauthorized**: The request lacks valid authentication credentials.
- **404 Not Found**: The requested resource could not be located.
- **500 Internal Server Error**: An unexpected condition was encountered on the server.

## Rate Limiting

To ensure equitable access to the API for all users, rate limiting is enforced. Clients exceeding these limits will receive a `429 Too Many Requests` response. Consult the API headers to track your current usage against the quota.

## Sample Request

Here's an example of making a request to the API using JavaScript's Fetch API:

```javascript
fetch('[base_url]/api/recently-played/:userId', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
  },
})
.then(response => response.json())
.then(data => console.log(data))
.catch((error) => console.error('Error:', error));

