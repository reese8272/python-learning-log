# PARKING.md — system ideas, parked

**This file exists because of one number:** 28 system/card commits against 17 `/learn`, 2 `/sharpen`, 2 `/drill` since 2026-06-01. System-tinkering is the most sophisticated procrastination available here, because from the inside it is indistinguishable from progress.

---

## The rule

> **The system may only be changed during an `/audit`.**
>
> Outside an audit, a system idea — a new command, a new file, a restructure, a renamed block, a better tracker, a smarter format — goes here as **one line** and **is not built.** Not that day, not that night, not "while I'm in here anyway."

This costs one line to obey. It removes the only mechanism by which this system has ever eaten itself.

**The one exception:** a genuine *contradiction or breakage* — a path that doesn't exist, a rule that references a retired mechanism — is a **repair**, not a change. Fix it and note it.

**What happens to these lines:** at the next `/audit`, every line gets one of three dispositions — **build it** (at most one, and only after something was cut), **park again** (explicitly, with a note), or **kill it** (most of them). A line parked across three audits gets killed. Nothing is silently carried.

**Most of these should die here.** That's not the file failing — that's the file working. The parking lot's real job is to let a good idea die quietly at 11pm instead of getting built.

---

## Parked

*Format: `YYYY-MM-DD — one line. (why it appealed)`*

<!-- add lines below; do not build them -->

2026-09-15 — **Protected lunch carve-out** in the nightly build (never schedule over ~12:00–13:00). (Asked for directly at audit #2 as part of the energy curve. **Parked, audit 1 of 3** — on the current calendar the only Flow window is 10:40–14:00, so a hard lunch block would cut it roughly in half. Revisit at audit #3 with a week of real placed blocks showing whether lunch is actually getting eaten through.)

2026-09-15 — **Raise the 3-block cap.** (Asked for at audit #2 — "a very very efficient schedule." **Parked, audit 1 of 3.** The cap is the Dalton & Spiller result and the nine-row Daily Protocol is the local body count: built 07-25, dark by 07-29. Revisit only after a full period where three blocks a day were actually worked.)

*The eight lines below came out of the 2026-12-04 planning session. Detail, the cut list and the install order: `misc/reflection_log/2026-12-04.md` §7. Audit #3 adds at most one of them, after cutting.*

2026-12-04 — **The evening check-in becomes the nightly build's input, replacing Notion.** He writes tomorrow's top three; the build places them. (Notion is no longer used, so the build has had no input since it was paused 10-23. This is the session's nominated one addition.)

2026-12-04 — **Rewrite `agenda.md` "How a day works" around one entry point: a 5-minute, three-line check-in at 8:00, plus a 15-minute Sunday review that replaces that night's check-in.** (One front door instead of a route, a build and a check-in. Written-in-advance kill condition: a week with no entry means shrink it to one line, not redesign it.)

2026-12-04 — **Scope `COACHING.md`'s "every session leaves a read" to the weekly review and the audit; the daily check-in only files and organizes.** (His words: a helper and an organizer, not "sounds like you're drifting.")

2026-12-04 — **The Floor: keep it at two items, the brick plus the Ian block as the declared rep; the phone drawer (5:00–8:00) and the walking pad go in the tracker as installs, not floor.** (The session named five "floors" — wife, kids, movement, sleep, fun — and the tracker already has a Floor meaning something else. One of the two words has to move.)

2026-12-04 — **Add the five roles (husband, father, business owner, engineer, myself) to `SYSTEM.md` Layer 0, each with what doing it well looks like a year out.** (The ranking was decided from roles, and the constitution doesn't hold them.)

2026-12-04 — **Lanes: the startup client (D.) gets a second row in the Business lane and in `LEDGER.md`; the job lead gets no lane, only a follow-up date.** (Client work shipped since September sits in no lane.)

2026-12-04 — **New order for every `summary.md` and for `readings/template.md`: this week's focus (one if-then line), principles list, chapter breakdowns, Connections & Application, Honest Takeaways, Entry log.** (He only ever looks at the first two; everything below is archive.)

2026-12-04 — **Cut the Business weekly ceiling as a rule** — the table in `LEDGER.md`, the paragraph in `CLAUDE.md`, the client-load-creep guard in `SYSTEM.md` — and replace it with a 10 hrs/week minimum bounded by the 5:00 stop and the weekend. (His call on 12-04: "10 hour minimum, no max." The decision is made and logged; only the doc edits wait.)

---

## Killed / Built

*Moved here at audits, with the date and disposition. Kept so the same idea doesn't get re-proposed every month.*

| Date | Idea | Disposition |
|---|---|---|
| 2026-08-27 | *(file created — nothing parked yet)* | — |
| 2026-09-08 | **The nightly build** (automated 9pm scheduler → 3 cued calendar blocks) | ✅ **Built** — audit 1's one addition, on probation with a start condition. Never parked; built outside the Change Window on 08-30 and ratified retroactively at the audit. Paid for with 5 subtractions. See `SCHEDULER.md`, `DECISIONS.md` 2026-09-08. |
| 2026-09-15 | `/plan-tomorrow` — run the nightly build on demand instead of waiting for 9pm | ❌ **Killed** at audit #2. Its own revisit trigger was *"once the nightly build has cleared its start condition"* — and that condition was retired at this audit as unfalsifiable. The trigger no longer exists, and the underlying complaint (plans go stale after 9pm) has never been observed, because until 09-16 the build had never written a plan. Re-propose it only if a real stale-plan problem shows up in evidence. |
| 2026-09-15 | **The build declares the day type** (replacing `/today`'s ratification) | ✅ **Built** — audit 2's one addition, after 4 subtractions. See `DECISIONS.md` 2026-09-15. |
