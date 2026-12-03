# 🚇 Ride-Sized Copilot

### Clear your GitHub backlog before your stop.

A voice-first assistant that fits your GitHub work into your metro ride.

Built for the **Puneri Metro Hackathon** (GDG Pune DevFest, Build with Gemini).

[![Watch the demo](video/preview.png)](video/Ride-Sized_Copilot_Demo.mp4)

| 🎬 [Demo video](video/Ride-Sized_Copilot_Demo.mp4) | 📊 [Pitch deck](pitch-deck/Ride-Sized_Copilot_Pitch_Deck.pdf) |
|:---:|:---:|

---

## 📌 Contents

- [The problem](#-the-problem)
- [The solution](#-the-solution)
- [How it works](#-how-it-works)
- [Example ride](#-example-ride)
- [Safety](#-safety)
- [Tech stack](#-tech-stack)
- [Repository layout](#-repository-layout)

---

## ❓ The problem

Your metro ride is **38 minutes**.

- 🧍 You are standing.
- ✋ You have one free hand.
- 💻 You have no laptop.

Your GitHub backlog is waiting, but it is hard to handle on a phone and hard to tell what fits into the ride.

---

## 💡 The solution

Say where you are going:

> 🎙️ *"Give me updates. Going to Hinjewadi."*

Ride-Sized Copilot then:

1. **Plans** the work that fits your ride.
2. **Reads** each item aloud.
3. **Acts** on your spoken answers.
4. **Asks for a tap** before anything risky.

---

## ⚙️ How it works

**Route:** Shivajinagar → Pune University → Baner → Balewadi → Wakad Chowk → Hinjewadi

| Step | What happens |
|:---:|---|
| **1. Knows your ride** | Works out the minutes left to your destination. |
| **2. Pulls your backlog** | Collects pull requests, issues, comments and CI checks. |
| **3. Scores every item** | Gemini estimates the time and picks voice, tap or desk. |
| **4. Packs the ride** | Queues what fits and holds the rest for your desk. |
| **5. Talks it through** | Reads items aloud. You reply, label, approve or ask for a fix. |
| **6. Guards risky actions** | Voice can queue a merge, but only a tap can run it. |
| **7. Wraps up** | Gives a handoff summary before your stop. |

---

## 🗺️ Example ride

*Sample data from the demo.*

### ✅ Done on the train

| Item | Task | Time | How |
|---|---|:---:|:---:|
| PR #138 | Answer a question about the retry limit | 5 min | 🎙️ Voice |
| Issue #61 | Label a misaligned login button | 2 min | 🎙️ Voice |
| PR #142 | Review and approve a rate limit on `/login` | 8 min | 🎙️ Voice |
| Issue #57 | Fix a README typo (draft PR #146) | 6 min | 🎙️ Voice |
| PR #145 | Merge an approved PR | 3 min | 👆 Tap |

### 🖥️ Held for your desk

| Item | Task | Time |
|---|---|:---:|
| PR #129 | Refactor the auth module (41 files) | 40 min |
| CI on `main` | 3 failing jobs | 15 min |

---

## 🔒 Safety

- **Read-back first:** a spoken comment is repeated and sent only after you say "yes".
- **Tap to merge:** voice alone can never merge.
- **Pinned commit:** the merge applies to the exact commit shown on screen.
- **No rushing:** work too large for the ride waits for your desk.

---

## 🧰 Tech stack

| Technology | Role |
|---|---|
| **Gemini** | Scores and sizes backlog items |
| **Cloud Run** | Backend hosting |
| **Firestore** | Data storage |
| **GitHub API** | Pull requests, issues, checks and actions |

---

## 📁 Repository layout

```
Ride-Sized-Copilot/
├── README.md
├── pitch-deck/
│   └── Ride-Sized_Copilot_Pitch_Deck.pdf
└── video/
    ├── Ride-Sized_Copilot_Demo.mp4
    └── preview.png
```
