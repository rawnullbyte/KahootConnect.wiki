# Login Process (`Login-Process.md`)

## Login Sequence Overview

The login process involves 5 sequential steps:

1. **Login Request** → Join game with nickname and device info
2. **Connect (ACK 1)** → Acknowledge login and wait for response  
3. **usingNamerator Message** → Set namerator preference to false
4. **Connect (ACK 2)** → Final connection setup
5. **Points Initialization** → Set initial score to 0

## Detailed Steps

### Step 1: Login Request
Send login packet to join the game with your nickname.

**Packet Structure:**
```json
[{
  "id": "3",
  "channel": "/service/controller",
  "data": {
    "type": "login",
    "gameid": "4810301",
    "host": "kahoot.it",
    "name": "PlayerName",
    "content": "{\"device\": {\"userAgent\": \"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36\", \"screen\": {\"width\": 1920, \"height\": 1080}}}"
  },
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {}
}]
```

**Fields Explained:**
- `id`: Sequential message ID ("3" after handshake)
- `type`: Always "login" for login requests
- `gameid`: The game PIN
- `name`: Player nickname (max ~15 characters)
- `content`: Device information in JSON string format

### Step 2: Connect with ACK 1
Send connect packet with acknowledgment 1 to receive login response.

**Packet Structure:**
```json
[{
  "id": "4",
  "channel": "/meta/connect",
  "connectionType": "websocket",
  "advice": {"timeout": 0},
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {
    "ack": 1,
    "timesync": {
      "tc": 1761479379832,
      "l": 0,
      "o": 0
    }
  }
}]
```

**Server Response (Login Success):**
```json
[{
  "ext": {"timetrack": 1761479379867},
  "data": {
    "type": "loginResponse",
    "cid": "452901403"
  },
  "channel": "/service/controller"
}]
```

**Server Response (Login Error):**
```json
[{
  "ext": {"timetrack": 1761479379867},
  "data": {
    "description": "Duplicate name",
    "type": "loginResponse", 
    "error": "USER_INPUT"
  },
  "channel": "/service/controller"
}]
```

### Step 3: usingNamerator Message
Set the namerator preference to false.

**Packet Structure:**
```json
[{
  "id": "5",
  "channel": "/service/controller",
  "data": {
    "gameid": "4810301",
    "type": "message",
    "host": "kahoot.it",
    "id": 16,
    "content": "{\"usingNamerator\": false}"
  },
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {}
}]
```

**Fields Explained:**
- `id`: 16 specifically for usingNamerator messages
- `content`: Must be valid JSON with `usingNamerator: false`

### Step 4: Connect with ACK 2
Final connection setup with acknowledgment 2.

**Packet Structure:**
```json
[{
  "id": "6",
  "channel": "/meta/connect",
  "connectionType": "websocket",
  "advice": {"timeout": 0},
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {
    "ack": 2,
    "timesync": {
      "tc": 1761479379872,
      "l": 0,
      "o": 0
    }
  }
}]
```

### Step 5: Points Initialization
Set initial player points to 0.

**Packet Structure:**
```json
[{
  "id": "7",
  "channel": "/service/controller",
  "data": {
    "gameid": "4810301",
    "type": "message",
    "host": "kahoot.it",
    "id": 61,
    "content": "{\"points\": 0}"
  },
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {}
}]
```

**Fields Explained:**
- `id`: 61 specifically for points initialization
- `content`: Must be valid JSON with `points: 0`

## Device Information Format

The `content` field in login contains device metadata:

```json
{
  "device": {
    "userAgent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36",
    "screen": {
      "width": 1920,
      "height": 1080
    }
  }
}
```

## Response Codes and Meanings

| Response | Meaning | Action |
|----------|---------|--------|
| `{"type": "loginResponse", "cid": "..."}` | Success | Continue with sequence |
| `{"error": "USER_INPUT", "description": "Duplicate name"}` | Name taken | Change nickname |
| `{"error": "GameFullError"}` | Game full | Wait or different game |
| `{"error": "NotFoundError"}` | Game not found | Check PIN |
| No response | Timeout | Retry connection |
