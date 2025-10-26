## Event Packet Structure
```json
{
  "ext": {"timetrack": 1761480438594},
  "data": {
    "gameid": "4810301",
    "id": 2,
    "type": "message", 
    "content": "JSON_STRING",
    "cid": "452901403"
  },
  "channel": "/service/player"
}
```

## Question Types

### Multiple Select Quiz
```json
{
  "gameBlockIndex": 4,
  "totalGameBlockCount": 11,
  "type": "multiple_select_quiz",
  "timeRemaining": 44996,
  "timeAvailable": 45000,
  "numberOfAnswersAllowed": 1,
  "numberOfChoices": 6
}
```

### True/False Question
```json
{
  "gameBlockIndex": 6,
  "totalGameBlockCount": 11,
  "layout": "TRUE_FALSE",
  "type": "quiz", 
  "timeRemaining": 29997,
  "timeAvailable": 30000,
  "numberOfAnswersAllowed": 1,
  "numberOfChoices": 2
}
```

### Regular Quiz
```json
{
  "gameBlockIndex": 1,
  "totalGameBlockCount": 11,
  "type": "quiz",
  "timeRemaining": 19998,
  "timeAvailable": 20000,
  "numberOfAnswersAllowed": 1,
  "numberOfChoices": 4
}
```

### Content Slide
```json
{
  "gameBlockIndex": 2,
  "totalGameBlockCount": 11,
  "type": "content",
  "timeRemaining": 14999,
  "timeAvailable": 15000
}
```

## Special Events

### Game Start
```json
{
  "type": "startQuiz",
  "quizName": "Science Quiz",
  "numberOfQuestions": 10
}
```

### Leaderboard Update
```json
{
  "type": "leaderboard",
  "leaderboard": [
    {"name": "Player1", "score": 1000},
    {"name": "Player2", "score": 800}
  ]
}
```

### Game Over
```json
{
  "type": "gameOver"
}
```

## Event Handling Code
```python
async def handle_player_packet(packet):
    data = packet['data']
    content = json.loads(data['content'])
    
    event_type = content.get('type')
    
    if event_type == 'multiple_select_quiz':
        print(f"Multiple select question: {content['gameBlockIndex']}")
        
    elif event_type == 'quiz':
        if content.get('layout') == 'TRUE_FALSE':
            print(f"True/False question: {content['gameBlockIndex']}")
        else:
            print(f"Regular question: {content['gameBlockIndex']}")
            
    elif event_type == 'startQuiz':
        print("Game started!")
```

## Field Descriptions
| Field | Description |
|-------|-------------|
| `gameBlockIndex` | Current question number (0-based) |
| `totalGameBlockCount` | Total questions in game |
| `timeRemaining` | Milliseconds left to answer |
| `timeAvailable` | Total time for question in ms |
| `numberOfChoices` | Number of answer options |