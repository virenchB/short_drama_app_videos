# Short Drama Video URLs Repository

This repository contains organized video URLs for various short drama series.

## 📺 Available Dramas

| Drama Name | Total Episodes | Link |
|------------|----------------|------|
| AI Billionaire | 73 | [View](./dramas/ai-billionaire) |
| Adopted Son | 48 | [View](./dramas/adopted-son) |
| Bete ki Ghar Wapsi | 15 | [View](./dramas/bete-ki-ghar-wapsi) |
| Billionair Mechanic | 88 | [View](./dramas/billionair-mechanic) |
| Billionair Pilot | 45 | [View](./dramas/billionair-pilot) |
| Crorepati Baap | 38 | [View](./dramas/crorepati-baap) |
| Crorepati Singer | 43 | [View](./dramas/crorepati-singer) |
| Crorepati Waris | 49 | [View](./dramas/crorepati-waris) |
| Dare to Angry Me | 63 | [View](./dramas/dare-to-angry-me) |
| Gao Wala Crorepati | 48 | [View](./dramas/gao-wala-crorepati) |
| Lapata Sister | 41 | [View](./dramas/lapata-sister) |
| Offended AI Genius | 49 | [View](./dramas/offended-ai-genius) |
| Offended Engineer | 77 | [View](./dramas/offended-engineer) |
| Raees Arms Dealer | 43 | [View](./dramas/raees-arms-dealer) |
| Raees Doctor | 45 | [View](./dramas/raees-doctor) |
| Tu Raja Mai Sikandar | 81 | [View](./dramas/tu-raja-mai-sikandar) |
| Unknown Shaadi | 80 | [View](./dramas/unknown-shaadi) |
| Wafadar Sautela Beta | 30 | [View](./dramas/wafadar-sautela-beta) |

## 📁 Repository Structure

```
dramas/
├── [drama-name]/
│   ├── episodes.json    # Episode URLs in JSON format
│   └── README.md        # Drama-specific information
```

## 🚀 Usage

### Accessing Episode URLs

Each drama folder contains an `episodes.json` file with the following structure:

```json
{
  "drama_name": "Drama Name",
  "total_episodes": 50,
  "episodes": [
    {
      "episode_number": 1,
      "url": "https://example.com/episode1.mp4"
    },
    ...
  ]
}
```

### Example Code

#### Python
```python
import json
import requests

# Load drama data
with open('dramas/billionair-pilot/episodes.json', 'r') as f:
    drama = json.load(f)

# Access specific episode
episode_5 = drama['episodes'][4]  # Episode 5 (0-indexed)
print(f"Episode {episode_5['episode_number']}: {episode_5['url']}")
```

#### JavaScript/Node.js
```javascript
const fs = require('fs');

// Load drama data
const drama = JSON.parse(
  fs.readFileSync('dramas/billionair-pilot/episodes.json', 'utf8')
);

// Access specific episode
const episode5 = drama.episodes[4];  // Episode 5 (0-indexed)
console.log(`Episode ${episode5.episode_number}: ${episode5.url}`);
```

#### Dart/Flutter
```dart
import 'dart:convert';
import 'package:flutter/services.dart';

Future<Map<String, dynamic>> loadDrama(String dramaFolder) async {
  final jsonString = await rootBundle.loadString(
    'assets/dramas/$dramaFolder/episodes.json'
  );
  return json.decode(jsonString);
}

// Usage
final drama = await loadDrama('billionair-pilot');
final episode5 = drama['episodes'][4];
print('Episode ${episode5['episode_number']}: ${episode5['url']}');
```

## 📝 Contributing

If you want to add more dramas or update existing URLs:

1. Fork this repository
2. Add your drama folder under `dramas/`
3. Follow the JSON structure shown above
4. Create a pull request

## ⚠️ Note

- All URLs are hosted on external platforms (Dropbox, Firebase Storage)
- URL availability depends on the hosting service
- Please respect copyright and usage terms

## 📄 License

This repository only contains URL links to publicly available content.
