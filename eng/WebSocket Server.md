YAPS features a WebSocket server that allows other programs such as [Streamer.Bot](https://streamer.bot/) or devices on the same network to trigger actions inside the application, by default, it runs on port 19190.
Here is the list of functions you can use:

In the WebSocket section of the settings, you will find a list of commands specific to your model.
![websocket_callable](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/websocket_callable.png?raw=true)

## Commands

### `get_emotions`

Lists the model's emotions

```
> get_emotions
{"status": "ok", "emotions": ["happy", "anger", "sad"]}
```

### `set_emotion:<name>`

Activates or deactivates an emotion functions as a **toggle** by default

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

Activates or deactivates an item's visibility the name must match the one in the scene

```
> set_item:hat
{"status": "ok", "item": "hat", "enabled": true}

> set_item:hat
{"status": "ok", "item": "hat", "enabled": false}
```

### `get_presets`

Lists the names of the model's saved positions

```
> get_presets
{"status": "ok", "presets": ["Preset 1","CloseUp"]}
```

If no model is loaded, it returns `{"status": "error", "message": "no model loaded"}`

### `apply_preset:<name>`

Applies the postion preset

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

Sets the model's position, **one axis at a time**. `axis` can be `x` or `y`, and `value` is a decimal number (in a range: `-1` to `1`).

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

Sets the **model's rotation in degrees** (the value must be between `360` and `-360`).

```
> set_rotation:45
{"status": "ok", "rotation": 45}

> set_rotation:-12.5
{"status": "ok", "rotation": -12.5}

> set_rotation:abc
{"status": "error", "message": "invalid rotation value: abc"}
```

### `set_size:<value>`

Sets the **zoom/scale** of the model.

```
> set_size:1.5
{"status": "ok", "size": 1.5}

> set_size:0
{"status": "ok", "size": 0}

> set_size:abc
{"status": "error", "message": "invalid size value: abc"}
```

### Optional values

The setters `set_emotion`, `set_item`, and `set_flip` accept an **optional boolean value** after the argument, separated by a colon (`:`)

```
set_emotion:happy:true
set_item:hat:false
set_flip:on
```

## Streamer Bot
To connect with Streamer.Bot, you need to add YAPS to the connection. To do this, go to `Server/Clients -> Custom WebSocket Clients` then right click on the empty space and click the add button.
![streamerBot_connection](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_connection.png?raw=true)

In the Endpoint field, enter the URL shown in the YAPS settings. The default is `ws://127.0.0.1:19190`
![streamerBot_client_config](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_client_config.png?raw=true)

Now, to activate something within YAPS, you need to use an `Execute C# Code` sub-action and, inside the `Execute` function, the code should look like this:
```c#
using System; 

public class CPHInline
{
    public bool Execute()
    {

        CPH.WebsocketSend("set_emotion:happy");
		// Or use this variation if you have other WebSocket clients registered with StreamerBot. The value starts at 0.
		CPH.WebsocketSend("set_emotion:happy", 0);

        return true;
    }
}
```
![streamerBot_websocket_index](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_websocket_index.png?raw=true)

