# Couples App Product Spec

## Vision
Create a secure, shared space where couples can learn about each other, grow together, and manage life as a team. Each user has their own account, but couples share a joint workspace with optional privacy controls for personal entries.

## Primary Users
- Couples in committed relationships who want structured ways to connect and grow.
- Couples managing shared responsibilities (projects, goals, finances, household tasks).

## Core Value
- Build intimacy through regular, guided interactions.
- Reduce friction in managing shared tasks and goals.
- Create a living memory together (journals, milestones, photos).

## Key Principles
- **Shared by default, private by choice**: clear privacy controls for entries.
- **Playful and positive**: use games and prompts to spark connection.
- **Low effort, high reward**: quick daily interactions and smart reminders.
- **Respectful and safe**: consent-first interactions and gentle nudges.

## Core Features

### 1) Accounts & Couple Linking
- Individual accounts with email/password and social login.
- Secure couple linking (invite code or link with consent).
- Couple dashboard shared between two accounts.
- Optional separation mode if the relationship ends.

### 2) Shared Spaces
- **Couple Home** with quick actions and streaks.
- **Shared Journal** (co-authored entries, tags, moods).
- **Private Journal** (only visible to the author).
- **Milestones** (anniversaries, special dates, photos).

### 3) Connection Games & Prompts
- Daily or weekly prompts (“What’s one thing I can do this week to help you?”).
- Quizzes and mini-games (love language, memory games, preference matchups).
- “Two truths and a dream” for future planning.
- Streaks and shared achievements.

### 4) Projects & Goals
- Shared goals with checklists.
- Mini-project boards (planning a trip, budgeting, home improvements).
- Progress tracking with gentle reminders.

### 5) Communication & Emotional Check-ins
- Mood check-ins with optional sharing.
- “How are we doing?” lightweight surveys.
- Non-violent communication prompts (“I feel… I need…”).

### 6) Reminders & Rituals
- Daily connection rituals (evening reflection, gratitude).
- Smart reminders based on inactivity.
- Opt-in nudges to avoid over-notifications.

## MVP Scope
- Account creation + couple linking.
- Shared journal with tagging and moods.
- Daily prompt engine.
- Basic project checklist.
- Weekly relationship check-in.

## Non-Goals (for MVP)
- Video chat or real-time messaging.
- Financial transactions.
- Public social feed.

## Data Model (High Level)
- **User**: id, name, email, auth, preferences.
- **Couple**: id, members[2], created_at, status.
- **JournalEntry**: id, couple_id, author_id, visibility, content, tags, mood, created_at.
- **Prompt**: id, category, text, frequency.
- **CheckIn**: id, couple_id, author_id, score, notes.
- **Project**: id, couple_id, title, description, status.
- **Task**: id, project_id, assignee_id, status, due_date.

## Privacy & Safety
- Default to shared entries, but allow private by choice.
- Clear audit trail of visibility changes.
- Optional data export and account separation.
- Sensitive content flagging and resources.

## Success Metrics
- Activation: couple linking rate within 7 days.
- Engagement: weekly active couples and journal entries per week.
- Retention: 4-week retention and prompt completion rate.

## Future Ideas
- Couples therapy exercises.
- AI-powered prompt personalization (opt-in).
- Shared calendar integrations.
- Voice notes and photo memories.
