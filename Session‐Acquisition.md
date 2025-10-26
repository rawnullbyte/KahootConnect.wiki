# Session Acquisition

This page covers how to obtain an initial game session from Kahoot servers.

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

## Common Issues
- **Game not found**: Invalid PIN or game hasn't started
- **Rate limiting**: Too many rapid requests
- **Network errors**: Check internet connection

## Next Steps
After getting the session token, proceed to [Token Decryption](Token-Decryption) to decrypt it for WebSocket connection.
```

## Token Decryption (`Token-Decryption.md`)

```markdown
# Token Decryption

Kahoot uses a custom XOR-based encryption that must be decrypted before connecting to the game.

## The Challenge System

Kahoot sends JavaScript code that contains:
- An **offset** calculation
- A **message** string  
- A **decode function** using XOR

## Step 1: Extract Components

### Get the Message
```python
import re

def get_message(challenge):
    """Extract the message string from challenge"""
    match = re.search(r"decode\.call\(this,'(.*?)'", challenge)
    if match:
        return match.group(1)
    raise ValueError("Message not found in challenge")
```

### Get the Offset
```python
def get_offset(challenge):
    """Extract and calculate the offset"""
    # Clean invisible characters
    clean_challenge = challenge.replace(' ', '').replace('    ', '').replace(' ', '')
    
    match = re.search(r'offset\s*=\s*(.*?);', clean_challenge)
    if match:
        offset_expr = match.group(1)
        return eval(offset_expr)
    raise ValueError("Offset calculation not found")
```

## Step 2: Generate XOR Key
```python
def generate_key(message, offset):
    """Generate the XOR key using Kahoot's algorithm"""
    key = ""
    for position, char in enumerate(message):
        key_char = chr((ord(char) * position + offset) % 77 + 48)
        key += key_char
    return key
```

## Step 3: Decrypt Token
```python
import base64

def decrypt_token(encrypted_token, key):
    """Decrypt the token using XOR"""
    decoded_token = base64.b64decode(encrypted_token).decode('utf-8')
    
    result = ""
    for i in range(len(decoded_token)):
        char_code = ord(decoded_token[i])
        key_code = ord(key[i % len(key)])
        result += chr(char_code ^ key_code)
    
    return result
```

## Complete Function
```python
def decrypt_session_token(encrypted_token, challenge):
    """Complete token decryption process"""
    message = get_message(challenge)
    offset = get_offset(challenge)
    key = generate_key(message, offset)
    return decrypt_token(encrypted_token, key)
```

## Common Offset Patterns
| Pattern | Example Result |
|---------|----------------|
| `((84*33)*28)+28*61` | 79324 |
| `(98*87)*73*(90+86*7)` | 430699416 |

## Output Format
Decrypted tokens are 96-character hexadecimal strings:
```
8a4c9a11330b463dda795501017c31f8af02b86f28b046909ae5146b92455fccd0902228168581785563d6cb690638a7
```
