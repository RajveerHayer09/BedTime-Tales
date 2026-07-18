# Database Design

## Collections/Tables
| Table | Purpose |
|---|---|
| users | Registered users |
| guest_sessions | Guest accounts |
| child_profiles | Name, age, optional gender |
| stories | Generated stories/poems |
| story_media | Cover images, future illustrations, audio |
| favorites | Saved stories |
| moon_wallet | Current balance |
| moon_transactions | Credits/debits |
| subscriptions | Active plans |
| devices | Push tokens |
| notifications | Scheduled notifications |
| prompt_versions | Prompt version history |
| generation_logs | AI generation metadata |

## Notes
- UUID primary keys
- Soft delete for users/stories
- created_at & updated_at on every table
- Separate media table for future expansion
