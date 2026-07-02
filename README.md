# Ninja Boy AI

Lightweight Android AI assistant (floating overlay) — starter scaffold for Version 1.0.

Features to implement:
- Floating overlay widget (draggable, snap to edges, always-on-top)
- Expandable floating panel (speech-to-text, read screen, ask AI, settings)
- Speech-to-text
- Read screen via AccessibilityService or MediaProjection + OCR
- AI provider abstraction (OpenAI / Google Gemini / OpenRouter)

This repository scaffold includes a minimal Compose Activity, an OverlayService skeleton, and instructions to start.

Next steps:
- Implement provider layer and secure key storage
- Build settings UI and provider connectors
- Implement AccessibilityService / MediaProjection for read screen
- Add robust permissions handling and tests

