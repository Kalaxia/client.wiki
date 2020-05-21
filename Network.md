Network
=======

Network is an autoloaded module which you can access anywhere in the code.

Network serves two purposes at the moment : centralize necessary information to perform API calls, and managing the WebSocket events.

API calls
---------

If you want your node to perform an API call, add a ``HTTPRequest`` child to it. Then in your code, you can perform your call with the Network properties :

```gdscript
func ready():
    $HTTPRequest.connect("request_completed", self, "_on_request_completed")
    $HTTPRequest.request(Network.api_url + "/api/players/me/", [
        # Authorization header for server authentication
        "Authorization: Bearer " + Network.token
    ])

func _on_request_completed(err, response_code, headers, body):
    # Global autoloaded module for error handling
    if err:
        ErrorHandler.network_response_error(err)
    # Decode JSON data, don't forget ``.result``
    print(JSON.parse(body.get_string_from_utf8()).result)
```

WebSocket
---------

A websocket event is pushed by the server and notifies the client of any operation peformed by the server or another player which affects the game state.

#### Implement a new WS event

You just have to add a new signal in ``network.gd``. This signal must have the same name as the counterpart Rust Action enum.

For exemple, if the Rust action is "CombatEnded", you shall have the following signal :

```gdscript
signal CombatEnded(data)
```

where ``data`` is the JSON content of the WS event. You can name it as you want.

Then, you just have to connect the signal in the nodes which needs to be aware of the event :

```gdscript

func ready():
    Network.connect("CombatEnded", self, "_on_combat_ended")

func _on_combat_ended(data):
    print(data)
```