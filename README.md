# Sound Bridge

**Set up sound cues, classes, mixes and attenuation from a script or an AI assistant.**

```mermaid
flowchart LR
    A[Script or AI assistant] -- "request (JSON file)" --> B[SoundBridge in the Unreal Editor]
    B --> C[Cues, classes, mixes, attenuation, widget sounds]
    B -- "answer (JSON file)" --> A
```

## What it does

- Create sound cues, sound classes, sound mixes and attenuation settings
- Turn a folder of sound waves into sound cues at once
- Set volume, pitch, looping, class and fade-in on one cue or on a folder
- List the sounds of your widgets, and set the sounds of your buttons
- Play a sound at a location, push and pop sound mixes

## What you can ask your AI assistant

- *"Make a looping cue for each wave of /Game/Music and put them in the Music class."*
- *"Set the volume of every ambience cue to 0.6."*
- *"Which buttons of WBP_MainMenu have no click sound?"*

The plugin does not include an assistant. It works with any tool that can read and write files on your computer, and with your own scripts.

## Example

```python
send("wrap_waves_in_cues", folder="/Game/Sounds/Music", looping=True)
send("get_sound_info", path="/Game/Sounds/Music/Theme_Cue")
```

`send` is a function of 25 lines, given in [Getting started](Docs/Getting-Started.md).

## Documentation

| Page | Content |
|---|---|
| [Getting started](Docs/Getting-Started.md) | install, first request, Python client, use with an AI assistant |
| [API reference](Docs/Commands.md) | the 28 commands, with their arguments, answers and an example |
| [How it works](Docs/How-It-Works.md) | diagrams: parts, exchange, errors |
| [Protocol](Docs/Protocol.md) | files, request and answer formats, permissions |
| [Troubleshooting](Docs/Troubleshooting.md) | common problems and questions |

## Requirements

Unreal Engine 5.7, Windows 64-bit. Editor only: nothing is added to a packaged game. No network port is opened. Works without any other plugin.

## Support

Questions and problems: [open an issue](https://github.com/fabienlacaze/SoundBridge-docs/issues).

This repository holds the documentation only. The plugin itself is distributed on Fab, under the Fab Standard License (release in preparation).
