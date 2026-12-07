# Vital Animations — Exercise & Gym Animation API

⭐ If this repo helps you, please consider starring it — it really helps!

> **Exercise and gym animations with structured JSON data, for developers building fitness apps and platforms.**

🚀 **Get the API:** [Exercises by Vital Animations](https://rapidapi.com/profilesleetcode/api/exercises-by-vital-animations)
🌐 **Website:** [vitalanimations.com](https://vitalanimations.com)

---

## 🎁 Try Our Exercise Animation API Free

**Build your fitness product with the best of Vital Animations.**

- ⚡ **Quick setup:** get your key and start testing right away
- 🎬 **Modern animations:** clear, smooth exercise demonstrations your users can follow
- 📋 **Ready-to-use data:** muscles, equipment, difficulty and step-by-step instructions
- 🔌 **Easy integration:** simple REST endpoints, JSON data and MP4 video
- 🛠️ **Built for developers:** fitness apps, websites, platforms and AI coaches

### 👉 [Try it now: Exercises by Vital Animations](https://rapidapi.com/profilesleetcode/api/exercises-by-vital-animations)

---

## Quick Start

1. Open [Exercises by Vital Animations](https://rapidapi.com/profilesleetcode/api/exercises-by-vital-animations).
2. Subscribe to a plan.
3. Test the endpoints in your browser.
4. Copy your API key and host, and call the API from your backend.

```
X-RapidAPI-Key: YOUR_API_KEY
X-RapidAPI-Host: YOUR_API_HOST
```

## Endpoints

| Method | Path | Returns |
|---|---|---|
| GET | `/exercises` | All exercises |
| GET | `/exercises/{id}` | One exercise |
| GET | `/animations/{id}?resolution=180` | The exercise animation (MP4) |
| GET | `/health` | API status |

Resolutions are `180`, `480` and `1080`, depending on your plan.

---

## Exercise Data

| Field | Type | Description |
|---|---|---|
| `exerciseId` | `string` | Unique exercise identifier |
| `name` | `string` | Exercise name |
| `bodyPart` | `string` | Primary body region |
| `equipment` | `string` | Required equipment |
| `target` | `string` | Primary target muscle |
| `secondaryMuscles` | `string[]` | Supporting muscles |
| `difficulty` | `string` | `beginner` / `intermediate` / `advanced` |
| `category` | `string` | Exercise category, such as `strength` |
| `description` | `string[]` | Description of the exercise |
| `instructions` | `string[]` | Step-by-step instructions |

### Example

```json
{
  "exerciseId": "0051",
  "name": "pec deck machine fly",
  "bodyPart": "chest",
  "equipment": "machine",
  "target": "chest",
  "secondaryMuscles": ["shoulders"],
  "difficulty": "beginner",
  "category": "strength",
  "description": [
    "The pec deck machine fly is a machine exercise targeting the chest."
  ],
  "instructions": [
    "Sit on the pec deck machine and adjust the seat so your arms are parallel to the floor.",
    "Place your forearms against the arm pads with elbows bent at 90 degrees.",
    "Press the pads together in front of your chest.",
    "Pause and squeeze your chest.",
    "Slowly return to the starting position and repeat."
  ]
}
```

---

## Use Cases

- 📱 Fitness mobile apps
- 🌐 Fitness platforms and workout builders
- 🤖 AI fitness coaches
- 👨‍🏫 Personal training platforms
- 📅 Workout planners
- 🏋️ Gym management software

---

## Frequently Asked Questions

**Q: Is there a free plan?**
Yes. You can get your API key and start testing with it.

**Q: How long does integration take?**
You can test the API right away and add it to your product within minutes.

**Q: What does the API return?**
Exercise data as JSON and animations as MP4.

**Q: Which resolutions are available?**
180px, 480px and 1080px, depending on your plan.

**Q: Can I use it in a commercial product?**
Yes, within your own products and services while your subscription is active.

---

## Usage Terms

All animations and exercise data are the property of Vital Animations and are licensed only for use within your own products and services, including apps, websites and fitness platforms, while your subscription is active.

**Reselling or redistributing them, in whole or in part, is strictly prohibited.**

---

*Keywords: exercise API, exercise API with free plan, gym exercise API, fitness API, workout API, exercise animations, gym animations, exercise database, fitness app development*
