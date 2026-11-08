O YAPS possui um servidor WebSocket para outros programas poderem interagir com o seu png, como o [Streamer.Bot](https://streamer.bot/), ou dispositivos na mesma rede, possam ativar coisas dentro do programa, por padrão, ele roda na porta 19190.
Essa e a lista de funções que pode usar:

Na parte de WebSocket nas configurações tem a lista com os comandos específicos do seu modelo.
![websocket_callable](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/websocket_callable.png?raw=true)

## Comandos

### `get_emotions`

Lista as emoções do modelo

```
> get_emotions
{"status": "ok", "emotions": ["happy", "anger", "sad"]}
```

### `set_emotion:<nome>`

Ativa ou desativa uma emoção, funciona como **toggle** por padrão

```
> set_emotion:happy
{"status": "ok", "emotion": "happy"}

> set_emotion:happy
{"status": "ok", "emotion": ""}

> set_emotion:nope
{"status": "error", "message": "emotion not found: nope (unknown emotion: nope)"}
```

### `get_items`

Lista os acessórios do modelo e se estão visíveis

```
> get_items
{"status": "ok", "items": [{"name": "hat", "enabled": false}, {"name": "glasses", "enabled": true}]}
```

### `set_item:<nome>`

Ativa ou desativa a visibilidade do item, o nome do item precisa ser igual ao da cena

```
> set_item:hat
{"status": "ok", "item": "hat", "enabled": true}

> set_item:hat
{"status": "ok", "item": "hat", "enabled": false}
```

### `get_presets`

Lista os nomes das posições salvas do modelo

```
> get_presets
{"status": "ok", "presets": ["Preset 1","CloseUp"]}
```

Sem modelo carregado retorna `{"status": "error", "message": "no model loaded"}`

### `apply_preset:<nome>`

Aplica a posição salva

```
> apply_preset:CloseUp
{"status": "ok", "preset": "CloseUp"}

> apply_preset:nope
{"status": "error", "message": "preset not found: nope"}
```

### `get_flip`

Retorna o flip horizontal atual do modelo

```
> get_flip
{"status": "ok", "flip": false}
```

### `set_flip`

Controla o **flip horizontal** do modelo (espelhamento do modelo)

```
> set_flip
{"status": "ok", "flip": true}  

> set_flip
{"status": "ok", "flip": false}
```
- Itens fixados ao modelo acompanham o espelhamento.

### `set_position:<eixo>:<valor>`

Define a posição do modelo em **um eixo por vez**. `eixo` é `x` ou `y`, `valor` é um número decimal (deve ser um valor de `1` a `-1`).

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

### `set_rotation:<ângulo>`

Define a **rotação do modelo em graus** (deve ser um valor de `360` a `-360`)

```
> set_rotation:45
{"status": "ok", "rotation": 45}

> set_rotation:-12.5
{"status": "ok", "rotation": -12.5}

> set_rotation:abc
{"status": "error", "message": "invalid rotation value: abc"}
```

### `set_size:<valor>`

Define o **zoom/escala** do modelo

```
> set_size:1.5
{"status": "ok", "size": 1.5}

> set_size:0
{"status": "ok", "size": 0}

> set_size:abc
{"status": "error", "message": "invalid size value: abc"}
```

### Valores opcionais

Os setters `set_emotion`, `set_item` e `set_flip` aceitam um **valor booleano opcional** após o argumento, separado por `:`:

```
set_emotion:happy:true
set_item:hat:false
set_flip:on
```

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
        CPH.WebsocketSend("set_emotion:happy");
		// Ou use essa variação caso tenha outros clients WebSocket registrados no StreamerBot. O valor começa em 0
		CPH.WebsocketSend("set_emotion:happy", 0);

        return true;
    }
}
```
![streamerBot_websocket_index](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_websocket_index.png?raw=true)

