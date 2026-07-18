# Bedtime_Tales_API_Specification_v1

# Bedtime Tales - API Specification v1

## REST Endpoints

### POST /auth/guest

Create guest session.

### POST /auth/signup

Register account and migrate guest data.

### POST /auth/login

Authenticate existing user.

### GET /profile

Fetch profile, moons, children.

### POST /children

Create/update child profile.

### POST /stories/generate

Input: type,name,age,gender(optional),description(optional). Returns story, cover image URL, narration URL, moon balance.

### POST /stories/regenerate

Consumes another Moon and creates a new story.

### GET /stories/favorites

List saved stories.

### POST /stories/favorite

Save/remove favorite.

### GET /moons/balance

Current Moon balance.

### POST /moons/purchase

Start IAP flow.

### POST /subscriptions/status

Subscription details.

### POST /notifications/register

Register device token.

### GET /config

Remote app configuration.

## Response Standards

Standard JSON responses. Error codes: 400 validation, 401 auth, 403 forbidden, 404 not found, 429 rate limit, 500 server error.

## Authentication

Guest token for anonymous users. JWT after login. Guest data migrated on signup/login.

## Analytics Events

story_generated, narration_started, favorite_added, moon_spent, moon_purchased, signup_completed, subscription_started.
