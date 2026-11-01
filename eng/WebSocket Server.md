YAPS features a WebSocket server that allows other programs such as [Streamer.Bot](https://streamer.bot/) or devices on the same network to trigger actions inside the application, by default, it runs on port 19190.
Here is the list of functions you can use:

| Command        | Argument     | Answer                                         |
| -------------- | ------------ | ---------------------------------------------- |
| `get_states`   | —            | `["Silence","Talking","Talking/X"]`            |
| `set_state`    | state path   | `{"status":"ok","state":"Talking/X"}` (toggle) |
| `get_emotions` | —            | `{"status":"ok","emotions":[...]}`             |
| `set_emotion`  | emotion name | `{"status":"ok","emotion":"x"}`                |
| `get_items`    | —            | `[{"name","enabled"}]`                         |
| `set_item`     | item name    | `{"status":"ok","item","enabled"}` (toggle)    |
| `get_presets`  | —            | `["Preset 1",...]`                             |
| `apply_preset` | preset name  | `{"status":"ok","preset"}`                     |
>[!NOTE]
>The set commands can also accept a specific state for example, `set_emotion:Happy:true` or `set_item:head_pat:false`. This extra parameter is entirely optional; if omitted, the command will function as a toggle

In the WebSocket section of the settings, you will find a list of commands specific to your model.
![websocket_callable](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/websocket_callable.png?raw=true)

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

        CPH.WebsocketSend("command");
		// Or use this variation if you have other WebSocket clients registered with StreamerBot. The value starts at 0.
		CPH.WebsocketSend("command", 0);

        return true;
    }
}
```
![streamerBot_websocket_index](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_websocket_index.png?raw=true)