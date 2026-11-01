O YAPS possui um servidor WebSocket para outros programas poderem interagir com o seu png, como o [Streamer.Bot](https://streamer.bot/), ou dispositivos na mesma rede, possam ativar coisas dentro do programa, por padrão, ele roda na porta 19190.
Essa e a lista de funções que pode usar:

| Comando        | Argumento         | Resposta                                       |
| -------------- | ----------------- | ---------------------------------------------- |
| `get_states`   | —                 | `["Silence","Talking","Talking/X"]`            |
| `set_state`    | caminho do estado | `{"status":"ok","state":"Talking/X"}` (toggle) |
| `get_emotions` | —                 | `{"status":"ok","emotions":[...]}`             |
| `set_emotion`  | nome da emoção    | `{"status":"ok","emotion":"x"}`                |
| `get_items`    | —                 | `[{"name","enabled"}]`                         |
| `set_item`     | nome do item      | `{"status":"ok","item","enabled"}` (toggle)    |
| `get_presets`  | —                 | `["Preset 1",...]`                             |
| `apply_preset` | nome do preset    | `{"status":"ok","preset"}`                     |
>[!NOTE]
>Os comandos de set também pode passar o estado especifico quer quer por exemplo
>`set_emotion:Happy:true` ou `set_item:head_pat:false` essa parâmetro extra e completamente opcional sem ele o comando vai ter o comportamento de toggle

Na parte de WebSocket nas configurações tem a lista com os comandos específicos do seu modelo.
![websocket_callable](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/websocket_callable.png?raw=true)

## Streamer Bot
Para conectar com o Streamer.Bot, você precisa adicionar o YAPS à conexão. Para fazer isso, na barra à direita, vá em `Server/Clients -> Custom WebSocket` Clients
![streamerBot_connection](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_connection.png?raw=true)

No Endpoint, coloque a URL que aparece nas configurações dentro do YAPS. A padrão é essa: `ws://127.0.0.1:19190`
![streamerBot_client_config](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_client_config.png?raw=true)

Agora, para ativar algo dentro do YAPS, você precisa usar uma sub-action `Execute C# Code` e, dentro da função `Execute`, o código vai ficar parecido com isso:
```c#
using System;  

public class CPHInline
{
    public bool Execute()
    {
        CPH.WebsocketSend("comando");
		// Ou use essa variação caso tenha outros clients WebSocket registrados no StreamerBot. O valor começa em 0
		CPH.WebsocketSend("comando", 0);

        return true;
    }
}
```
![streamerBot_websocket_index](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_websocket_index.png?raw=true)