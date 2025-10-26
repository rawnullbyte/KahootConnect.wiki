## HTTP Endpoint
```http
GET https://kahoot.it/reserve/session/{GAME_PIN}/?{TIMESTAMP}
```

## Request Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| `GAME_PIN` | string | 6-7 digit game code |
| `TIMESTAMP` | integer | Current Unix timestamp in milliseconds |

## Response Headers
| Header | Description |
|--------|-------------|
| `x-kahoot-session-token` | Base64 encoded encrypted token |
| `x-kahoot-gameserver` | Game server URL (usually play.kahoot.it) |
| `x-kahoot-live-game-id` | Live game identifier |

## Response Body
The response contains a JavaScript challenge used for token decryption:

```json
{
  "challenge": "var offset = ... function decode(e){...}",
  "someOtherData": "..."
}
```

## Example Code
```python
import httpx
import time

def get_session_info(game_pin):
    """Get session token and challenge from Kahoot"""
    url = f"https://kahoot.it/reserve/session/{game_pin}/?{int(time.time() * 1000)}"
    response = httpx.get(url)
    
    if response.status_code != 200:
        raise Exception(f"Failed to get session: {response.status_code}")
    
    session_token = response.headers['x-kahoot-session-token']
    challenge = response.json()['challenge']
    
    return session_token, challenge
```