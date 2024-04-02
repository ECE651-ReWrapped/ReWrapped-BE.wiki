# Shared Playlist API Documentation

This documentation outlines the endpoints available in the Shared Playlist API, allowing users to create shared playlists, add tracks to playlists, and retrieve playlists and tracks.

## Table of Contents

- [Creating a New Shared Playlist](#creating-a-new-shared-playlist)
- [Fetching Shared Playlists](#fetching-shared-playlists)
- [Adding a Track to a Playlist](#adding-a-track-to-a-playlist)
- [Fetching All Tracks from a Playlist](#fetching-all-tracks-from-a-playlist)

## Creating a New Shared Playlist

### `POST /createNewSharedPlaylist`

Creates a new shared playlist.

#### Body Parameters

- `playlist_name`: The name of the new playlist.
- `createdByEmail`: The email address of the user creating the playlist.
- `sharedWithUsername`: The username of the user with whom the playlist is shared.

#### Responses

- **200 OK**: Successfully added playlist.
- **400 Bad Request**: Missing required fields.
- **401 Unauthorized**: User does not exist.
- **500 Internal Server Error**: Server error.

## Fetching Shared Playlists

### `GET /getSharedPlaylists`

Retrieves shared playlists based on the provided parameters.

#### Query Parameters

- `createdByUserEmail`: The email of the user who created the playlist.
- `sharedWithUsername` (optional): The username of the user with whom the playlist is shared.

#### Responses

- **200 OK**: Returns the count and list of shared playlists.
- **404 Not Found**: No existing playlists for this user or between these two users.
- **500 Internal Server Error**: Server error.

## Adding a Track to a Playlist

### `POST /addTrackToPlaylist`

Adds a track to an existing playlist.

#### Body Parameters

- `playlist_name`: The name of the playlist.
- `track_name`: The name of the track to add.
- `artist_name`: The name of the track's artist.

#### Responses

- **200 OK**: Track added to playlist successfully.
- **404 Not Found**: Playlist not found.
- **500 Internal Server Error**: Server error.

## Fetching All Tracks from a Playlist

### `GET /getAllTracksFromPlaylist`

Fetches all tracks from a specified playlist.

#### Query Parameters

- `playlist_name`: The name of the playlist.

#### Responses

- **200 OK**: Returns all tracks in the playlist.
- **404 Not Found**: Playlist not found.
- **500 Internal Server Error**: Server error.
