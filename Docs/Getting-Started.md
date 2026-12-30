# Getting started

## Install

1. Install the plugin from Fab, or copy the `SoundBridge` folder into the `Plugins` folder of a C++ project.
2. Open the project. Accept if the editor asks to rebuild modules.
3. Check that **Edit > Plugins > SoundBridge** is enabled.

The plugin starts with the editor. Its tab, in **Window > Dev Tools**, shows its state; you do not need it to send requests.

## First request

Create the file `<YourProject>/Saved/SoundBridge/sound_request.json`:

```json
{"id": "1", "command": "get_version", "args": {}}
```

The editor reads it within 1.5 seconds and writes the answer in `sound_response.json`, in the same folder. Every command works the same way.

## Python client

No package to install. Copy this, and change the path:

```python
import json, os, time, uuid

SAVED = r"C:/Path/To/YourProject/Saved/SoundBridge"   # change this to your project

def send(command, timeout=60, **args):
    """Write a request, wait for the plugin's answer, return its data."""
    request, answer = (os.path.join(SAVED, "sound_%s.json" % n) for n in ("request", "response"))
    rid = uuid.uuid4().hex
    with open(request + ".tmp", "w", encoding="utf-8") as f:
        json.dump({"id": rid, "command": command, "args": args}, f)
    os.replace(request + ".tmp", request)
    end = time.time() + timeout
    while time.time() < end:
        time.sleep(0.2)
        try:
            with open(answer, encoding="utf-8-sig") as f:
                r = json.load(f)
        except (OSError, ValueError):
            continue
        if r.get("id") == rid:
            if r.get("status") != "ok":
                raise RuntimeError(r.get("message"))
            return r.get("data")
    raise TimeoutError("No answer: is the editor open with the plugin enabled?")

send("wrap_waves_in_cues", folder="/Game/Sounds/Music", looping=True)
send("get_sound_info", path="/Game/Sounds/Music/Theme_Cue")
```

The same code is in [PYTHON_EXAMPLE.py](PYTHON_EXAMPLE.py).

## With an AI assistant

An assistant that can read and write files (Claude Code, Cursor, Codex...) needs no other setup. Tell it once how to talk to the plugin, for example
in the `CLAUDE.md` or `AGENTS.md` file of your project:

```
To work with cues, classes, mixes, attenuation, widget sounds: write one request at a time in Saved/SoundBridge/sound_request.json
as {"id": "...", "command": "...", "args": {...}}, then read Saved/SoundBridge/sound_response.json until "id" is the same.
The commands are described in Plugins/SoundBridge/Docs/Commands.md. The editor must be open.
```

If the plugin is installed in the engine from Fab, give the path of its `Docs` folder there, or the address of this page.

Then ask in your own words. Keep your project under source control, and look at the changes before you submit them.
