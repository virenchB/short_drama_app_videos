# Wafadar Sautela Beta

## Drama Information
- **Total Episodes**: 30
- **Format**: Short Drama Series

## Episodes
This drama contains 30 episodes. All episode URLs are available in `episodes.json`.

## Usage
You can access episode URLs programmatically using the `episodes.json` file.

### Example (Python)
```python
import json

with open('episodes.json', 'r') as f:
    data = json.load(f)
    
# Get episode 1 URL
episode_1_url = data['episodes'][0]['url']
print(f"Episode 1: {episode_1_url}")
```

### Example (JavaScript)
```javascript
const data = require('./episodes.json');

// Get episode 1 URL
const episode1Url = data.episodes[0].url;
console.log(`Episode 1: ${episode1Url}`);
```
