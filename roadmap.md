# Roadmap

How we plan to build Ride-Sized Copilot, and how we will use Gemini to solve the problem.

## The problem we are solving

A commuter has a fixed block of time, such as a 38-minute metro ride, but is standing, has one free hand and no laptop. We need to answer one question: **what GitHub work can safely be finished before the stop?**

## Our approach

We break the problem into four smaller ones.

| Problem | Our approach |
|---|---|
| How much time is there? | Take the destination by voice and work out the minutes left on the route. |
| What fits into that time? | Estimate each backlog item, then queue only what fits. |
| How can it be done with one hand? | Read items aloud and take answers by voice. |
| How do we prevent mistakes? | Read comments back, require a tap to merge and hold large work for the desk. |

## Gemini tools we plan to use

| Gemini tool | How we will use it | Problem it solves |
|---|---|---|
| **Google AI Studio** | Prototype prompts and build the first version of the app. | Gets a working loop quickly. |
| **Gemini Flash** | Read pull requests, issues and CI results, then summarise each in a few spoken sentences. | Long threads become quick to understand. |
| **Structured output** | Return a fixed JSON shape for each item: time estimate, risk and handling mode (voice, tap or desk). | Makes the results reliable enough to plan with. |
| **Function calling** | Turn a spoken request into a defined action, such as comment, label, approve, draft a fix or queue a merge. | Connects speech to the GitHub API in a controlled way. |
| **Gemini Live API** | Run the spoken conversation, including interruptions and follow-up questions. | Makes the app usable without typing. |

## How one ride will work

```
Voice request ("Going to Hinjewadi")
      |
Backend on Cloud Run  ->  GitHub API (pull requests, issues, checks)
      |
Gemini scores each item (structured output)
      |
Planner fits items into the minutes left  ->  Firestore saves the queue
      |
Gemini Live reads aloud and listens
      |
Function call  ->  safety check  ->  GitHub action
      |
Handoff summary before your stop
```

Gemini estimates and interprets. Our own code does the time packing and enforces the safety rules.

## Safety rules

| Action | What is required |
|---|---|
| Listen or summarise | Nothing extra |
| Comment | Read-back and a spoken "yes" |
| Merge | A physical tap, pinned to the commit shown on screen |
| Large refactor or failing CI | Held for the desk |

There will be no merge function that voice alone can run.

## Build phases

| Phase | Goal | Done when |
|:---:|---|---|
| 1. Fetch | Read the GitHub backlog | Real pull requests, issues and checks appear. |
| 2. Plan | Score items with Gemini and pack the ride | The queue fits the available minutes. |
| 3. Speak | Add the voice conversation | An item is read aloud and a reply is understood. |
| 4. Act | Add GitHub actions and safety checks | Comment, label, approve and tap-to-merge work. |
| 5. Ship | Deploy on Cloud Run and rehearse | The full ride works on a phone. |

## If something breaks

| Risk | Fallback |
|---|---|
| Noisy coach | Push-to-talk and on-screen buttons |
| Patchy internet | Cache the ride plan before boarding |
| GitHub data issue during the demo | Switch to a sample repository |
| Live voice is unavailable | Show the summary as text with tap controls |

## Later ideas

- Learn from actual completion times to improve estimates.
- Support more routes and other kinds of commute.
- Add Hindi and Marathi voice interaction.
