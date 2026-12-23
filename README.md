<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/header-still.png">
    <img src="docs/header.gif" width="100%" alt="Pixel-art lecture hall. Red question marks pop up over students, a finger taps a big red Lost button on a phone, and the question marks turn into gold ticks.">
  </picture>
</p>

You zone out for a minute in lecture, and by the time you're back you have no idea what's going on. Lost and Found gives you a button for that. Tap it and you get a quick recap of what the professor just said.

We made this for UW AI Collective's Project Cycles. It's built with Next.js, TypeScript and the Claude API, with Postgres or SQLite for the data.

## How it works

The professor records the lecture in the app, and it gets transcribed while they talk. When you tap **Lost**, an AI tutor that's been following along catches you up, and you can keep asking it questions if you're still confused.

After class, the professor can see which parts lost the most people and what they were asking about, and can post a short explanation for those parts. They never see who tapped.

![The professor's view of a lecture, with peaks where students got lost and the questions they asked](docs/insights.png)

Students get a study plan based on where they got lost, plus a concept map of the lecture.

![Three phone screens: a study plan, a lecture's confusion chart, and a concept map](docs/student.png)

<sub>These are from our demo class, not real students.</sub>

## Privacy

Nobody would tap the button if the professor could see it was them, so professors only get counts and grouped questions. Your chats and study plan are only visible to you, and you can download or delete your chats. Lecture audio gets deleted at the end of the term.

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

You can run it without an AI key, but the tutor will just quote the professor instead of explaining anything.

## Everything else

The [full guide](docs/GUIDE.md) goes through [every screen](docs/GUIDE.md#whats-in-the-app), [setting up sign-in](docs/GUIDE.md#configuration), [testing on real phones](docs/GUIDE.md#using-real-phones), [deploying](docs/GUIDE.md#deploying-vercel) and [what we haven't built yet](docs/GUIDE.md#not-built-yet).

## Team

Shravya Maloo, [Samarth Appalabattula](https://github.com/samarth-ap) and [Daniel](https://github.com/danielZzhg)
