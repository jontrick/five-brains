# 5 Brains — work log

Shared record between Claude sessions (phone chat and the laptop Claude Code lane). Read the top before starting.
Add one line to "Changes" after every push, newest first.

## Now (5 Dec 2026)
- Live version: **v1.22.6**.
- First system review done 5 Dec. Outcome: 5 required ticks (morning, pulse, walk, water, evening), breathing at the end
  of a walk, one-view Trends, evening "what was enough" + tank left, "Someone flagged me", reports on demand (not scored).
- Next: **Report for Dave** run around 14–15 Dec for the session on **16 Dec**. Next system review **Sat 6 Mar 2027**.

## Open items
- **Phoenix meal ticks don't reach 5 Brains.** `supabase/2026-11-23_feed_events.sql` has probably not been run
  (the Meals panel shows the real error). Jon has been logging meals in 5 Brains instead. Owner: Jon (SQL Editor).
- **Phoenix still asks for the retired model `claude-sonnet-4-5`** (9 places in `phoenix-sc/index.html`), so its AI
  features fail. Waiting on Jon: fix from here, or leave to the Phoenix lead chat.
- **System reviews are stored on the phone only** (`S.reviews`, not synced). Copy for Claude is the backup.
- **Meal photos are on the phone only** (IndexedDB), not synced.
- **Dave's materials**: Jon asked for his full profile, brain descriptions, coaching questions and logo OK.
  When they arrive: profile into settings, his descriptions and questions replace ours.
- **AI reply shape on Sonnet 5.5**: v1.20.6 reads every text block. Not yet confirmed on the real proxy. If it fails,
  the error names the stop reason and block types.
- Parked: meeting notes read through 5Brains (needs a VMC-safe route), work integration (`WORK_INTEGRATION_PLAN.md`).

## Changes
- v1.22.6 · 14 Dec · phone · Report: "Share report" via the share sheet (iPhone home-screen apps can't print); Print kept for browsers
- v1.22.5 · 5 Dec · phone · Report for Dave: tank left vs 20%, "what was enough" table, team flags vs own readings (no names)
- v1.22.4 · 5 Dec · phone · "Someone flagged me" button (looked flat / at my best, who, note)
- v1.22.3 · 5 Dec · phone · Weekly review and Report for Dave are on demand, not scored in the app review
- v1.22.2 · 5 Dec · phone · Evening: "What was enough today?" and tank left
- v1.22.1 · 5 Dec · phone · Trends: one main view (energy by pulse tag); other charts behind More charts
- v1.22.0 · 5 Dec · phone · 5 required ticks; breathing offered at the end of a walk
- v1.21.4 · 5 Dec · phone · System review: Copy for Claude
- v1.21.3 · 4 Dec · phone · Unfinished walks are logged, never dropped
- v1.21.2 · 3 Dec · phone · Log a missed walk with start time and minutes
- v1.21.1 · 3 Dec · phone · Pause a walk and do other things; walk saved every second
- v1.21.0 · 3 Dec · phone · Journal: freestyle, or "Give me a prompt" with themes
- v1.20.6 · 2 Dec · phone · Read every text block in the AI reply
- v1.20.5 · 2 Dec · phone · Evening check shows the morning's one thing
- v1.20.4 · 2 Dec · phone · Sync never drops a logged meal; Log it saves without a place
- v1.20.3 · 2 Dec · phone · Meals show as summaries with Edit; remove photo; move to a new meal
- v1.20.1 · 1 Dec · phone · AI model to claude-sonnet-5-5 (4.5 retired 30 Nov)
- Earlier: see `git log`.
