This page documents a subset of Game-related endpoints exposed by the EmuSync local agent.

These endpoints allow read-only access to game information that has already been configured through the EmuSync UI.
Endpoints for creating, updating, or deleting games are intentionally not documented, as game management is expected to be performed through the UI.

## Base URL

All endpoints are relative to:

```
http://localhost:5353
```

## Get Game List

Returns a list of all games that have been configured in EmuSync on the current device.

**URL**

```
GET /Game
```

**Parameters**

None.

**Example Request**

```
GET http://localhost:5353/Game
```

**Successful Response**

- 200 OK
- Returns a JSON array of games.

**Example Response**

```json
[
    {
        "id": "abcdef123456",
        "name": "Example Game",
        "autoSync": true,
        "lastSyncedFrom": "Device 2 ID",
        "lastSyncTimeUtc": "2024-01-01T12:00:00Z",
        "maximumLocalGameBackups": 7,
        "syncSourceIdLocations": {
            "abcdef": "C:\\Your\\Location"
        },
        "syncStatusId": 2,
        "storageBytes": 12345678
    },

    {
        "id": "xyz987654321",
        "name": "Another Game",
        "autoSync": false,
        "maximumLocalGameBackups": null,
        "syncSourceIdLocations": {
            "abcdef": "C:\\Your\\Location"
        },
        "lastSyncedFrom": null,
        "lastSyncTimeUtc": null,
        "syncStatusId": 1,
        "storageBytes": null
    }
]
```

**Possible Error Responses**

- 500 Internal Server Error – An unexpected error occurred while retrieving the game list.

## Get Game By ID

Returns detailed information about a specific game.

**URL**

```
GET /Game/{id}
```

**Parameters**

- id (string) – The unique ID of the game.

**Example Request**

```
GET http://localhost:5353/Game/abcdef123456
```

**Successful Response**

- 200 OK
- Returns a JSON object describing the game.

**Example Response**

```json
{
    "id": "abcdef123456",
    "name": "Example Game",
    "autoSync": true,
    "maximumLocalGameBackups": null,
    "syncSourceIdLocations": {
        "abcdef": "C:\\Your\\Location"
    },
    "lastSyncedFrom": "Device 2 ID",
    "lastSyncTimeUtc": "2024-01-01T12:00:00Z",
    "storageBytes": 12345678
}
```

**Possible Error Responses**

- 404 Not Found – No game exists with the provided ID.
- 500 Internal Server Error – An unexpected error occurred while retrieving the game.

## Get Game Backups

Returns a list of available backups for a specific game.

**URL**

```
GET /Game/{id}/Backups
```

**Parameters**

- id (string) – The unique ID of the game.

**Example Request**

```
GET http://localhost:5353/Game/abcdef123456/Backups
```

**Successful Response**

- 200 OK
- Returns a JSON array of backups for the game.

**Example Response**

```json
[
  {
    "id": "backup789",
    "createdAtUtc": "2024-01-01T10:30:00Z",
    "storageBytes": 456789
  },
  {
    "id": "backup456",
    "createdAtUtc": "2023-12-31T18:45:00Z",
    "storageBytes": 432123
  }
]
```

**Possible Error Responses**

- 404 Not Found – No game exists with the provided ID.
- 500 Internal Server Error – An unexpected error occurred while retrieving backups.

## Notes

- All Game endpoints are read-only.
- Games should be created and managed through the EmuSync UI.
- IDs used in these endpoints correspond to the game IDs shown in the EmuSync interface.
