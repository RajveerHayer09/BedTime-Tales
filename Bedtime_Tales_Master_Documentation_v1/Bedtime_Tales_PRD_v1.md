# Bedtime Tales - Product Requirements Document (PRD)

## MVP Scope

Features:

- Story or Poem selection
- Child name
- Child age (3–10)
- Optional visual gender selection
- Optional 20–40 word description
- AI generates a unique story every time
- Story cover illustration
- AI narration
- Favorite stories
- Guest mode
- Login required only to save favorites
- Moon economy
- Child-safe moderation

## Story Rules

Length 1–3 minutes. Personalized with child's name. AI adds moral unless specified in description. Calm ending. Age-appropriate vocabulary.

## User Flow

Home → Choose Story/Poem → Enter details → Create Tonight's Story → Read/Listen → Favorite (login if needed).

## Moon Economy

Guests receive starter Moons. Signup bonus. Earn via streaks, referrals, rewarded ads. Buy Moon packs. Subscription grants monthly Moons.

## Future Roadmap

P2: Mid-story illustrations, premium narrator voices, sentence highlighting. P3: Ending illustrations, bedtime music, multilingual support.

## Non-functional Requirements

Fast generation, scalable backend, secure authentication, moderation, analytics, accessibility.

## Technology

Flutter app, FastAPI backend, PostgreSQL, object storage, LLM + image generation + TTS.
