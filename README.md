<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/header-still.png">
    <img src="docs/header.gif" width="100%" alt="Pixel-art lecture hall. Red question marks pop up over students, a finger taps a big red Lost button on a phone, and the question marks turn into gold ticks.">
  </picture>
</p>

**Lose the thread in a lecture? Tap once and get back on track in under a minute.**

`Next.js` `React` `TypeScript` `Postgres / SQLite` `Claude API`

Built for UW AI Collective's Project Cycles.

## How it goes

1. **The professor records the lecture in the app.** It is transcribed as they speak.
2. **A student gets lost and taps the red button.** An AI tutor that has followed the lecture up to that second replies with a short recap. They can keep asking if that isn't enough.
3. **Every tap lands on one shared timeline.** After class, the professor sees where people got lost and what they asked, without names, and publishes a short clarification for each spot.
4. **Students get a study plan from their own lost moments,** plus a concept map of the lecture.

## For students

![Three phone screens: a study plan, a lecture's confusion chart, and a concept map](docs/student.png)

## For professors

![The professor's view of a lecture, with peaks where students got lost and the questions they asked](docs/insights.png)

<sub>Screens show the seeded demo class, not real students.</sub>

## Privacy

- Professors see counts and grouped questions, never who tapped Lost or who asked what.
- Tutor chats and study plans are visible only to the student, who can download or delete their chats.
- Lecture audio is deleted on the class's end-of-term date.

## Quick start

Needs **Node 22.13+** (uses the built-in `node:sqlite`, so nothing native to compile).

```bash
npm install
cp .env.example .env.local      # optional: add ANTHROPIC_API_KEY (or GROQ_API_KEY) for the AI tutor
npm run seed                    # demo: CSE 143 with 12 lectures, ~96 students
npm run dev                     # http://localhost:3000
```

Sign in with **Use my email**. Locally, the 6-digit code is shown on screen (no email is sent). Deployed sites use Google sign-in.

| Account | Opens |
|---|---|
| `prof@uw.edu` | Professor web app (`/teach`) |
| `student@uw.edu` | Student app (`/app`). Best viewed at phone width, or on a phone. |

To try a **live lecture** without a microphone, run `npm run simulate` in a second terminal: it starts a lecture in CSE 143 twenty minutes in, replays the transcript in real time and has classmates tap Lost around the hotspots. Join it as the student, tap Lost, and open `/teach/live/CODE` as the professor. Ctrl+C ends it and runs the after-lecture analysis.

| Command | What it does |
|---|---|
| `npm run dev` | Dev server |
| `npm test` | Unit tests (hotspots, tutor format, study plan, quizzes, captions, auth) |
| `npm run seed` | Resets the local SQLite database and loads the demo |
| `npm run simulate` | A live demo lecture (`-- --at 5` to start 5 minutes in) |
| `npm run typecheck` / `npm run lint` | Checks |

Without an AI key the app still runs, but the tutor quotes what the professor just said instead of explaining it.

## More detail

The **[full guide](docs/GUIDE.md)** covers [every screen](docs/GUIDE.md#whats-in-the-app), [how it works](docs/GUIDE.md#how-it-works), [configuration and sign-in keys](docs/GUIDE.md#configuration), [testing on real phones](docs/GUIDE.md#using-real-phones), [deploying to Vercel](docs/GUIDE.md#deploying-vercel) and [what isn't built yet](docs/GUIDE.md#not-built-yet).

## Team

Shravya Maloo, [Samarth Appalabattula](https://github.com/samarth-ap) and [Daniel](https://github.com/danielZzhg).
