# Storyboard schema

Use one JSON object per video:

```json
{
  "version": 1,
  "canvas": { "width": 1080, "height": 1920, "fps": 30 },
  "durationMs": 30000,
  "audioSrc": "audio/voiceover.wav",
  "theme": {
    "background": "#FFFFFF",
    "primaryText": "#171717",
    "secondaryText": "#6B7280",
    "accent": "#FFD84D"
  },
  "scenes": [
    {
      "sceneId": "s01",
      "startMs": 0,
      "endMs": 2000,
      "narrationText": "……",
      "headline": "……",
      "body": "……",
      "visualType": "keyword",
      "emphasis": ["……"],
      "motion": "fade"
    }
  ],
  "captions": [
    {
      "text": "……",
      "startMs": 0,
      "endMs": 1100,
      "timestampMs": 0,
      "confidence": 1
    }
  ]
}
```

Allowed `visualType` values: `keyword`, `comparison`, `process`, `number`, `diagram`, `conclusion`.

Allowed `motion` values: `fade`, `rise`, `draw`, `scale`, `highlight`.

Validation invariants:

- `0 <= startMs < endMs <= durationMs` for every scene and caption.
- Scenes are ordered and should not overlap unless the renderer explicitly supports layered scenes.
- Captions cover the spoken copy with no unexplained gaps longer than a natural pause.
- `headline` is concise enough to fit the measured safe width.
- Exact numbers and qualifiers in `narrationText` must survive into captions or supporting text.
