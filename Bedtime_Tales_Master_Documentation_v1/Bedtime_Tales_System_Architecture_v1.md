# Bedtime Tales - System Architecture v1

## Architecture Overview

```text
Flutter App (Android/iOS)
        │ HTTPS REST
        ▼
FastAPI Backend
        ├── Authentication
        ├── Story Service
        ├── Moon Service
        ├── Favorites Service
        ├── Notification Service
        └── Admin APIs
        │
        ▼
AI Layer
        ├── LLM (Story/Poem)
        ├── Image Generation (Cover)
        ├── TTS Narration
        └── Moderation
        │
        ▼
PostgreSQL + Redis + Object Storage
```

## Frontend

Flutter with Clean Architecture + BLoC. Feature modules: Auth, Home, Story, Player, Favorites, Profile, Payments.

## Backend

FastAPI. Stateless APIs. JWT auth. Background jobs for image generation and narration.

## Database

PostgreSQL for relational data. Redis for caching moons/profile/config. Object storage for images and audio.

## AI Strategy

Hybrid prompting. If optional description is empty, use structured prompt template. If description is present, generate fully personalized content. AI automatically inserts a moral when parent doesn't specify one.

## Scalability

CDN for media, async queues for long-running AI jobs, horizontal API scaling, monitoring, analytics.

## Security

HTTPS, JWT, rate limiting, moderation, encrypted secrets, audit logs, child-safe content filters.

## Future

Multilingual, premium voices, additional illustrations, open-source model routing.
