
This page documents the GameSync endpoints exposed by the EmuSync local agent.  
These endpoints are intended for advanced users who wish to automate game save synchronization outside of the EmuSync GUI (for example, via scripts or third-party tools).

All endpoints are exposed by the locally running EmuSync agent and operate on existing games configured through the UI.

## Base Information

**Base URL**

```
http://localhost:5353
```

**Authentication**

- No authentication is required. The API is only accessible locally while the EmuSync agent is running.

**Common Error Responses**
All endpoints may return the following error responses:

- **400 Bad Request** – The request is invalid (for example, no sync source has been configured).
- **404 Not Found** – The specified game ID or resource could not be found.
- **500 Internal Server Error** – An unexpected error occurred within the agent.

Error responses are returned in a standard JSON error format.

## Get Sync Status

Returns the current synchronization status for a game, including whether an upload or download is required.

**URL**

```
GET /GameSync/{id}
```

**Parameters**

- `id` (string) – The unique ID of the game.

**Example Request**

```
GET http://localhost:5353/GameSync/abcdef123456
```

**Successful Response**

- **200 OK**
- Returns a JSON object describing the current sync state.

**Example Response**

```json
{
  "lastSyncedFrom": "Local",
  "lastSyncedAtUtc": "2024-01-01T12:00:00Z",
  "latestWriteTimeUtc": "2024-01-01T11:55:00Z",
  "localLatestWriteTimeUtc": "2024-01-01T11:55:00Z",
  "requiresUpload": false,
  "requiresDownload": false,
  "localFolderPathIsUnset": false,
  "localFolderPathExists": true,
  "storageBytes": 12345678
}
```

**Possible Error Responses**

- 400 Bad Request – No sync source has been configured.
- 404 Not Found – No game exists with the provided ID.

## Sync Now

Triggers a synchronization for the specified game.  
The agent automatically determines whether an upload or download is required based on the current sync status.

This endpoint performs the same action as clicking **Sync now** in the EmuSync UI.

**URL**

```
POST /GameSync/{id}
```

**Parameters**

- `id` (string) – The unique ID of the game.

**Example Request**

```
POST http://localhost:5353/GameSync/abcdef123456
```

- No request body is required.

**Successful Response**

- **200 OK**
- No response body is returned.

**Possible Error Responses**

- **400 Bad Request** – No sync source has been configured.
- **404 Not Found** – No game exists with the provided ID.

## Force Upload

Forces the local game save files to be uploaded to the configured cloud storage provider, regardless of the current synchronization status.

This endpoint can be used when you want to explicitly push local save data to the cloud.

**URL**

```
POST /GameSync/{id}/ForceUpload
```

**Parameters**

- id (string) – The unique ID of the game.

**Example Request**

```
POST http://localhost:5353/GameSync/abcdef123456/ForceUpload
```

- No request body is required.

**Successful Response**

- 200 OK
- No response body is returned

**Possible Error Responses**

- 400 Bad Request – No sync source has been configured.
- 404 Not Found – No game exists with the provided ID.

## Force Download

Forces the game save files to be downloaded from the configured cloud storage provider and applied locally, regardless of the current synchronization status.
This endpoint can be used when you want to explicitly pull the latest cloud save to the local device.

**URL**

```
POST /GameSync/{id}/ForceDownload
```

**Parameters**

- id (string) – The unique ID of the game.

**Example Request**

```
POST http://localhost:5353/GameSync/abcdef123456/ForceDownload
```

No request body is required.

**Successful Response**

- 200 OK
- No response body is returned.

**Possible Error Responses**

- 400 Bad Request – No sync source has been configured.
- 404 Not Found – No game exists with the provided ID.

## Restore From Backup

Restores a game’s save data from a specific backup.

This endpoint allows rolling back a game’s save files to a previously created backup snapshot.

**URL**

```
POST /GameSync/{id}/RestoreFromBackup/{backupId}
```

**Parameters**

- id (string) – The unique ID of the game.
- backupId (string) – The unique ID of the backup to restore.

**Example Request**

```
POST http://localhost:5353/GameSync/abcdef123456/RestoreFromBackup/backup789
```

- No request body is required.

**Successful Response**

- 200 OK
- No response body is returned.

**Possible Error Responses**

- 400 Bad Request – No sync source has been configured.
- 404 Not Found – The specified game or backup could not be found.

## Sync Progress

Returns information about the current synchronization progress for a game.

This endpoint can be polled to determine whether a sync is currently in progress and how far it has progressed.

**URL**

```
GET /GameSync/{id}/SyncProgress
```

**Parameters**

- id (string) – The unique ID of the game.

**Example Request**

```
GET http://localhost:5353/GameSync/abcdef123456/SyncProgress
```

**Successful Response**

- 200 OK
- Returns a JSON object describing the current sync progress.

**Example Response**

```json
{
    "inProgress": true,
    "overallCompletionPercent": 42.5,
    "currentStage": "UploadingFiles"
}
```

**Possible Error Responses**

- 404 Not Found – No game exists with the provided ID.
