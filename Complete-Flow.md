End-to-end implementation examples showing the complete Kahoot protocol flow.

## Basic Bot Implementation

```python
import asyncio
import httpx
import websockets
import json
import time
import random
from KahootConnect.crypto.session_token import decrypt_session_token

class SimpleKahootBot:
    def __init__(self):
        self.websocket = None
        self.client_id = None
        self.game_pin = None
        
    async def join_game(self, game_pin, nickname):
        """Complete flow from session to game join"""
        self.game_pin = game_pin
        
        try:
            # 1. Get session
            session_token, challenge = await self.get_session(game_pin)
            
            # 2. Decrypt token
            decrypted_token = decrypt_session_token(session_token, challenge)
            
            # 3. Connect WebSocket
            await self.connect_websocket(game_pin, decrypted_token)
            
            # 4. Perform handshake
            await self.handshake()
            
            # 5. Login to game
            await self.login(nickname)
            
            # 6. Start game loop
            await self.game_loop()
            
        except Exception as e:
            print(f"Error: {e}")
        finally:
            if self.websocket:
                await self.websocket.close()
    
    async def get_session(self, game_pin):
        """Step 1: Get session token and challenge"""
        url = f"https://kahoot.it/reserve/session/{game_pin}/?{int(time.time() * 1000)}"
        
        async with httpx.AsyncClient() as client:
            response = await client.get(url)
            response.raise_for_status()
            
            session_token = response.headers['x-kahoot-session-token']
            challenge = response.json()['challenge']
            
            return session_token, challenge
    
    async def connect_websocket(self, game_pin, decrypted_token):
        """Step 2: Connect to WebSocket"""
        ws_url = f"wss://kahoot.it/cometd/{game_pin}/{decrypted_token}"
        self.websocket = await websockets.connect(ws_url)
    
    async def handshake(self):
        """Step 3: Perform WebSocket handshake"""
        # Send handshake
        handshake = [{
            "id": "1",
            "channel": "/meta/handshake",
            "version": "1.0",
            "supportedConnectionTypes": ["websocket"],
            "ext": {"ack": True}
        }]
        
        await self.websocket.send(json.dumps(handshake))
        
        # Get handshake response
        response = await self.websocket.recv()
        handshake_data = json.loads(response)[0]
        self.client_id = handshake_data['clientId']
        
        # Send connect
        connect = [{
            "id": "2",
            "channel": "/meta/connect", 
            "clientId": self.client_id,
            "connectionType": "websocket",
            "ext": {"ack": 0}
        }]
        
        await self.websocket.send(json.dumps(connect))
        await self.websocket.recv()  # Connect response
    
    async def login(self, nickname):
        """Step 4: Login to game"""
        login_data = {
            "type": "login",
            "gameid": self.game_pin,
            "host": "kahoot.it", 
            "name": nickname,
            "content": json.dumps({
                "device": {
                    "userAgent": "Mozilla/5.0...",
                    "screen": {"width": 1920, "height": 1080}
                }
            })
        }
        
        # Send login request
        login_packet = [{
            "id": "3",
            "channel": "/service/controller",
            "data": login_data,
            "clientId": self.client_id,
            "ext": {}
        }]
        
        await self.websocket.send(json.dumps(login_packet))
        
        # Continue with login sequence...
        # (ACK 1, usingNamerator, ACK 2, points)
        
        print(f"✅ Joined game as {nickname}")
    
    async def game_loop(self):
        """Step 5: Main game event loop"""
        print("🎮 Waiting for game to start...")
        
        while True:
            try:
                message = await self.websocket.recv()
                packets = json.loads(message)
                
                for packet in packets:
                    await self.handle_packet(packet)
                    
            except websockets.ConnectionClosed:
                print("🔌 Connection closed")
                break
            except Exception as e:
                print(f"❌ Error in game loop: {e}")
                break
    
    async def handle_packet(self, packet):
        """Handle incoming packets"""
        channel = packet.get('channel')
        
        if channel == '/service/player':
            await self.handle_player_packet(packet)
        elif channel == '/meta/connect':
            # Heartbeat acknowledgment
            pass
    
    async def handle_player_packet(self, packet):
        """Handle game events from player channel"""
        data = packet.get('data', {})
        content_str = data.get('content', '{}')
        
        try:
            content = json.loads(content_str)
            event_type = content.get('type')
            
            if event_type == 'multiple_select_quiz':
                await self.handle_multiple_select(content)
            elif event_type == 'quiz':
                if content.get('layout') == 'TRUE_FALSE':
                    await self.handle_true_false(content)
                else:
                    await self.handle_regular_quiz(content)
            elif event_type == 'startQuiz':
                print("🎉 Game started!")
                
        except json.JSONDecodeError:
            print(f"❌ Failed to parse: {content_str}")
    
    async def handle_multiple_select(self, content):
        """Handle multiple select question"""
        print(f"🔢 Multiple select question {content['gameBlockIndex'] + 1}")
        
        # Choose random answers
        num_choices = content['numberOfChoices']
        num_answers = random.randint(1, min(3, num_choices))
        choices = sorted(random.sample(range(num_choices), num_answers))
        
        # Answer after delay
        await asyncio.sleep(random.uniform(1.0, 3.0))
        await self.send_multiple_select_answer(choices, content['gameBlockIndex'])
        
        print(f"✅ Answered with choices: {[c+1 for c in choices]}")
    
    async def handle_regular_quiz(self, content):
        """Handle regular quiz question"""
        print(f"❓ Question {content['gameBlockIndex'] + 1}")
        
        choice = random.randint(0, content['numberOfChoices'] - 1)
        await asyncio.sleep(random.uniform(1.0, 3.0))
        await self.send_single_answer(choice, content['gameBlockIndex'])
        
        print(f"✅ Answered with choice: {choice + 1}")
    
    async def handle_true_false(self, content):
        """Handle true/false question"""
        print(f"🔘 True/False question {content['gameBlockIndex'] + 1}")
        
        choice = random.randint(0, 1)  # 0=True, 1=False
        await asyncio.sleep(random.uniform(1.0, 3.0))
        await self.send_single_answer(choice, content['gameBlockIndex'])
        
        answer_text = "True" if choice == 0 else "False"
        print(f"✅ Answered: {answer_text}")
    
    async def send_single_answer(self, choice, question_index):
        """Send single choice answer"""
        answer_data = {
            "choice": choice,
            "questionIndex": question_index
        }
        
        answer_packet = [{
            "id": str(random.randint(8, 100)),
            "channel": "/service/controller",
            "data": {
                "gameid": self.game_pin,
                "type": "message",
                "host": "kahoot.it", 
                "id": 45,
                "content": json.dumps(answer_data)
            },
            "clientId": self.client_id,
            "ext": {}
        }]
        
        await self.websocket.send(json.dumps(answer_packet))
    
    async def send_multiple_select_answer(self, choices, question_index):
        """Send multiple select answer"""
        answer_data = {
            "type": "multiple_select_quiz",
            "choice": choices,
            "questionIndex": question_index
        }
        
        answer_packet = [{
            "id": str(random.randint(8, 100)),
            "channel": "/service/controller", 
            "data": {
                "gameid": self.game_pin,
                "type": "message",
                "host": "kahoot.it",
                "id": 6,
                "content": json.dumps(answer_data)
            },
            "clientId": self.client_id,
            "ext": {}
        }]
        
        await self.websocket.send(json.dumps(answer_packet))

# Usage
async def main():
    bot = SimpleKahootBot()
    await bot.join_game("4810301", "MyBot")

if __name__ == "__main__":
    asyncio.run(main())
```

## Advanced Features

### Event-Driven Architecture
```python
class EventDrivenBot(SimpleKahootBot):
    def __init__(self):
        super().__init__()
        self.event_handlers = {}
    
    def on_question(self, handler):
        """Register question event handler"""
        self.event_handlers['question'] = handler
    
    async def handle_regular_quiz(self, content):
        if 'question' in self.event_handlers:
            await self.event_handlers['question'](content)
        else:
            await super().handle_regular_quiz(content)

# Usage with custom handler
async def smart_answer(content):
    # Implement smart answering logic
    correct_answer = analyze_question(content)
    await bot.send_single_answer(correct_answer, content['gameBlockIndex'])

bot = EventDrivenBot()
bot.on_question(smart_answer)
```

### Multiple Bots
```python
async def run_multiple_bots(game_pin, count=5):
    bots = []
    for i in range(count):
        bot = SimpleKahootBot()
        nickname = f"Bot{i+1}"
        bots.append(bot.join_game(game_pin, nickname))
    
    await asyncio.gather(*bots)
```