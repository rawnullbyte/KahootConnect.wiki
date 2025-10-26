Kahoot uses WebSocket with Bayeux protocol for real-time game communication.

## Connection URL
```
wss://kahoot.it/cometd/{GAME_PIN}/{DECRYPTED_TOKEN}
```

## Bayeux Protocol Channels

### Meta Channels (Connection Management)
| Channel | Purpose |
|---------|---------|
| `/meta/handshake` | Initial connection handshake |
| `/meta/connect` | Heartbeats and connection maintenance |
| `/meta/subscribe` | Channel subscriptions |
| `/meta/unsubscribe` | Channel unsubscriptions |

### Service Channels (Game Events)
| Channel | Purpose |
|---------|---------|
| `/service/controller` | Game control messages |
| `/service/player` | Player events and questions |
| `/service/status` | Game status updates |

## Base Packet Format
All messages are JSON arrays containing packet objects:

```json
[
  {
    "id": "1",
    "channel": "/meta/handshake",
    "data": {},
    "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
    "ext": {}
  }
]
```

## Client ID Format
- 30-character strings
- Pattern: `flxxxxxxxxxxxxxxxxxxxxxxxxxx`
- Base62 encoded (a-z, A-Z, 0-9)
- Assigned during handshake

## Connection Sequence
1. **Handshake** - Get clientId and establish connection
2. **Connect** - Start heartbeat cycle  
3. **Service Communication** - Send/receive game messages
4. **Heartbeats** - Maintain connection every 10 seconds

## Timeouts & Intervals
| Action | Timeout |
|--------|---------|
| Handshake | 60 seconds |
| Heartbeat | 10 seconds |
| Connection | 30 seconds |

## Example Connection
```python
import websockets
import json

async def connect_to_game(game_pin, decrypted_token):
    ws_url = f"wss://kahoot.it/cometd/{game_pin}/{decrypted_token}"
    
    async with websockets.connect(ws_url) as websocket:
        # Send handshake
        handshake = [{
            "id": "1",
            "channel": "/meta/handshake",
            "version": "1.0",
            "supportedConnectionTypes": ["websocket"]
        }]
        
        await websocket.send(json.dumps(handshake))
        response = await websocket.recv()
        
        return websocket
```