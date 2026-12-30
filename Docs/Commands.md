# API reference

28 commands. Each request has the same form (see [Protocol](Protocol.md)); only `command` and `args` change.

In the tables, **required** arguments come first. When an argument is optional, its default value is given if it has one.

| Family | Commands |
|---|---|
| [Assets](#assets) | [`list_sounds`](#list_sounds), [`get_sound_info`](#get_sound_info), [`save_sound`](#save_sound), [`delete_sound`](#delete_sound), [`duplicate_cue`](#duplicate_cue) |
| [Create](#create) | [`create_sound_cue`](#create_sound_cue), [`wrap_waves_in_cues`](#wrap_waves_in_cues), [`create_sound_class`](#create_sound_class), [`create_sound_mix`](#create_sound_mix), [`create_sound_attenuation`](#create_sound_attenuation) |
| [Edit cues](#edit-cues) | [`set_cue_property`](#set_cue_property), [`bulk_set_cue_property`](#bulk_set_cue_property), [`set_cue_looping`](#set_cue_looping), [`set_cue_wave`](#set_cue_wave), [`add_fade_in_node`](#add_fade_in_node), [`remove_fade_in_node`](#remove_fade_in_node) |
| [Classes and mixes](#classes-and-mixes) | [`set_sound_class_volume`](#set_sound_class_volume), [`set_sound_class_property`](#set_sound_class_property), [`clear_passive_mix_modifiers`](#clear_passive_mix_modifiers) |
| [Widgets](#widgets) | [`list_widget_sounds`](#list_widget_sounds), [`set_button_sounds`](#set_button_sounds), [`set_widget_sound_property`](#set_widget_sound_property) |
| [Play](#play) | [`play_sound_at_location`](#play_sound_at_location), [`stop_all_sounds`](#stop_all_sounds), [`push_sound_mix_modifier`](#push_sound_mix_modifier), [`pop_sound_mix_modifier`](#pop_sound_mix_modifier), [`set_sound_class_runtime_volume`](#set_sound_class_runtime_volume) |
| [Plugin](#plugin) | [`get_version`](#get_version) |

## Good to know

- It works with sound cues. It does not edit MetaSounds.
- Most edits stay in memory: call `save_sound`. `wrap_waves_in_cues` and `bulk_set_cue_property` save the cues themselves.
- `delete_sound` deletes the asset. Keep your project under source control.

## Assets

### `list_sounds`

Lists the sounds of a folder.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `type` | string | `All` | `SoundWave`, `SoundCue`, `SoundClass`, `SoundMix` or `All` |
| `folder` | string | `/Game` | Content folder |

```json
{"id": "1", "command": "list_sounds", "args": {}}
```

Answer, in `data`: `count`, `sounds`. Inside them: `path`, `name`, `class`.

### `get_sound_info`

Properties of a sound, a class or a mix.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |

```json
{"id": "1", "command": "get_sound_info", "args": {"path": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `path`, `name`, `type`, `duration_sec`, `num_channels`, `sample_rate`, `volume`, `pitch`, `sound_class`, `volume_multiplier`, `pitch_multiplier`, `max_distance`, `attenuation`, `b_apply_ambient_volumes`, `b_is_ui_sound`, `b_is_music`, `b_apply_effects`, `b_reverb`, `b_always_play`, `b_center_channel_only`, `default_submix`, `passive_mix_modifier_count`, `passive_mix_modifiers`, `parent`, `child_count`, `fade_in_time`, `fade_out_time`, `class_adjusters`, `adjusters`. Inside them: `mix`, `min_volume_threshold`, `max_volume_threshold`, `class`, `volume_adjuster`, `pitch_adjuster`, `apply_to_children`.

### `save_sound`

Writes the asset to the disk.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |

```json
{"id": "1", "command": "save_sound", "args": {"path": "/Game/Sounds/Click_Cue"}}
```

Answer: `status` and `message` only.

### `delete_sound`

Deletes the asset.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |

```json
{"id": "1", "command": "delete_sound", "args": {"path": "/Game/Sounds/Click_Cue"}}
```

Answer: `status` and `message` only.

### `duplicate_cue`

Copies a cue, and changes its wave if you give one.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `src` | string | **required** | Cue to copy |
| `dst` | string | **required** | Cue to create |
| `wave` | string |  | Sound wave to use in the copy |
| `overwrite` | boolean | `false` | Delete the asset already at `dst` |

```json
{"id": "1", "command": "duplicate_cue", "args": {"src": "/Game/Sounds/Click_Cue", "dst": "/Game/Sounds/Click2_Cue"}}
```

Answer, in `data`: `dst`, `wave_players_total`, `wave_players_changed`.

## Create

### `create_sound_cue`

Creates a cue from one or several waves.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Asset to create |
| `wave_paths` | array | **required** | Sound waves |
| `random` | boolean | `false` | Pick one of the waves at random |
| `looping` | boolean | `false` | Make the sound loop |
| `sound_class` | string |  | Sound class asset |
| `attenuation` | string |  | Sound attenuation asset |
| `volume` | number | `1.0` | Volume multiplier |
| `pitch` | number | `1.0` | Pitch multiplier |

```json
{"id": "1", "command": "create_sound_cue", "args": {"path": "/Game/Sounds/Click_Cue", "wave_paths": ["/Game/Sounds/Click"]}}
```

Answer, in `data`: `path`, `asset_name`, `wave_count`, `random`.

### `wrap_waves_in_cues`

Creates one cue for each wave of a folder. Cues that exist are skipped.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `folder` | string | **required** | Content folder |
| `looping` | boolean | `false` | Make the sound loop |
| `suffix` | string | `_Cue` | Added to the name of the wave |
| `recursive` | boolean | `true` | Include the subfolders |
| `sound_class` | string |  | Sound class asset |

```json
{"id": "1", "command": "wrap_waves_in_cues", "args": {"folder": "/Game/Example"}}
```

Answer, in `data`: `created`, `skipped`, `total_waves`, `paths`.

### `create_sound_class`

Creates a sound class.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Asset to create |
| `parent` | string |  | Parent sound class |
| `volume` | number | `1.0` | Volume multiplier |
| `pitch` | number | `1.0` | Pitch multiplier |

```json
{"id": "1", "command": "create_sound_class", "args": {"path": "/Game/Sounds/Music"}}
```

Answer, in `data`: `path`.

### `create_sound_mix`

Creates a sound mix.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Asset to create |
| `fade_in_time` | number | `0.2` | Seconds |
| `fade_out_time` | number | `0.2` | Seconds |

```json
{"id": "1", "command": "create_sound_mix", "args": {"path": "/Game/Sounds/Mix_Menu"}}
```

Answer, in `data`: `path`.

### `create_sound_attenuation`

Creates attenuation settings.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Asset to create |
| `falloff_distance` | number | `1500.0` | Distance over which the sound fades, in cm |
| `inner_radius` | number | `0.0` | Radius at full volume, in cm |

```json
{"id": "1", "command": "create_sound_attenuation", "args": {"path": "/Game/Sounds/Att_Near"}}
```

Answer, in `data`: `path`, `falloff_distance`.

## Edit cues

### `set_cue_property`

Changes the class, attenuation, volume or pitch of a cue. Only what you give is changed.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |
| `volume` | number | `0` | Volume multiplier |
| `pitch` | number | `0` | Pitch multiplier |
| `sound_class` | string |  | Sound class asset |
| `attenuation` | string |  | Sound attenuation asset |

```json
{"id": "1", "command": "set_cue_property", "args": {"path": "/Game/Sounds/Click_Cue", "volume": 0.6}}
```

Answer, in `data`: `changed`.

### `bulk_set_cue_property`

Same thing for every cue of a folder.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `folder` | string | **required** | Content folder |
| `volume` | number | `0` | Volume multiplier |
| `pitch` | number | `0` | Pitch multiplier |
| `looping` | boolean |  | Make the sound loop |
| `recursive` | boolean | `true` | Include the subfolders |
| `sound_class` | string |  | Sound class asset |

```json
{"id": "1", "command": "bulk_set_cue_property", "args": {"folder": "/Game/Example", "volume": 0.6}}
```

Answer, in `data`: `modified`, `total_cues`.

### `set_cue_looping`

Makes a cue loop, or not.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |
| `looping` | boolean | `true` | Make the sound loop |

```json
{"id": "1", "command": "set_cue_looping", "args": {"path": "/Game/Sounds/Click_Cue", "looping": true}}
```

Answer, in `data`: `wave_players_total`, `changed`, `looping`.

### `set_cue_wave`

Changes the wave played by a cue.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `wave` | string | **required** | New sound wave |
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |
| `wave_player_name` | string |  | Wave player to change. Without it: all of them |

```json
{"id": "1", "command": "set_cue_wave", "args": {"wave": "/Game/Sounds/Click", "path": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `wave_players_total`, `changed`, `new_wave`.

### `add_fade_in_node`

Adds a fade-in to a cue, or changes its duration.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |
| `fade_duration` | number | `3.0` | Seconds |

```json
{"id": "1", "command": "add_fade_in_node", "args": {"path": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `fade_duration`, `was_existing`, `enveloper_node`, `graph_status`.

### `remove_fade_in_node`

Removes the fade-in.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |

```json
{"id": "1", "command": "remove_fade_in_node", "args": {"path": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `original_child`, `graph_status`.

## Classes and mixes

### `set_sound_class_volume`

Sets the volume of a class, in the asset.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `volume` | number | **required** | Volume multiplier |
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |

```json
{"id": "1", "command": "set_sound_class_volume", "args": {"volume": 0.8, "path": "/Game/Sounds/Music"}}
```

Answer: `status` and `message` only.

### `set_sound_class_property`

Changes the properties of a class. Only what you give is changed.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |
| `volume` | number | `0` | Volume multiplier |
| `pitch` | number | `0` | Pitch multiplier |
| `lowpass_frequency` | number | `0` | Low-pass filter frequency |
| `voice_center_channel_volume` | number | `0` | Volume sent to the center channel |
| `applies_to_zone` | boolean | `false` | Affected by audio volumes |

```json
{"id": "1", "command": "set_sound_class_property", "args": {"path": "/Game/Sounds/Music", "volume": 0.5}}
```

Answer, in `data`: `changed`.

### `clear_passive_mix_modifiers`

Removes the passive sound mix modifiers of a class.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |

```json
{"id": "1", "command": "clear_passive_mix_modifiers", "args": {"path": "/Game/Sounds/Music"}}
```

Answer, in `data`: `removed_count`.

## Widgets

### `list_widget_sounds`

Sounds used by a Widget Blueprint.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `widget_blueprint` | string | **required** | Widget Blueprint asset |

```json
{"id": "1", "command": "list_widget_sounds", "args": {"widget_blueprint": "/Game/UI/WBP_MainMenu"}}
```

Answer, in `data`: `count`, `sounds`. Inside them: `widget`, `widget_class`, `slot`, `sound`.

### `set_button_sounds`

Sets the sounds of a button.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `button_name` | string | **required** | Name of the button in the widget tree |
| `widget_blueprint` | string | **required** | Widget Blueprint asset |
| `pressed_sound` | string |  | Sound when pressed |
| `hovered_sound` | string |  | Sound when hovered |

```json
{"id": "1", "command": "set_button_sounds", "args": {"button_name": "Button_Play", "widget_blueprint": "/Game/UI/WBP_MainMenu", "pressed_sound": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `changed`, `button`, `widget_blueprint`.

### `set_widget_sound_property`

Sets any sound property of a widget.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `widget_blueprint` | string | **required** | Widget Blueprint asset |
| `widget_name` | string | **required** | Name of the widget |
| `property` | string | **required** | Name of the property |
| `sound_path` | string | **required** | Sound asset |

```json
{"id": "1", "command": "set_widget_sound_property", "args": {"widget_blueprint": "/Game/UI/WBP_MainMenu", "widget_name": "Button_Play", "property": "PressedSound", "sound_path": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `widget`, `property`, `sound`.

## Play

### `play_sound_at_location`

Plays a sound in the running game, else in the editor world.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | **required** | Sound asset, e.g. `/Game/Sounds/Click_Cue` |
| `x` | number | `0` | Position in cm |
| `y` | number | `0` | Position in cm |
| `z` | number | `0` | Position in cm |
| `volume` | number | `1.0` | Volume multiplier |
| `pitch` | number | `1.0` | Pitch multiplier |

```json
{"id": "1", "command": "play_sound_at_location", "args": {"path": "/Game/Sounds/Click_Cue"}}
```

Answer, in `data`: `play_id`, `world_type`.

### `stop_all_sounds`

Stops the sounds started by the plugin.

No arguments.

```json
{"id": "1", "command": "stop_all_sounds", "args": {}}
```

Answer: `status` and `message` only.

### `push_sound_mix_modifier`

Starts a sound mix.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `mix_path` | string | **required** | Sound mix asset |

```json
{"id": "1", "command": "push_sound_mix_modifier", "args": {"mix_path": "/Game/Sounds/Mix_Menu"}}
```

Answer: `status` and `message` only.

### `pop_sound_mix_modifier`

Stops a sound mix.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `mix_path` | string | **required** | Sound mix asset |

```json
{"id": "1", "command": "pop_sound_mix_modifier", "args": {"mix_path": "/Game/Sounds/Mix_Menu"}}
```

Answer: `status` and `message` only.

### `set_sound_class_runtime_volume`

Changes a class for the running game only, not in the asset.

| Argument | Type | Default | Meaning |
|---|---|---|---|
| `sound_class` | string | **required** | Sound class asset |
| `fade` | number | `0.5` | Seconds to reach the new volume |
| `volume` | number | `1.0` | Volume multiplier |
| `pitch` | number | `1.0` | Pitch multiplier |

```json
{"id": "1", "command": "set_sound_class_runtime_volume", "args": {"sound_class": "/Game/Sounds/Music"}}
```

Answer: `status` and `message` only.

## Plugin

### `get_version`

Name and version.

No arguments.

```json
{"id": "1", "command": "get_version", "args": {}}
```

Answer, in `data`: `version`, `plugin`.
