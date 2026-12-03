# Ride-Sized Copilot

**Clear your GitHub backlog before your stop.**

Built for the Puneri Metro Hackathon (GDG Pune DevFest, Build with Gemini).

## Demo

▶️ [Watch the 60-second demo](WhatsApp%20Video%202026-12-03%20at%2019.23.35.mp4)

## The problem

Your metro ride is 38 minutes. You are standing, you have one free hand and no laptop. Your GitHub backlog is waiting, but much of it can't be handled comfortably on a phone, and it is hard to tell what fits into the ride.

## The solution

Ride-Sized Copilot is a voice-first assistant that turns your commute into a planned review session. It knows how long your ride is, picks the GitHub work that fits, reads it aloud and acts on your spoken answers.

## How it works

1. **It knows your ride.** Say "Give me updates. Going to Hinjewadi." and it works out the minutes left on the route (Shivajinagar → Pune University → Baner → Balewadi → Wakad Chowk → Hinjewadi).
2. **Pulls your GitHub backlog.** Pull requests, issues, unanswered comments and CI checks.
3. **Gemini scores every item.** Each gets a time estimate and a way to handle it: voice, tap or desk.
4. **Packed to fit the minutes left.** Items that suit the ride are queued along the route. Larger work is held for your desk.
5. **Read aloud, answered by voice.** Reply to a question, label an issue, approve a PR, or ask for a small fix that opens a draft PR. A comment is read back and sent only after you say "yes".
6. **Risky actions wait for a tap.** Voice can queue a merge but never run it. You tap to merge, pinned to a specific commit.
7. **Wrapped up before your stop.** A handoff summary shortly before arrival lists what was done, what was merged and what is waiting at your desk.

## Example ride (38 minutes)

| Item | Task | Time | Handled by |
|------|------|------|------------|
| PR #138 | Answer a question about the retry limit | 5 min | Voice |
| Issue #61 | Label a misaligned login button | 2 min | Voice |
| PR #142 | Review and approve a rate limit on `/login` | 8 min | Voice |
| Issue #57 | Fix a README typo (draft PR #146) | 6 min | Voice |
| PR #145 | Merge an approved PR | 3 min | Tap |
| PR #129 | Refactor the auth module (41 files) | 40 min | Held for desk |
| CI on `main` | 3 failing jobs | 15 min | Held for desk |

## Safety

- Spoken replies are read back and confirmed before they are sent.
- Merges always need a physical tap.
- The merge is pinned to the commit shown on screen.
- Work too large for the ride is not rushed; it is held for your desk.

## Tech stack

| Technology | Role |
|------------|------|
| Gemini | Scores and sizes backlog items |
| Cloud Run | Backend hosting |
| Firestore | Data storage |
| GitHub API | Pull requests, issues, checks and actions |
