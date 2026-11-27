O servidor WebSocket do YAPS permite que programas no mesmo computador, como o Streamer.bot, controlem o modelo carregado. O servidor vem desativado por padrão.

1. No YAPS, abra **Configurações -> Servidor WebSocket** e ligue **Ativar Servidor**.
2. Copie a URL exibida. O endereço padrão é `ws://127.0.0.1:19167`. Se mudar a porta com o servidor em execução, reconecte o cliente à nova URL.
3. Expanda **Ações Disponíveis** para ver os comandos do modelo carregado.

![websocket_callable](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/websocket_callable.png?raw=true)

## Formato das mensagens

Envie por mensagem, como `get_emotions` ou `set_item:hat:true`. Os comandos reconhecidos retornam JSON em UTF-8 para todos os clientes conectados. O campo `status` é `ok` ou `error`. Comandos desconhecidos geram um aviso no log e são descartados.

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

Ativa ou desativa a visibilidade do acessório. Use o nome exato retornado por `get_items`.

```
> set_item:hat
{"status": "ok", "item": "hat", "enabled": true}

> set_item:hat
{"status": "ok", "item": "hat", "enabled": false}
```

### `get_presets`

Lista os nomes dos presets de transformação do modelo.

```
> get_presets
{"status": "ok", "presets": ["Preset 1","CloseUp"]}
```

Sem modelo carregado retorna `{"status": "error", "message": "no model loaded"}`

### `apply_preset:<nome>`

Aplica um preset de transformação pelo nome, incluindo posição, escala, rotação e espelhamento.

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

Define a posição do modelo em **um eixo por vez**. Use `x` para mover na horizontal e `y` para mover na vertical. Valores positivos movem para a direita em `x` e para cima em `y`.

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

Define a **rotação do modelo em graus**. Use ponto como separador decimal.

```
> set_rotation:45
{"status": "ok", "rotation": 45}

> set_rotation:-12.5
{"status": "ok", "rotation": -12.5}

> set_rotation:abc
{"status": "error", "message": "invalid rotation value: abc"}
```

### `set_size:<valor>`

Define a **escala** do modelo. Use `1` para o tamanho original e `1.5` para 150%.

```
> set_size:1.5
{"status": "ok", "size": 1.5}

> set_size:0
{"status": "ok", "size": 0}

> set_size:abc
{"status": "error", "message": "invalid size value: abc"}
```

### Valores booleanos

- `set_emotion:<nome>[:<booleano>]` alterna a emoção quando o valor é omitido. Use `true` para ativar e `false` para desativar se ela estiver ativa.
- `set_item:<nome>[:<booleano>]` alterna a visibilidade quando o valor é omitido. Use `true` para mostrar e `false` para ocultar.
- `set_flip[:<booleano>]` alterna o espelhamento quando o valor é omitido. Use `true` para espelhar e `false` para voltar à orientação original.

### Ajustes relativos e interpolação

Acrescente `:add` ou `:subtract` após o valor para ajustar a posição, a rotação ou a escala em relação ao valor atual. Sem esses sufixos, o valor é absoluto.

Para animar a mudança, acrescente `:interpolate[:<duração>[:<transição>[:<easing>]]]` após o valor ou após `add` ou `subtract`. Os padrões são `0.3` segundo, transição `expo` e easing `in_out`. Use duração `0` para aplicar a mudança imediatamente. A resposta informa o valor de destino assim que o comando é aceito.

- Transições disponíveis incluem `linear`, `sine`, `quint`, `quart`, `quad`, `expo`, `elastic`, `cubic`, `circ`, `bounce`, `back` e `spring`.
- Valores de easing aceitos são `in`, `out`, `in_out` e `out_in`.

```text
set_position:x:0.1:add
set_rotation:15:subtract:interpolate:0.5:sine:out
set_size:1:interpolate
```

## Streamer.bot
No Streamer.bot, abra **Servers/Clients -> Custom WebSocket Clients** e adicione um cliente para o YAPS.
![streamerBot_connection](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_connection.png?raw=true)

No campo **Endpoint**, cole a URL exibida no YAPS. A URL padrão é `ws://127.0.0.1:19167`. Conecte o cliente.
![streamerBot_client_config](https://github.com/CoffeeSanVT/YAPS/blob/main/docs/streamerBot_client_config.png?raw=true)

Adicione uma subação **Execute C# Code** e envie um comando para o cliente do YAPS. O segundo argumento de `WebsocketSend` é o índice do cliente, começando em `0`. Ajuste esse índice conforme a posição do YAPS na lista.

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
