# Contributing

Thanks for helping improve Rubric Gym.

## Ground rules
- Keep the product name exactly: **Rubric Gym**.
- Never commit real API keys or personal data. Use `.env.example` for variable names only.
- Do not describe a feature as live unless it works. Update the README honest notes when something changes.
- Scoring is a practice aid. Do not present it as a live AI grader or as an accredited assessment.
- Photos must keep their author, licence and source credits.

## Local setup

```bash
npm install
npm run dev
```

## Adding practice content
- Text drill generators live in `src/gen.js` and `src/gen2.js`. Each task returns a prompt, a better and a weaker response, evidence keywords and an explanation.
- Academy sessions live in `src/paths.js` (guided path) and `src/courses.js` (quick courses).
- Every new task type needs a clear explanation of why one response is better, because that powers the model answer and walk-through.

## Before you open a pull request
1. Run `npm run build` and fix any errors.
2. Test a text drill, a media drill, the Academy and the install prompt on a phone-sized screen.
3. Check that nothing in `api/` exposes a key or prints environment values.
4. Add a line to `CHANGELOG.md`.

## Branches and commits
- Work on a branch, open a pull request, and keep changes small and reviewable.
- Do not force-push to `main`.
- Use clear commit messages, for example `feat(academy): add summarisation session`.

Maintained by MrJayVirtual (Joshua Ikpendu), JayVirtual | MRJAYVIRTUAL Technologies.
