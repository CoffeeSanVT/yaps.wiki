The YAPS WebSocket server lets programs on the same computer, such as Streamer.bot, control the loaded model. The server is disabled by default.

1. In YAPS, open **Settings -> WebSocket Server** and turn on **Enable Server**.
2. Copy the displayed URL. The default is `ws://127.0.0.1:19167`. If you change the port while the server is running, reconnect the client using the new URL.
3. Expand **Callable Actions** to see the commands for the loaded model.

![websocket_callable](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/websocket_callable.png?raw=true)

## Message format

Send one message, such as `get_emotions` or `set_item:hat:true`. Recognized commands return JSON encoded as UTF-8 to all connected clients. The `status` field is `ok` or `error`. Unknown commands are logged and discarded.

## Commands

### `get_emotions`

Lists the model's emotions

```
> get_emotions
{"status": "ok", "emotions": ["happy", "anger", "sad"]}
```

### `set_emotion:<name>`

Toggles an emotion by default.

```
> set_emotion:happy
{"status": "ok", "emotion": "happy"}

> set_emotion:happy
{"status": "ok", "emotion": ""}

> set_emotion:nope
{"status": "error", "message": "emotion not found: nope (unknown emotion: nope)"}
```

### `get_items`

Lists the model's accessories and their visibility status

```
> get_items
{"status": "ok", "items": [{"name": "hat", "enabled": false}, {"name": "glasses", "enabled": true}]}
```

### `set_item:<name>`

Toggles an accessory's visibility. Use the exact name returned by `get_items`.

```
> set_item:hat
{"status": "ok", "item": "hat", "enabled": true}

> set_item:hat
{"status": "ok", "item": "hat", "enabled": false}
```

### `get_presets`

Lists the model's saved transform preset names.

```
> get_presets
{"status": "ok", "presets": ["Preset 1","CloseUp"]}
```

If no model is loaded, it returns `{"status": "error", "message": "no model loaded"}`

### `apply_preset:<name>`

Applies a transform preset by name, including position, scale, rotation, and horizontal mirroring.

```
> apply_preset:CloseUp
{"status": "ok", "preset": "CloseUp"}

> apply_preset:nope
{"status": "error", "message": "preset not found: nope"}
```

### `get_flip`

Returns the current horizontal flip state of the model

```
> get_flip
{"status": "ok", "flip": false}
```

### `set_flip`

Controls the **horizontal flip** of the model (mirroring the model)

```
> set_flip
{"status": "ok", "flip": true}

> set_flip
{"status": "ok", "flip": false}
```
- Items attached to the model will also be mirrored

### `set_position:<axis>:<value>`

Sets the model's position **one axis at a time**. Use `x` for horizontal movement and `y` for vertical movement. Positive values move right on `x` and up on `y`.

```
> set_position:x:0.5
{"status": "ok", "axis": "x", "position": {"x": 0.5, "y": 0.0}}

> set_position:y:-0.3
{"status": "ok", "axis": "y", "position": {"x": 0.5, "y": -0.3}}

> set_position:z:0.5
{"status": "error", "message": "invalid position argument: z:0.5"}

> set_position:x:abc
{"status": "error", "message": "invalid position argument: x:abc"}
```

### `set_rotation:<angle>`

Sets the **model's rotation in degrees**. Use a period as the decimal separator.

```
> set_rotation:45
{"status": "ok", "rotation": 45}

> set_rotation:-12.5
{"status": "ok", "rotation": -12.5}

> set_rotation:abc
{"status": "error", "message": "invalid rotation value: abc"}
```

### `set_size:<value>`

Sets the model's **scale**. Use `1` for the original size and `1.5` for 150%.

```
> set_size:1.5
{"status": "ok", "size": 1.5}

> set_size:0
{"status": "ok", "size": 0}

> set_size:abc
{"status": "error", "message": "invalid size value: abc"}
```

### Boolean values

- `set_emotion:<name>[:<boolean>]` toggles the emotion when the value is omitted. Use `true` to activate it and `false` to deactivate it if active.
- `set_item:<name>[:<boolean>]` toggles visibility when the value is omitted. Use `true` to show the item and `false` to hide it.
- `set_flip[:<boolean>]` toggles horizontal mirroring when the value is omitted. Use `true` to mirror the model and `false` to restore its original orientation.

### Relative adjustments and interpolation

Append `:add` or `:subtract` after the value to adjust position, rotation, or scale relative to its current value. Omit these suffixes to set an absolute value.

To animate the change, append `:interpolate[:<duration>[:<transition>[:<easing>]]]` after the value or after `add` or `subtract`. The defaults are `0.3` seconds, `expo` transition, and `in_out` easing. Use a duration of `0` to apply the change immediately. The response reports the target value as soon as the command is accepted.

- Available transitions include `linear`, `sine`, `quint`, `quart`, `quad`, `expo`, `elastic`, `cubic`, `circ`, `bounce`, `back`, and `spring`.
- Accepted easing values are `in`, `out`, `in_out`, and `out_in`.

```text
set_position:x:0.1:add
set_rotation:15:subtract:interpolate:0.5:sine:out
set_size:1:interpolate
```

## Streamer.bot
In Streamer.bot, open **Servers/Clients -> Custom WebSocket Clients** and add a client for YAPS.
![streamerBot_connection](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_connection.png?raw=true)

In the **Endpoint** field, paste the URL shown in YAPS. The default is `ws://127.0.0.1:19167`. Connect the client.
![streamerBot_client_config](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_client_config.png?raw=true)

Add an **Execute C# Code** sub-action and send one command to the YAPS client. The second argument to `WebsocketSend` is the client index, starting at `0`. Set it to the position of the YAPS client in the list.

```csharp
public class CPHInline
{
    public bool Execute()
    {
        CPH.WebsocketSend("set_emotion:happy:true", 0);
        return true;
    }
}
```
![streamerBot_websocket_index](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_websocket_index.png?raw=true)
