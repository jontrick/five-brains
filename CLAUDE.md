# 5 Brains — rules for every Claude session

Jon's personal check-in and voice-journal PWA, from his EPP 5Brains plan with David Munro.
Live at https://jontrick.github.io/five-brains/ (GitHub Pages from `main`). Repo: `jontrick/five-brains` (public).

More than one Claude works on this app: the phone chat (claude.ai) and a Claude Code lane on Jon's laptop.
Neither can see the other's conversation. **This repo is the only shared memory.** Everything another
session needs to know goes in `WORKLOG.md`, not in a chat.

## Start of every session (and after any break)
1. `git pull origin main` — the other lane may have pushed since you last looked.
2. Read `WORKLOG.md`: the "Now" block, "Open items", and the latest entries in "Changes".
3. Say what you found before proposing anything.

## Every change
- One change per commit. Small and testable.
- Bump the version in **both** places, to the same number:
  `var APP_VERSION = 'x.y.z';` in `index.html` and `fb-x.y.z` in `sw.js`. Jon checks the version at the bottom of Today.
- Test before pushing: serve the folder (`python3 -m http.server 8766`) and load it in a browser (Playwright is fine).
  Zero console errors, and exercise the thing you changed.
- Commit as `vX.Y.Z — what changed, in plain words`. Push: `git push origin main`. If it's rejected,
  `git pull --rebase origin main`, re-test, push again. Never force-push.
- **Then add one line to "Changes" in `WORKLOG.md`** (newest first): version, date, lane, what. Commit it with the change.

## App rules
- Single file: everything is in `index.html`. No build step.
- Never use `alert()`, `confirm()` or `prompt()` (iOS PWAs suppress them). Use the in-app `ask()` and `toast()`.
- Never lose what Jon typed: drafts autosave (`saveDrafts`), walks autosave (`saveWalk`), and the service-worker
  update reload waits while he's typing, talking, in a panel or on a walk (`_swBusy`). Keep it that way.
- A newer cloud copy of a day merges meals, walks and breathing (`mergeLogLists`); it never replaces them.
- Brisbane time (UTC+10, no daylight saving): use `todayKey()`, `bris()`, `hhmm()`.
- AI goes through the Phoenix proxy `https://phoenix-coach.jon-d87.workers.dev`. Models: `AI_DEFAULT` / `AI_MODELS`.
- Supabase is Phoenix's project `mxtowhccuqarszcwpbkq`. Schema changes: write the SQL in `supabase/`, Jon runs it in the
  SQL Editor. Never change the schema yourself.

## Privacy
- The repo is public. **Never commit Jon's personal data**: journal text, reviews, reports, screenshots, health data.
  `reference/` is gitignored for local-only material.
- This is a personal project. No VMC customer information goes in it.
- Never store keys, passwords or tokens in any file.

## Phoenix
The Phoenix app (`jontrick/phoenix-sc`) has its own rules and its own chats. Only touch it when Jon says so,
and then follow its `CLAUDE.md` (three gates, version bump, push-notice).
