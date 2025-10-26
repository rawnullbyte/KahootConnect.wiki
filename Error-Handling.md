Common errors and their solutions when working with Kahoot protocol.

## HTTP Session Errors

### Game Not Found
**Error**: 404 Not Found  
**Cause**: Invalid game PIN or game hasn't started
**Solution**: Verify PIN and ensure game is active

```python
try:
    response = httpx.get(f"https://kahoot.it/reserve/session/{game_pin}/?...")
    if response.status_code == 404:
        print("Game not found - check PIN")
except httpx.HTTPError as e:
    print(f"HTTP error: {e}")
```

### Rate Limiting
**Error**: 429 Too Many Requests  
**Cause**: Too many rapid session requests
**Solution**: Add delays between requests

```python
import time
time.sleep(1)  # Wait 1 second between requests
```

## WebSocket Connection Errors

### Invalid Token
**Error**: WebSocket connection failed  
**Cause**: Malformed or expired decrypted token
**Solution**: Re-acquire session and decrypt token again

### Handshake Timeout
**Error**: No handshake response  
**Cause**: Network issues or server problems  
**Solution**: Retry connection with exponential backoff

```python
import asyncio

async def connect_with_retry(url, max_retries=3):
    for attempt in range(max_retries):
        try:
            return await websockets.connect(url)
        except websockets.ConnectionClosed:
            wait_time = 2 ** attempt  # Exponential backoff
            await asyncio.sleep(wait_time)
    raise Exception("Failed to connect after retries")
```

## Login Errors

### Duplicate Name
**Error**: `"description": "Duplicate name"`  
**Cause**: Nickname already taken in the game
**Solution**: Use unique nickname or add random suffix

```python
import random
nickname = f"MyBot{random.randint(1000, 9999)}"
```

### Game Full
**Error**: `"error": "GameFullError"`  
**Cause**: Maximum player limit reached
**Solution**: Wait for slot or use different game

## Game Event Errors

### Invalid Answer Format
**Error**: `"error": "INVALID_ANSWER"`  
**Cause**: Malformed answer packet
**Solution**: Verify answer format matches question type

```python
# For multiple select
if question_type == "multiple_select_quiz":
    answer_data = {"type": "multiple_select_quiz", "choice": [0, 2], "questionIndex": 4}
else:
    answer_data = {"choice": 2, "questionIndex": 4}
```

### Answer Too Late
**Error**: `"error": "TOO_LATE"`  
**Cause**: Answer submitted after time expired
**Solution**: Submit answers faster or track time remaining

```python
async def answer_question(event, websocket):
    # Answer with 5+ seconds remaining
    if event.timeRemaining > 5000:
        await send_answer(websocket, event)
    else:
        print("Not enough time to answer")
```

## Token Decryption Errors

### Message Not Found
**Error**: "Message not found in challenge"  
**Cause**: Challenge format changed
**Solution**: Update regex pattern or parsing logic

### Offset Calculation Failed
**Error**: "Offset calculation not found"  
**Cause**: JavaScript challenge structure changed
**Solution**: Debug challenge parsing and update offset extraction

## Debugging Tips

### Enable Detailed Logging
```python
import logging
logging.basicConfig(level=logging.DEBUG)

# For WebSocket debug
import websockets
websockets.enableTrace(True)
```

### Packet Inspection
```python
async def debug_packets(websocket):
    while True:
        try:
            message = await websocket.recv()
            print(f"Received: {message}")
        except Exception as e:
            print(f"Error: {e}")
            break
```

### Network Analysis
Use tools like:
- **Wireshark** for packet capture
- **Browser DevTools** for WebSocket inspection
- **Postman** for HTTP request testing

## Common Solutions

1. **Always use fresh sessions** - Don't reuse tokens
2. **Implement retry logic** for transient failures  
3. **Validate all inputs** before sending to server
4. **Monitor timeouts** and handle gracefully
5. **Keep protocol updated** - Kahoot may change endpoints

## Recovery Strategies

- **Session refresh**: Get new session on token errors
- **Connection restart**: Reconnect on WebSocket errors  
- **Nickname rotation**: Change nickname on duplicate errors
- **Timeout handling**: Implement request timeouts