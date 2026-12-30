# Protocol

## Files

All the files are in `<YourProject>/Saved/SoundBridge/`.

| File | Written by | Content |
|---|---|---|
| `sound_request.json` | you | the command to run |
| `sound_ack.json` | plugin | the request was seen |
| `sound_response.json` | plugin | the result |
| `permissions.json` | plugin, then you | what is allowed |

## Exchange

1. Write the request to a temporary file in the same folder, then rename it `sound_request.json`: it is never read half written.
2. The plugin reads it within 1.5 seconds and writes `sound_ack.json`.
3. The command runs in the editor, on the game thread.
4. The plugin writes `sound_response.json` and deletes the request.
5. Read the answer whose `id` is yours: an older answer can still be there.

Send one request at a time.

## Request

```json
{"id": "1", "command": "wrap_waves_in_cues", "args": {"folder": "/Game/Sounds/Music", "looping": true}}
```

| Field | Meaning |
|---|---|
| `id` | any text; copied into the answer |
| `command` | name of the command, see the [API reference](Commands.md) |
| `args` | arguments; `{}` when there are none |

## Answer

```json
{"id": "1", "status": "ok", "message": "...", "data": {}}
```

| `status` | Meaning |
|---|---|
| `ok` | done; `data` holds the result, when there is one |
| `error` | failed; `message` says why |
| `permission_denied` | refused by `permissions.json` |

An unknown command answers `error`.

## Permissions

`Saved/SoundBridge/permissions.json` is created at the first start, with everything allowed:

```json
{"allow_runtime_play": true}
```

| Setting | When it is `false`, refuses |
|---|---|
| `allow_runtime_play` | `play_sound_at_location` |

The file is read when the editor starts. A refused command answers `status: "permission_denied"`.
