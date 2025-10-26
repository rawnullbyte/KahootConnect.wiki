## Sequence Overview
1. **Client Handshake** → Establish connection
2. **Server Response** → Get clientId  
3. **Client Connect** → Start heartbeat cycle
4. **Server ACK** → Connection confirmed

## Step 1: Client Handshake
```json
[{
  "id": "1",
  "version": "1.0",
  "minimumVersion": "1.0",
  "channel": "/meta/handshake",
  "supportedConnectionTypes": ["websocket"],
  "advice": {
    "timeout": 60000,
    "interval": 0
  },
  "ext": {
    "ack": true,
    "timesync": {
      "tc": 1761479379758,
      "l": 0,
      "o": 0
    }
  }
}]
```

## Step 2: Server Handshake Response
```json
[{
  "ext": {
    "timesync": {
      "p": 1,
      "a": -35,
      "tc": 1761479379758,
      "ts": 1761479379793
    },
    "ack": true
  },
  "minimumVersion": "1.0",
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "supportedConnectionTypes": ["websocket", "long-polling", "callback-polling"],
  "advice": {
    "interval": 0,
    "timeout": 30000,
    "reconnect": "retry"
  },
  "channel": "/meta/handshake",
  "id": "1",
  "version": "1.0",
  "successful": true
}]
```

## Step 3: Client Connect (ACK 0)
```json
[{
  "id": "2",
  "channel": "/meta/connect",
  "connectionType": "websocket",
  "advice": {"timeout": 0},
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {
    "ack": 0,
    "timesync": {
      "tc": 1761479379795,
      "l": 0,
      "o": 0
    }
  }
}]
```

## Step 4: Server Connect Response
```json
[{
  "ext": {
    "timesync": {
      "p": 1,
      "a": -34,
      "tc": 1761479379795,
      "ts": 1761479379829
    },
    "ack": 1
  },
  "advice": {
    "interval": 0,
    "timeout": 30000,
    "reconnect": "retry"
  },
  "channel": "/meta/connect",
  "id": "2",
  "successful": true
}]
```

## Timesync Field Explanation
| Field | Description |
|-------|-------------|
| `tc` | Client timestamp (milliseconds) |
| `ts` | Server timestamp (milliseconds) |
| `l` | Network latency |
| `o` | Clock offset |
| `a` | Adjustment value |
| `p` | Packet counter |

## Implementation Code
```python
async def perform_handshake(websocket):
    # Step 1: Send handshake
    handshake = [{
        "id": "1",
        "channel": "/meta/handshake",
        "version": "1.0",
        "supportedConnectionTypes": ["websocket"],
        "ext": {"ack": True}
    }]
    
    await websocket.send(json.dumps(handshake))
    
    # Step 2: Receive handshake response
    response = await websocket.recv()
    handshake_data = json.loads(response)[0]
    client_id = handshake_data['clientId']
    
    # Step 3: Send connect
    connect = [{
        "id": "2", 
        "channel": "/meta/connect",
        "clientId": client_id,
        "connectionType": "websocket",
        "ext": {"ack": 0}
    }]
    
    await websocket.send(json.dumps(connect))
    
    # Step 4: Receive connect confirmation
    await websocket.recv()
    
    return client_id
```

## Error Conditions
- **Handshake timeout**: No response within 60 seconds
- **Invalid clientId**: Malformed or expired clientId
- **Protocol version mismatch**: Unsupported Bayeux version
