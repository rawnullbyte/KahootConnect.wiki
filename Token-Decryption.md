Kahoot uses a custom XOR-based encryption scheme that must be decrypted before connecting to games.

## Overview

The encryption process involves:
1. **JavaScript Challenge** - Contains decryption parameters
2. **XOR Key Generation** - Creates key from message and offset
3. **Base64 Decoding** - Decodes the encrypted token
4. **XOR Decryption** - Applies XOR with generated key

## The Challenge System

Kahoot sends JavaScript code in the session response:

```javascript
var offset = ((98*87)*73*(90+86*7));
function decode(e){
  var t=offset;
  var o="";
  var r="V10tWQX5hk9F6MYjKlHH3qrwPGXksizp...";
  for(var n=0;n<e.length;n++){
    var a=e.charCodeAt(n);
    var i=r.charCodeAt(n%r.length);
    var s=a^i;
    o+=String.fromCharCode(s)
  }
  return o
}
decode.call(this,'ENCRYPTED_TOKEN');
```

## Step-by-Step Decryption

### Step 1: Extract the Message
```python
import re

def get_message(challenge):
    """
    Extract the message string from the JavaScript challenge.
    The message is found between decode.call(this,' and ')
    """
    # Clean the challenge string first
    clean_challenge = challenge.replace(' ', '').replace('    ', '').replace(' ', '')
    
    match = re.search(r"decode\.call\(this,'(.*?)'", clean_challenge)
    if match:
        message = match.group(1)
        print(f"✅ Found message: {message[:30]}... (length: {len(message)})")
        return message
    raise ValueError("❌ Message not found in challenge")
```

### Step 2: Extract and Calculate Offset
```python
def get_offset(challenge):
    """
    Extract the offset calculation and evaluate it.
    The offset is typically a complex arithmetic expression.
    """
    # Clean the challenge string
    clean_challenge = challenge.replace(' ', '').replace('    ', '').replace(' ', '')
    
    # Find offset calculation
    match = re.search(r'offset\s*=\s*(.*?);', clean_challenge)
    if match:
        offset_expr = match.group(1)
        print(f"✅ Found offset expression: {offset_expr}")
        
        try:
            offset = eval(offset_expr)
            print(f"✅ Calculated offset: {offset}")
            return offset
        except Exception as e:
            raise ValueError(f"❌ Failed to evaluate offset expression: {e}")
    
    raise ValueError("❌ Offset calculation not found")
```

### Step 3: Generate XOR Key
```python
def generate_key(message, offset):
    """
    Generate the XOR key using Kahoot's algorithm.
    Each character is transformed using: (ord(char) * position + offset) % 77 + 48
    """
    key = ""
    for position, char in enumerate(message):
        # Kahoot's key generation formula
        key_char_code = (ord(char) * position + offset) % 77 + 48
        key_char = chr(key_char_code)
        key += key_char
        
        # Debug first few characters
        if position < 3:
            print(f"🔑 Key char {position}: '{char}'({ord(char)}) → {key_char_code} → '{key_char}'")
    
    print(f"✅ Generated key (length: {len(key)})")
    return key
```

### Step 4: Decrypt the Token
```python
import base64

def xor_decrypt(encrypted_token, key):
    """
    Perform XOR decryption of the base64 encoded token.
    """
    print(f"🔐 Encrypted token length: {len(encrypted_token)}")
    
    # Step 1: Decode base64
    try:
        decoded_token = base64.b64decode(encrypted_token).decode('utf-8')
        print(f"✅ Base64 decoded (length: {len(decoded_token)})")
    except Exception as e:
        raise ValueError(f"❌ Failed to decode base64 token: {e}")
    
    # Step 2: XOR decrypt
    result = ""
    for i in range(len(decoded_token)):
        char_code = ord(decoded_token[i])
        key_code = ord(key[i % len(key)])
        decrypted_code = char_code ^ key_code
        result += chr(decrypted_code)
        
        # Debug first few operations
        if i < 3:
            print(f"🔀 XOR step {i}: '{decoded_token[i]}'({char_code}) ^ '{key[i % len(key)]}'({key_code}) = {decrypted_code} → '{chr(decrypted_code)}'")
    
    print(f"✅ Decryption complete. Result: {result}")
    return result
```

## Complete Decryption Function
```python
def decrypt_session_token(encrypted_token, challenge):
    """
    Complete session token decryption process.
    
    Args:
        encrypted_token: Base64 encoded token from x-kahoot-session-token header
        challenge: JavaScript challenge code from response body
    
    Returns:
        Decrypted 96-character hexadecimal token
    """
    print("🚀 Starting session token decryption...")
    
    try:
        # Step 1: Extract components from challenge
        message = get_message(challenge)
        offset = get_offset(challenge)
        
        # Step 2: Generate XOR key
        key = generate_key(message, offset)
        
        # Step 3: Decrypt token
        decrypted_token = xor_decrypt(encrypted_token, key)
        
        print(f"🎉 Successfully decrypted token: {decrypted_token}")
        return decrypted_token
        
    except Exception as e:
        print(f"💥 Decryption failed: {e}")
        raise
```

## Common Offset Patterns

| Pattern | Example Result | Description |
|---------|----------------|-------------|
| `((84*33)*28)+28*61` | 79324 | Simple arithmetic |
| `(98*87)*73*(90+86*7)` | 430699416 | Complex multiplication |
| `((76*13)*19)+19*47` | 20615 | Mixed operations |
| `(45*89)*12+12*34` | 48348 | Typical pattern |

## Example Output

**Input (Encrypted Token):**
```
BgdhNw49D31BT2srQwxpBCoyYAZUCwNhdnYGWQ0EDQk9DEcCPUEIEnVrOHVeSndjfTIwd1tnBytWQkJhYT1SUwkJZkZYVl1NSQ11QUoPRgBwWkBaEgs+FgUERWUBfhdN
```

**Output (Decrypted Token):**
```
8a4c9a11330b463dda795501017c31f8af02b86f28b046909ae5146b92455fccd0902228168581785563d6cb690638a7
```

## Security Notes

- The encryption is meant for obfuscation, not strong security
- Challenge code changes periodically but follows the same pattern