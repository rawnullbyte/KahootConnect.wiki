### Single Answer (Quiz/TrueFalse)
```json
[{
  "id": "8",
  "channel": "/service/controller",
  "data": {
    "gameid": "4810301",
    "type": "message",
    "host": "kahoot.it",
    "id": 45,
    "content": "{\"choice\": 2, \"questionIndex\": 4}"
  },
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {}
}]
```

### Multiple Select Answer
```json
[{
  "id": "8",
  "channel": "/service/controller",
  "data": {
    "gameid": "4810301",
    "type": "message",
    "host": "kahoot.it",
    "id": 6,
    "content": "{\"type\": \"multiple_select_quiz\", \"choice\": [0, 2], \"questionIndex\": 4}"
  },
  "clientId": "flvzz5qggsxzvsnlq1u152pg17fdkz",
  "ext": {}
}]
```

## Message IDs
| ID | Purpose |
|----|---------|
| 16 | `usingNamerator` false (login) |
| 45 | Regular answer submission |
| 61 | Points initialization |
| 6  | Multiple select answer |

## Answer Parameters

### Single Choice Questions
- `choice`: Integer from 0 to (numberOfChoices - 1)
- `questionIndex`: Current question index (0-based)

**Examples:**
- Choice 1: `{"choice": 0, "questionIndex": 4}`
- Choice 3: `{"choice": 2, "questionIndex": 4}`

### Multiple Select Questions
- `choice`: Array of integers (e.g., [0, 2, 4])
- `type`: Always "multiple_select_quiz"
- `questionIndex`: Current question index (0-based)

**Examples:**
- Choices 1 and 3: `{"type": "multiple_select_quiz", "choice": [0, 2], "questionIndex": 4}`
- Choices 2, 4, 5: `{"type": "multiple_select_quiz", "choice": [1, 3, 4], "questionIndex": 4}`

## True/False Mapping
For TRUE_FALSE questions:
- `0` = True
- `1` = False

## Implementation Code

### Single Answer Function
```python
async def send_single_answer(websocket, packet_builder, choice, question_index):
    answer_data = {
        "choice": choice,
        "questionIndex": question_index
    }
    
    answer_packet = packet_builder.message(45, answer_data)
    await websocket.send([answer_packet])
```

### Multiple Select Answer Function
```python
async def send_multiple_select_answer(websocket, packet_builder, choices, question_index):
    answer_data = {
        "type": "multiple_select_quiz",
        "choice": choices,
        "questionIndex": question_index
    }
    
    answer_packet = packet_builder.message(6, answer_data)
    await websocket.send([answer_packet])
```

## Timing Considerations

- **Answer Delay**: Wait 1-3 seconds before answering to appear human
- **Time Limits**: Questions typically have 10-30 second timeouts
- **Validation**: Server validates answer format and timing

## Error Responses
If answer submission fails, you may receive:
- `{"error": "TOO_LATE"}` - Answer submitted after time expired
- `{"error": "INVALID_ANSWER"}` - Invalid choice format
- `{"error": "GAME_OVER"}` - Game has ended

## Complete Answer Handler
```python
async def handle_question(event, websocket, packet_builder):
    if event.type == 'multiple_select_quiz':
        # Choose 1-3 random answers
        num_answers = random.randint(1, min(3, event.numberOfChoices))
        choices = random.sample(range(event.numberOfChoices), num_answers)
        await send_multiple_select_answer(websocket, packet_builder, choices, event.gameBlockIndex)
        
    else:
        # Single choice answer
        choice = random.randint(0, event.numberOfChoices - 1)
        await send_single_answer(websocket, packet_builder, choice, event.gameBlockIndex)
```
