# How it works

## The parts

```mermaid
flowchart LR
    subgraph Outside[Outside Unreal]
        S[Your script]
        A[AI assistant]
    end
    subgraph Folder["Saved/SoundBridge"]
        Q[sound_request.json]
        R[sound_response.json]
    end
    subgraph Editor[Unreal Editor]
        W[SoundBridge]
        C["Creates and edits sound assets, plays sounds"]
        O["Cues, classes, mixes, attenuation, widget sounds"]
    end
    S --> Q
    A --> Q
    Q --> W
    W --> C --> O
    W --> R
    R --> S
    R --> A
```

The plugin is an editor module in C++. It uses the functions of the Unreal Editor itself, and adds nothing to your game.

## One request

```mermaid
sequenceDiagram
    participant Y as Script or assistant
    participant F as Saved folder
    participant P as SoundBridge
    participant E as Unreal Editor
    Y->>F: write sound_request.json
    P->>F: sees the request (checked every 1.5 s)
    P->>F: write sound_ack.json
    P->>E: run the command
    E-->>P: result or error
    P->>F: write sound_response.json
    P->>F: delete the request
    Y->>F: read the answer with the same id
```

## What can happen

```mermaid
flowchart TD
    A[Request] --> B{Valid JSON and known command?}
    B -- no --> X[status: error]
    B -- yes --> P{Allowed in permissions.json?}
    P -- no --> X
    P -- yes --> D
    D{Arguments and asset found?}
    D -- no --> X
    D -- yes --> E[Command runs]
    E --> F{Success?}
    F -- no --> X
    F -- yes --> G[status: ok]
```

An error never changes the format of the answer: `message` always says what went wrong.

## Commands by family

```mermaid
mindmap
  root((SoundBridge))
    Assets
      list_sounds
      get_sound_info
      save_sound
      delete_sound
      duplicate_cue
    Create
      create_sound_cue
      wrap_waves_in_cues
      create_sound_class
      create_sound_mix
      create_sound_attenuation
    Edit cues
      set_cue_property
      bulk_set_cue_property
      set_cue_looping
      set_cue_wave
      add_fade_in_node
      remove_fade_in_node
    Classes and mixes
      set_sound_class_volume
      set_sound_class_property
      clear_passive_mix_modifiers
    Widgets
      list_widget_sounds
      set_button_sounds
      set_widget_sound_property
    Play
      play_sound_at_location
      stop_all_sounds
      push_sound_mix_modifier
      pop_sound_mix_modifier
      set_sound_class_runtime_volume
    Plugin
      get_version
```

## Good to know

- It works with sound cues. It does not edit MetaSounds.
- Most edits stay in memory: call `save_sound`. `wrap_waves_in_cues` and `bulk_set_cue_property` save the cues themselves.
- `delete_sound` deletes the asset. Keep your project under source control.
