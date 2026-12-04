# DECISIONS.md — life-log

A log of explicit design decisions that change or deviate from what the planning docs previously said.

---

## 2026-12-04 — `/audit` #3: the nightly build is retired, the check-in becomes the one daily entry point, and the system gets smaller

*Run the same day as the 90-day decision below, 73 days after it was due. Its agenda was section 7 of `misc/reflection_log/2026-12-04.md`.*

### The evidence it ran on

| Metric | Count |
|---|---|
| Days since audit #2 | 80 |
| Nightly-build runs after audit #2 | 26 (last on 10-23) |
| Non-reserve blocks written | 9, on three nights — the same three tasks placed three times |
| Reserve-only runs | 23 of 26, the last 19 in a row |
| Check-ins, reflections, drills logged | 0 |
| Commits by type | system 3 · craft 0 · business 0 · learn 0 · sharpen 0 · drill 0 (plus two decision commits on audit day) |
| Days since each lane's last logged rep | Craft 129 · Business never · Depth 108 |
| Owed messages | 0 (the one open row was closed earlier the same day) |
| `PARKING.md` lines | 10 |

Source: `git log` since 2026-09-15, and a count of the build's tagged events on the calendar it wrote to.

### Lane verdicts

| Lane | Verdict | Evidence |
|---|---|---|
| 🏡 Home | **Good, with leaks** (Reese's read) | The phone and work bleed into 5:00–8:00. Answers the question audit #2 left open. |
| 💼 Craft | **Dark, by choice** | Last logged rep 07-28. Ranked "maintain" for the quarter. |
| 🛠 Business | **Moving in life, dark in the log** | Client work shipped in the window and none of it was recorded. First logged block: 12-07. |
| 🧠 Depth | **Dark, by choice** | Last `/drill` 08-18. Not a fifth track this quarter. |

### Decision 1 — Seven subtractions

1. **The nightly build, `SCHEDULER.md` and `.claude/nightly-build-prompt.md`.** It met its output condition on paper (9 blocks against a bar of 8) and still failed: nine blocks were three tasks re-placed as overdue, and 23 of 26 runs placed nothing. The reason it could never have worked came from Reese during the audit: **the calendar it read is not his real one.** The guardrail in the old `CLAUDE.md` said to kill it rather than tune it; this does that.
2. **Notion as an input**, everywhere it was referenced. It is no longer used.
3. **The 🟩 / 🟨 / 🟥 day types as machinery.** They were computed by the build. The rule that mattered — a small day named in advance is a complete, counted day — survives as the **floors-only day**.
4. **The Business weekly ceiling (8 hrs).** Replaced by a **10 hrs/week minimum with no maximum**. The guard against client-load creep moves from an hour cap to the clock: the Ian block is worked before 5:00 and weekends owe nothing.
5. **`/weekly-review` and `/monthly-review`.** Last run 07-27 and April. The Sunday check-in and the monthly audit replace them. The command files were moved to an archive folder at the Claude root, not deleted.
6. **Four never-installed habits:** morning shake, night-before setup, daily tidying, end-of-day gratitude. Three audits without a physical install. Not failed; never tried.
7. **Dead text in `agenda.md`:** the August Weekly and Monthly blocks, the last `/today` references, and the shelved Editor's scoping section (the retirement note in `misc/reflection_log/2026-09-08.md` and git history keep the record).

Still to do by hand, outside the repo: delete the nightly-build and Morning AI Brief scheduled tasks. Both are switched off; they are listed on the Card as outstanding until Reese removes them.

### Decision 2 — The one addition: the evening check-in, rewritten

`/checkin` is now the single daily entry point. Three lines — what I did, what mattered, tomorrow (what's fixed, and the top three, the Ian block first). The command then fits the anchors around what he said is fixed and shows the day back; he adjusts it and that version is filed. On Sundays it runs a 15-minute weekly review instead (ranking still right · Ian hours of the 10 · did the week's principle graduate · Monday's top three).

- **Why this and not a rebuilt scheduler:** his words — *"The scheduler helps me, doesn't make it for me."* His real calendar is not connected to anything, so the only reliable source for tomorrow's shape is him saying it. Rewriting the 265-line spec to read a check-in would also have broken the audit's sizing rule (one sitting).
- **Posture:** the daily check-in organizes only — no read, not even the one-line read the old command allowed. `COACHING.md` is scoped to match. The Sunday review carries one read; the audit carries the rest.
- **Limits carried over:** three work blocks at most; the Ian block never after 5:00.
- **Kill condition, written in advance:** a week with no entry shrinks it to one line. It is not redesigned.

### Decision 3 — The floor, the habits, and what was ratified

- **The Floor stays two items: the brick + the Ian block** (bad day: 30 minutes of Ian counts). The five "floors" of the 90-day ranking are recorded separately in `habits/tracker.md`.
- **Installing (3):** the brick (10:25 alarm confirmed set, after two audits unanswered) · the walking pad (promoted from Not installed) · the weekly principle card (taped 12-04). **Not installed (1):** the phone drawer, deliberately scheduled for the week of 12-14.
- **Layer 0 of `SYSTEM.md`** carries the 90-day ranking and the five roles, in place of the "two engines" route.
- **The startup client** has a row in `business/LEDGER.md`. The job lead has no lane.
- **Ratified:** the 2026-11-30 command move. **Kept, demoted:** the 2026-11-13 AI Engineer list stays in `career/concept_queue.md` as a reference map; no unit is owed.
- **Parked again (audit 1 of 3):** the new `summary.md` / template layout. The Carnegie summary already has its focus and principles at the top; the template waits for a second book.

### Did the system get smaller?

Yes. Two files deleted (394 lines), two commands archived, `agenda.md` cut from 217 lines to 150, five tracker rows retired, and nothing in the daily loop depends on an automation, a task list or a second calendar any more. One command was rewritten. If audit #4 finds the check-in unused, the kill condition above applies before any new design does.

### Next audit: **Sunday 2027-01-03** (#4, monthly cadence)

It reads: check-ins logged out of days elapsed, Ian hours per week against the 10, brick nights, and whether the Ian hours stayed before 5:00 and off the weekend.

**Date:** 2026-12-04

---

## 2026-12-04 — The 90-day decision: floors, one push (Ian), and everything else ranked below it

*A priorities decision, made by Reese in a planning session and routed in from a brain dump. It is not a system change: no rule, command, template or tracker was edited. Everything it implies for the system is listed at the bottom and waits for `/audit` #3.*

**What changed or was decided**

For 90 days, 2026-12-04 → 2027-03-04, everything is in exactly one of five modes:

| Mode | What | Lane | The rule |
|---|---|---|---|
| **Floors** | Wife, kids, movement, sleep, fun | 🏡 Home | On the calendar before work. Never traded. |
| **Push** | Ian's work, which *is* the business | 🛠 Business | 10 hrs/week: 2 hrs a day, Mon–Fri, block #1, before 5:00. Weekends are a bonus. |
| **Maintain** | Cognizant | 💼 Craft | 4–6 hrs/day, deliverables hit. |
| **Respond** | The startup client (D.) | 🛠 Business | Top priority when they call. Zero planning time otherwise. |
| **Wait** | The job lead (K.) | none | One follow-up date (2026-12-11, then every two weeks), then off the mind. |

- **Learning is not a fifth track.** It is whatever the paid work in front of him demands.
- **Side projects: none.** Nothing new starts this quarter.
- **Re-rank trigger:** the job lead coming through. Nothing else reopens the ranking before 03-04.

**What this deviates from**

- **Craft moves from an engine to "maintain."** The Monthly text in `agenda.md` (Aug → Sep) has "own the Cognizant role" as engine #1 of two. For this quarter the push is Business alone.
- **The Business number goes from an 8 hrs/week ceiling to a 10 hrs/week push.** The ceiling was set at `/audit` #1 (2026-09-08) as a maximum on a lane that had never recorded a rep. The 10 is a target. The ledger still says 8; the audit resolves it.
- **The products are out of the picture for the quarter.** "Ian's work *is* my business" replaces "contract work is the bridge; the products are the destination" (same Monthly text). The Editor was already shelved 09-08.
- **A fifth mode exists that has no lane** (the job lead). The four-lane rule is unchanged; this is an outcome being waited on, not work.

**Why**

- The question was never "which system." It was what to prioritize. What he values most is being a husband and a father; what energizes him is progress in business and career. Those stop competing once family and health are fixed floors and career is the one thing pushed. *The danger is only a push with no boundary.*
- **The fear:** wasting his life, or picking the wrong thing. **The answer:** Ian's work pays off in every future — income now, the business later, portfolio if a better job lands. It cannot be the wrong pick.

**Source / evidence**

- Reese's planning session, 2026-12-04. Full record: `misc/reflection_log/2026-12-04.md`. Ian detail: `business/reflection_log/2026-12-04.md`.
- Repo state at the time: Card frozen at 2026-09-15 (80 days), audit #3 overdue since 09-22, nightly build paused since 10-23, Ian's ledger row blank across two audits.

**Two follow-up calls, same day**

- **The 10 hours is a minimum, and there is no maximum.** This reverses the Business weekly ceiling (set 2026-09-08 at 8 hrs/week as a guard against client-load creep). What bounds the push now is the clock rather than an hour count: the Ian block is worked before 5:00 and weekends owe nothing. The ceiling table in `business/LEDGER.md` and the ceiling rule in `CLAUDE.md` / `SYSTEM.md` are left as they are and are cut at audit #3 (`PARKING.md`).
- **The Editor shelf message is closed.** Owed since 08-10 and named at two audits; closed as no longer a concern, without confirming whether it was ever sent. The Editor stays shelved.

**Waiting for `/audit` #3 — not done here**

Roles into `SYSTEM.md` Layer 0 · the floors into `habits/tracker.md` · the evening check-in as the daily entry point and the nightly build's input (replacing Notion) · check-in posture · the 8-hour ceiling · a ledger row for the startup client · the `summary.md` layout. One line each in `PARKING.md`; the full agenda is section 7 of the dated entry.

**Date:** 2026-12-04

---

## 2026-11-30 — The commands move out of this repo to the Claude root; `LEARNING.md` is added

*Made outside an `/audit`. The Change Window was raised before any file was touched, with a recommendation to park the change for the next audit. Reese chose to waive the rule for this one run ("Do it now and waive the rule"). Audit #3 should ratify or cut it.*

**What changed or was decided**

1. **The ten commands in `.claude/commands/` no longer live in this repo.** `checkin`, `reflect`, `audit`, `weekly-review`, `monthly-review`, `brutally-honest` and `organize-brain-dump` moved to the Claude root (`~/.claude/commands/`) so they run from any directory. Each one finds this repo through a registry kept at the root. Their wording is unchanged apart from paths.
2. **`learn`, `sharpen` and `drill` became one root skill, `/learn`**, with `drill` and `sharpen` as modes (`/drill` and `/sharpen` still work as aliases). The method, the depth bars, the Ladder and the banking rule are the same; they are now written once instead of once per project.
3. **New file: `LEARNING.md` at the repo root.** It holds what was specific to this repo in the old `/learn` command: no active track, a bare `/learn` means `/learn new`, where the queue, the ledger, the logs and the worksheets live, the paused-catalog tokens, and the defect catalog. It is a pointer file; the queue and the logs did not move.
4. **Four commands pointed at a folder that no longer exists** (`/home/user/python-learning-log/`): `reflect`, `weekly-review`, `monthly-review` and `organize-brain-dump`. Fixed as part of the move.
5. **Repair:** the old `/learn` command still marked `api` as the active track against its own banner (listed for audit #3 on 2026-11-13). The contradiction is gone because that text is gone.
6. **The copy of the `issue-workflow` skill in `.claude/skills/` is removed.** The root copy always took precedence over it, so it never ran.

**Why**

- A project command that shares a name with a root one never runs, so copies kept in several projects drift without anyone noticing. The learning method already existed in two places and the two had drifted.
- The commands could only be run from inside this repo. A check-in or a drill should not need a change of directory.

**What did not change**

- No track was un-paused, no habit was added, and no file in `career/`, `readings/`, `habits/` or `reflections/` moved. The nightly build reads only `agenda.md` and `habits/tracker.md`, so it is unaffected.
- This repo is public. `LEARNING.md` uses generic wording only; nothing from private work was written here.

**Source / evidence**

- Claude Code documentation on skill precedence, fetched 2026-11-30: https://code.claude.com/docs/en/skills ("Enterprise over personal, and personal over project").
- The pre-change commands are kept in git history here (last present at the commit before this change).

---

## 2026-11-13 — The Depth queue is re-seeded: a 22-unit AI Engineer list, and the catalog gains the section it never had

*Made outside an `/audit`, on Reese's direct instruction (`/issue-workflow learning-path ship`). It was shaped to stay inside the Change Window: no command was edited, no track was un-paused, and no new system file was added beyond the handoff file the workflow overlay names. Audit #3 should ratify it or cut it.*

**What changed or was decided**

1. **`career/concept_queue.md` opens with a new section, "The AI Engineer list"** — 22 units in four passes: *defend what you shipped* (7), *measure it* (6), *how models learn* (5), *breadth* (4). Each row has a depth bar, a build where one applies, and a "this over that" **question**. The answers are deliberately not in the queue.
2. **`readings/ai-engineering-curriculum/summary.md` gains Section 13, "How Models Learn and Are Measured"** — 8 reference units (classification metrics, calibration, training fundamentals, class imbalance, fine-tuning mechanics, model routing, quantization, inference serving). The track stays paused; this is shelf material.
3. **Client code references are kept out of this repo.** This repo is public. The file-and-line anchors and the grading key live in a private file alongside the client work. The queue uses generic wording only.
4. **The training gap gets two builds, in order:** measure an existing field-matching scorer against a hand-labelled answer key (precision and recall per confidence band), then a small public project that trains a query-complexity router on imbalanced data.
5. **Repair:** the queue's Secure API heading still read "🟢 the ACTIVE track", contradicting the 08-27 pause. Relabelled as paused.

**Why**

- An AI Engineer interview asked how to raise the precision of one head of a model router, and how to handle classes that are 2–3% of the data. Neither was answerable, and a search of the four paused roadmaps found **no unit** on loss functions, classification metrics, class imbalance or calibration. The catalog was all application-layer.
- The client work shipped since September uses one pattern well (the model reads, code decides, a person confirms) and has no evaluation of model behaviour at all. Evaluation is also the standing gap in `CAREER_LOG.md` and the skill postings ask for most.
- `/sharpen` reads only the concept queue and `/drill` reads only `CAREER_LOG.md`, so a standalone list would have been reachable by nothing. Three learning systems were already built and not run (17 path sessions with 0 finished; learn mode of the workflow with 0 runs; `/drill` last run 08-18). A fourth was the wrong answer.
- The list is capped near 20 because every track before it stalled at unit 2 (08-27), and the queue's own note warns against turning a syllabus into a checklist.

**Alternatives ruled out:** a standalone session-by-session path file; un-pausing and re-ranking all 99 catalog units; putting the client anchors in this repo.

**Source or evidence** (all fetched 2026-11-13; most publishers sell courses or tools, and their percentages disagree — direction, not measurement)

- https://kdnuggets.com/the-ai-skills-that-actually-show-up-in-job-postings-right-now — evaluation in 56%, agents in 50%, RAG in 26% of 390 AI Engineer postings.
- https://dev.to/gnana_6392e836fd500a957dc/ai-engineer-skills-companies-want-in-2026-3449-posting-analysis-5f9l — Python 71%, LLMs 66%, RAG 40%, Machine Learning 38%, AWS 37%, PyTorch 23%, observability 19%, TypeScript 13% of 3,449 postings.
- https://365datascience.com/career-advice/career-guides/ai-engineer-job-outlook-2025/ — fine-tuning 14.8%, PyTorch 37.7%, SQL 17%.
- https://www.amplifypartners.com/blog-posts/the-2026-ai-engineering-report — 87% use several models together; 44% route by task type; human approval is the most common guardrail.
- https://langchain.com/state-of-agent-engineering — 89% have observability, 52.4% run offline evaluations, 57% do not fine-tune.
- https://www.aced.io/blog/ai-engineer-interview-questions — interview rounds and example questions (quantization; prompting vs retrieval vs fine-tuning; evaluating without a single right answer).
- Dice job search, 2026-11-13: 1,125 full-time "AI Engineer" postings in seven days; one asks for supervised fine-tuning and LoRA, several for evaluation pipelines.
- **Limit:** no source showed interviewers asking classification-metric questions. Pass 3 rests on the interview itself, the 38% figure and one posting. `roadmap.sh/ai-engineer` did not render and was not used.
- Local evidence: the 08-27 entry below (4 of 233 banked); `.claude/commands/sharpen.md` and `drill.md` (what each command reads); `career/helpful_notes_and_guides/Learning Science Protocol.md` (the session rules the section restates).

**Left for audit #3:** `.claude/commands/learn.md` still marks `api` as the active track against its own banner; the client work sits in no lane and has no `business/LEDGER.md` row; the Card has not had a `/checkin` since 09-15.

---

## 2026-09-15 — `/audit` #2: the route is retired, the build declares, and the machine turns out to have been starved

*Period covered: 2026-09-08 → 2026-09-15, 7 days.*

### The evidence it ran on

| Metric | Count |
|---|---|
| Commits, all types | **0** |
| Routes run (`/today`) | **0** (19 days total since 08-27) |
| Check-ins | 0 |
| Day types declared | 🟩 0 · 🟨 0 · 🟥 0 · **undeclared 7 of 7** |
| Lanes: days since last movement | 💼 49 (07-28) · 🛠 never (created 08-27) · 🧠 28 (08-18) |
| Owed messages | 1 — the Editor shelf message, **36 days** |
| **Nightly build: runs** | **5 of 5 weekdays** (09-09, 09-10, 09-11, 09-14, 09-15) |
| **Nightly build: non-reserve blocks written** | **0** |
| Notion `My Task List`: incomplete rows | **1** — `My Personal Laundry`, created 2026-02-27, `Urgency: Habit` |
| Notion: dated rows since 08-20 | **2**, both completed |

### What changed, and why

**1. The finding that reframed the audit: the scheduler was starved, not broken.**
Five flawless runs, zero work blocks. The cause was not the algorithm and not the days being too full — a standing weekday here carries 5–7 commitments and still yields a **~200-minute open block** (verified on 09-15). The cause was an empty task pool: one incomplete Notion row, from February, tagged `Habit`, which Step 4.4 excludes from ranking. Guardrail 6 then correctly scheduled only the reserve, every night. **Evidence:** Google Calendar `[auto:nightly-build]` events 09-09 → 09-15; SQL against `collection://185a21f2-73aa-81bc-90d8-000b49835c2e`.

**2. `/today` is retired.** 0 runs in 19 days across two audits. Retired rather than installed a second time, **on Reese's call** — asked what system he wanted, he described one that fills his calendar and that he executes, containing no ratification step. The 🟩/🟨/🟥 declaration survives and **moves to the nightly build**, which now *declares* the day type rather than proposing it. The mechanism is kept; the carrier is replaced.
*Deviation from:* `SYSTEM.md` Layer 3 and `CLAUDE.md`, which both made the route the centre of Phase 3. Both rewritten.
**The cost, recorded so it is not rediscovered later:** the route was the human check that kept the build from becoming a grid. The cap of 3 and the 60% budget are now the only things holding that line. If a future audit finds days routinely full of unworked `[auto:nightly-build]` blocks, **kill the build — do not tune the placement.**

**3. `SCHEDULER.md` §9 replaced: start condition → output condition.**
The 09-08 audit rewrote §9 *because it was unfalsifiable*. The replacement was unfalsifiable too — it conditioned on the **ratifier** (`/today`) while the **generator** had no input, so it could be neither satisfied nor disproven. Twice in two revisions, one week apart. New condition: **≥8 non-reserve blocks written before the next audit, or the build is retired.** Reserve-only nights count as zero.
*The rule that generalises:* **measure the thing nearest the failure, not the thing furthest downstream.**

**4. Step 2's day-type rule was ambiguous and wrong in the dangerous direction — repaired.**
`< 30 min, or ≥4 commitments → 🟥` matched two rows at once on a real day (200-min gap, 6 commitments) and, read either way, marks every weekday here Survival forever. Commitment count no longer overrides the gap; it only downgrades one step when **≥6 commitments *and* largest gap < 120 min**.

**5. Study finally has a pipe into the scheduler.** The Depth lane could not be scheduled because `concept_queue.md` and the capture list are repo files, and guardrail 6 forbids the build from using the repo as a task source. Fixed as **data, not system**: a standing weekday Notion row — *"Depth rep — /drill or /sharpen"*, `⚠️ Important` / `Not Urgent` / `State: Flow` / 25 min. Two other real rows seeded from the ledger (the Editor shelf message, defining Ian's work).

### Retired this audit (4)

| Thing | Reason |
|---|---|
| **`/today`** | 0 runs in 19 days; its owner described a system without it. Declaration moved to the 9pm build. |
| **The nightly-build glance** | Rode the route; unreachable once the route is gone. |
| **The shower affirmation stack** | Third consecutive audit with no verdict possible — taped 07-28, nothing recorded in 49 days. Three-audit rule. *Not a failed install; an ungraded one.* |
| **Peak-window mindfulness** | Cue evicted with the peak window on 08-27, never re-grafted across two audits. **Therapist homework — retiring it is a conscious decision, and if it still matters it returns as a new build on a live cue.** |

### Added this audit (1)

**The build declares instead of proposes.** One change, after four cuts.

### Deliberately *not* done

- **A bigger or smarter scheduler.** The requested features (energy curve, lunch gap, evening flex, 10pm–6am protected) were already in the spec — six of eight asked-for behaviours shipped on 08-30. Building more before the existing one has ever been fed would be designing against untested guesses.
- **Raising the 3-block cap**, despite a request for a "very very efficient" schedule. The cap is the Dalton & Spiller result and the nine-row Daily Protocol (built 07-25, dark by 07-29) is the local body count. Revisit at audit #3 with a week of real blocks behind it.
- **A protected lunch carve-out.** Parked, not built: on this calendar it would cut the only Flow window roughly in half. Needs real data first.
- **Moving the run to 10pm** as asked. Held at 9pm because 10:25 is the reading brick's cue and a phone in hand at 10pm is the documented way that habit dies. **Reese's call to override.**

### Still open

**The question the audit asked and did not get answered:** whether these seven days were another legitimate reallocation to Home, or something that didn't feel like a choice. The session moved to building before it was answered. It is the most important open item and it belongs at the top of audit #3.

---

## 2026-09-08 — `/audit` #1: the nightly build lands on probation, five things are cut, and the Editor is shelved

*The first real `/audit`. Period covered: 2026-08-27 → 2026-09-08, 12 days.*

### The evidence it ran on

0 routes · 0 check-ins · 0 reps · 4 lanes dark · brick dark · 1 owed message at 29 days · 0 parked lines. The one commit in the window (08-30) was a merge of the `course-content-sharpen` branch, whose tip is dated **08-18** — it carried three-week-old work across and produced nothing new. **The last actual rep in this repo is 2026-08-18.**

Reese's read on the shape, which the audit accepted and which changes the grade: **Home was good — that is where the twelve days went.** This is recorded as a *reallocation*, not the seventh instance of the all-or-nothing collapse. Three professional lanes going quiet during a good family stretch owes nothing under Phase 3, and grading it as failure would be the system contradicting its own load-bearing rule.

**The exception, recorded plainly: the brick went dark.** That does not fit the reallocation story — 15 minutes in bed has never competed with family time, which is why it survived every prior collapse and a full vacation. See the habit decision below.

---

### Decision 1 — Adopt the nightly build (the one addition)

**Decision:** Adopt an automated nightly scheduler that writes up to three cued, placed time blocks into Google Calendar for the next weekday. Spec: `SCHEDULER.md`. Prompt: `.claude/nightly-build-prompt.md`.

**Why this is not a reinstatement of the grid.** The 08-27 retirement killed the peak window and the nine-row protocol on the grounds that a fixed container cannot survive an unpredictable day. This is computed nightly from the day's real commitments, capped at three blocks and 60% of free time, and has no authority — `/today` ratifies or discards it. The rule it must never break: **it proposes, the route decides.**

**What made it worth building anyway.** The route asks for the shape of the day, the lane, and the one thing. The first of those is a question the calendar can already answer, and answering it from memory at the cue is wasted effort. The scheduler does that arithmetic in advance.

**The evidence that changed the design.** Three findings moved this away from the obvious build: if-then plans beat scheduled appointments (d=.43 vs .29) and place nearly doubles the effect (.46 vs .25), so blocks are cued and placed rather than timed; planning more than ~3 goals at once destroys the benefit entirely (Dalton & Spiller), which is where the hard cap comes from; and slack only works when it is named and feels costly (Sharif & Shu), which is why there is one Emergency Reserve rather than invisible padding. Eat-the-frog, Pomodoro, batching, body doubling, self-imposed deadlines, "66 days to form a habit," and a widely-cited-but-fabricated 23-minute refocus statistic were all checked and none survived — see `SCHEDULER.md` §3. **A spec that argued that hard with itself is the reason this was approved rather than parked.**

**The tension being accepted knowingly.** Fixed clock-time cues were retired 08-27 because a clock cue that fires during a client meeting trains you to ignore cues. A calendar block is a clock cue. This is mitigated (transition cues in the title, three blocks not nine, rough windows for anything non-work) but not eliminated.

**Two amendments the audit imposed on the spec — it was not accepted as written.**

1. **§9's kill condition was rewritten as a start condition.** As drafted it read *"if the morning glance stops happening for a week."* That is unfalsifiable: `/today` stood at **0 runs in 12 days** on audit day, and a glance that never started cannot stop. It now reads: **if `/today` has not run at least 5 times before the next audit, the nightly build is retired regardless of how good the plans were.** A proposal with no ratifier is not a plan; it is calendar noise.
2. **§5 gained a ninth guardrail.** The spec's claim that this *"costs nothing when ignored"* is **false**. The prompt cleared only tomorrow's `[auto:nightly-build]` events, so at 0 routes an unswept month deposits ~90 dead blocks — which is precisely the ignore-your-cues mechanism the 08-27 retirement was about. Every run now sweeps all auto-events dated tomorrow **or earlier**.

**The honest prior, unsoftened.** The Notion time-blocked day (2025-12-04) ran once. The nine-row Daily Protocol ran four days. This is the third attempt at giving the day a shape in advance and the prior is that it fails. Two things make it different, and only two: **it runs whether or not Reese does**, and the condition for calling it dead was written before the first run. Design quality is *not* one of the two — the nine-row protocol was also well-designed.

**Not installed as a habit this period.** `SCHEDULER.md` §7 correctly identifies the human half as *the 60-second glance*. The glance rides the route, the route is at zero, and the floor is currently broken — so installing a second habit now is the documented over-launch pattern (07-07, 07-10, 07-20, 07-27). The automation runs; the glance waits. Tracker row filed under **Not installed**, deliberately.

### Decision 2 — Five subtractions (the addition had to be paid for)

| Cut | Reason |
|---|---|
| `.claude/commands/daily-scheduler.md` | 166 lines duplicating the nightly build with no 3-block cap, already opening with a banner disclaiming its own contents. A command that begins by retracting itself is finished. |
| `.claude/commands/session-start.md` | **Zombie.** Question 1 was *"Is this your peak window?"* — gating a session on a mechanism retired 08-27 — and with all four tracks paused it had no live caller. |
| Notion `Moved the needle` (Importance option) | 0 uses across 69 rows. Neither a scheduling input nor a review output. |
| Notion `Time` (text property) | **6** uses, last one **2026-04-07**, all on completed rows. It was the first attempt at what the scheduler now does. *(The handoff said "7 uses, abandoned since 2025-12" — both numbers were wrong; the audit counted rather than inherited them.)* |
| `late_sesh.md` (repo root) | Dated 2026-05-06, marked *"to be added to brain dump and logged tomorrow,"* still unprocessed 125 days later at the front door. **Routed** to `misc/reflection_log/2026-05-06.md` — the content is real, the location was not. |

**Three repairs, not changes** (contradictions and dangling paths, per the Change Window's one exception):

1. `learn.md` and `sharpen.md` each carried a "there is no peak window" banner at the top and a *"confirm the peak window is appropriate"* instruction further down. Both lines fixed.
2. `career/helpful_notes_and_guides/Learning System Guide.md` routed to `/session-start` in three places, including its Quick Reference table. Repointed; the three rules worth keeping from that command (the build rule, the ready-to-resume note, energy honesty) are now stated inline rather than hidden in a retired command. **This file was flagged as stale in an earlier `DECISIONS.md` entry and left unfixed — it is fixed now.**
3. **The Card was 12 days stale** (`2026-08-27 · route not yet run`), which `SYSTEM.md` calls a system bug outright. Rewritten to current state.

### Decision 3 — The AI YouTube Editor is shelved, and the shelf message clears the owed item

**Decision (Reese's call, at the audit):** **Shelf it.** Retirement note in `misc/reflection_log/2026-09-08.md` per the no-silent-abandonment rule; `business/LEDGER.md` Products row moved to Shelved.

**Why, on evidence.** No recorded work since 08-04 — **35 days** — including a 12-day window with enough energy for a full system rewrite and a research-backed scheduler spec. That is the answer to whether it gets shipped, and it is not a time problem. The 08-04 "ship by Week 1" scope was written when the Editor was the only lane competing for attention; it now competes with a live Cognizant project and paid contract work, and the record is unambiguous that this system does not carry three full-weight commitments at once.

**The move that makes it cheap:** the 29-day owed message *becomes* the shelf message. One five-minute action closes the oldest open item in the system and the biggest open decision at the same time — and telling a lead honestly that you're not building it beats a second confidently-chosen date. The standing rule holds: an owed message is worse than a late delivery.

### Decision 4 — The habit calls

- **🧱 The brick: Installed → Installing.** It went dark for 12 days. **First time in the log it has failed a collapse.** The re-install is one tap and it is a *cue* question, not a discipline question: the 10:25 phone alarm was set 07-06 and its present state is unverified. Do not theorize about willpower before checking the phone.
- **🎯 The route: Installing → Not installed.** It was filed as *Installing* on 08-27 because the command existed. **The command is not the install** — this tracker's founding rule, violated on the day it was restated at the top of the file. 0 runs in 12 days.
- **The Installed section is now empty.** Zero habits in this system are currently installed. That is an argument for putting *one* thing back, not for building more.

### Decision 5 — The Business weekly ceiling is set: **8 hrs/week**

Unset since the lane was created on 08-27. Reese's number. Above it is a scope conversation with Ian, never a silent absorption into evenings and weekends. Deliberately conservative given three lanes and a currently-dark Business lane; raise it at an audit if Ian's work genuinely outgrows it.

### Parked, not built

`/plan-tomorrow` — an on-demand rerun of the nightly build. Genuinely useful (the day changes after 9pm and the plan goes stale) and it is a **second** addition, which the audit rule does not allow. One line in `PARKING.md`; next audit decides.

### Next audit: **2026-09-15** (weekly cadence holds through the transition)

---

## 2026-08-27 — **Phase 3**: the system is rebuilt around four lanes, a router, and an audit

**The trigger, in Reese's words:** *"I know I am reworking something but this is simply just my life constantly evolving. I got a great project for my job and learning so much on the job. Ian is giving me great work to continue building my business, and learning is being sidelined because of other life obligations... I need a way to concretely keep my life a series of systems and audit the system and habits heavily."*

**The read that had to be delivered first:** this request is the system's own #1 documented risk. The 08-18 count was **28 system/card commits against 17 `/learn`, 2 `/sharpen`, 2 `/drill` since 06-01**, and the finding was that *system-tinkering is the most sophisticated procrastination available here, because from the inside it is indistinguishable from progress.* A "severe rewrite" nine days after that read is exactly the shape of the failure mode.

**And the rewrite is still correct**, for one reason that doesn't apply to the previous rebuilds: **the life described in `SYSTEM.md` no longer exists.** The 07-23 constitution was built for a life with one engine (learning toward an exit) and a predictable day (the 9:45 peak block). The job pipeline was retired 07-25. The peak block sits inside client hours on a project that is now genuinely good and genuinely teaching. A second income stream (Ian) appeared and has no representation anywhere in the repo. The document was describing July.

**The resolution:** the rewrite is legitimate because it **subtracted far more than it added** — 8 retirements and 4 paused tracks against 2 additions — and because it ships the mechanism that stops the *next* one (the Change Window, below).

### What changed

**1. Life is four lanes.** Every rep belongs to exactly one, named before the rep starts.
- 🏡 **Home** — the ground; the bad-day non-negotiable. Not a competitor for time.
- 💼 **Craft** (Cognizant) — own the project, perform without AI visibly. The rep: predict a file → open it → one non-obvious decision → **what breaks if this is wrong** → verify live → one line.
- 🛠 **Business** (Ian's contract work + own products) — convert skill into money that isn't hours. New folder `business/` with `LEDGER.md`. **Ian is client work, distinct from the Editor/autoclip product thread** (Reese's clarification).
- 🧠 **Depth** — **derived, never scheduled.** Runs on the residue of the other two.

New failure mode named: **lane blur** — three lanes touched in a busy day, none moved. Lanes are audited separately so a Dark lane can't hide behind a busy one.

**2. The peak window is retired.** Reese's call: *"I don't want a peak window or anything — I need a dynamic scheduling program based on the needs of the day."* Replaced by **`/today` — the route**: declare the day type (🟩 Deep / 🟨 Split / 🟥 Survival), pick one lane, name one thing. 60 seconds, phone.

The design principle: **don't schedule the time, schedule the decision.** The route is a fixed cue with dynamic content — which preserves the *infrastructure over intention* lesson (04-06) while letting the content flex, and answers the new failure mode this choice creates (**the fluid-schedule trap**: "dynamic" quietly becoming "never decided").

**The load-bearing rule: 🟥 is a legitimate, counted day that carries no debt.** This is the real counter to the all-or-nothing collapse (six instances: 4/09, 5/01, 6/16, Jul 11–19, Jul 30–Aug 3, Aug 12–17). The collapse has never actually been a discipline problem — it lives in the gap between *"I can't do the full thing"* and *"so I did nothing and felt bad about it."* Every prior counter (the Floor, `/checkin`) reduced the cost of a small day. This one makes the small day a **choice** — the only real miss is now a day with **no declaration at all.** The post-meds window survives as a *routing input*, not a reservation.

**3. All four curriculum tracks are paused** — `api` secure-api-engineering, `ai` ai-engineering-curriculum, `py` mid-python-developer-prep, `soft` senior-engineering-soft-skills. Paused, not deleted: each file carries a banner and remains a **reference catalog**, not a backlog. There is no ACTIVE track and no track menu.

The number: **4 banked units of 233 since April, one `[x]` per track.** Every track launched and stalled at unit 2 — a signature, not a pace problem. **Work generates the curriculum now:** Craft and Business reps throw off things that couldn't be explained; those are captured, and `/drill` and `/sharpen` walk the captures. `/learn new <topic>` handles on-demand acquisition.

The supporting evidence, from 08-18: the one time learning visibly converted to career movement (07-28 → 07-29, the work quiz then the boss call) it was a **defense** rep under real stakes, not an acquisition rep — against a ratio of 17 learn : 2 sharpen : 2 drill. Phase 3 stops manufacturing stakes and uses the real ones.

**4. `/audit` — the new heavy loop, and the answer to "audit heavily."** Five passes: **Evidence** (count before concluding) → **Lane** (Moving/Stalled/Dark) → **Habit** (Installed/Installing/**Not installed**/Retired) → **Subtraction (mandatory)** → **The one change** (capped at one, only after a cut). Weekly through the transition, then monthly.

**5. The Change Window — the rule this whole phase depends on.**

> **The system may only be changed during an `/audit`.** Outside an audit, a system idea goes to `PARKING.md` as one line and is not built.

This converts the tinkering impulse from a leak into a scheduled, bounded, *subtractive* valve. It costs one line to obey and removes the only mechanism by which this system has ever eaten itself. **It binds Claude more than Reese** — most of those 28 system commits happened because a session drifted into improving the system instead of running it. The one exception: a genuine contradiction or breakage is a **repair**, not a change.

**6. The habit tracker is regraded on installation, not consistency.** Active/Building/Aspirational → **Installed / Installing / Not installed / Retired**. The old split conflated *tried and didn't hold* with *never physically put in the world* — on 07-27 both the affirmation stack and the night-before gym setup were called failures when the honest verdict was that neither had ever been installed. **A cue isn't designed until it's physically installed; the tape counts, not the design session.**

The regrade immediately reclassified six habits out of "failing" and into "never tried," and left exactly **one** habit genuinely Installed: the brick. That is the honest picture, and it is the argument for building slowly — one habit that survives every collapse is worth more than six that don't.

### What was retired (no silent abandonment — the rule applies to system components too)

| Retired | Why |
|---|---|
| The 9:45 peak block | Reese's call; the hours aren't predictable and the slot sat inside client hours (which John's review flagged) |
| The nine-row Daily Protocol | Built 07-25, dark by 07-29 — four days. A container, not a fix. |
| The four active curriculum tracks | 4 of 233 banked; every track stalled at unit 2. Paused as a reference catalog. |
| The `$6k rule` | Priced an urgency that ended when the pipeline was retired 07-25 |
| The weekly Cold Bench + its ledger | Ledger at **zero from 07-25 to 08-27**. The principle survives inside the Craft rep (first pass unassisted; AI examines, never authors). A weekly obligation with an empty ledger is theater. |
| Fixed clock-time cues (10:15 set-tomorrow, 12:00 ownership block, 8:30pm drill) | Replaced by transition cues. A clock cue that fires during a client meeting trains you to ignore cues. The brick's 10:25 survives — it's a transition (phone → charger), not an appointment. |
| Wake-at-6am · morning deep-work block · must-listen playlist · 15-min creativity block | Marked Active since 04-01 and unevidenced since May. Carried four months on a good three-week stretch in April. Retired honestly rather than left as decoration. |
| The "Ideal Day — Full Habit Map" | A picture of a day that no longer exists. The lanes replace it. |

### What was added (two things, both mechanisms, neither a habit)

| Added | Why it earns its place |
|---|---|
| `/today` + `PARKING.md` + the Change Window | The router replaces what was retired; the parking lot is what makes the Change Window enforceable (a rule with nowhere to put the idea fails) |
| `/audit` + `business/` | The audit is the explicit ask; `business/` is the only lane with real external commitments and it had **zero** representation in the repo |

### Open, and deliberately not decided here

1. **The AI YouTube Editor.** No recorded work since 08-04; NFL Week 1 is ~2 weeks out; it now competes with two live lanes. Three honest options — re-scope / move the date / shelf it with a retirement note. **First `/audit` decides.** Drifting past 09-10 without choosing is the only bad outcome.
2. **The Business weekly ceiling.** Needs Reese's number. Set at the first audit. This is the counter to **client-load creep** — the Business lane is the only one with someone else waiting, so it expands by default.
3. **The Editor lead's message** — owed since 08-10, **17+ days**. Not a decision, just undone. It is the oldest open item in the system and it costs five minutes.

---

---

## 2026-08-19 — `secure-api-lab` moves inside the repo; all lab/lesson artifacts live under `career/`

**What changed:** `~/workspace/secure-api-lab` is now **`career/lesson_assignments/secure-api-lab/`**, tracked by life-log's git. Its nested `.git` (2 scaffold commits, **no remote**) was removed so life-log can track the files normally; the full history is bundled at `secure-api-lab-history.bundle` in the session scratchpad. Its `.claude/commands/issue-workflow.md` was deleted as a byte-identical duplicate of the repo-root one — nested `.claude/` in a subdirectory is never loaded anyway. Every `~/workspace/secure-api-lab` path reference was rewritten across `agenda.md`, `CAREER_LOG.md`, `concept_queue.md`, `.claude/commands/learn.md`, `DECISIONS.md`, and the `secure-api-engineering` roadmap + session log. The lab's own `.gitignore` moved with it, so `certs/`, `.env`, and venvs stay ignored under life-log's git.

**Why:** Reese's call — nothing lesson- or lab-shaped should live outside `life-log/career/`. The split was a real cost, not a cosmetic one: the top rung of the Ladder (the build) lived in a repo with no remote, no backup, and no connection to the roadmap that assigns it, while every other rung was version-controlled and pushed nightly. The 08-18 read was that four tracks stall at unit 2 and the build is the step that gets skipped — a lab sitting outside the system it belongs to is one more reason to skip it.

**Deliberately NOT moved:** `NLP Learning Course/`, `college_assignments/`, `bootdev/hoopla/`. Dead archives with venvs and their own `.git` dirs; consolidating them would bloat the journal repo without feeding the learning engine. Real products (`Youtube-Video-AI-Editor`, `CFO-analyzer`) stay where they are — they're portfolio work, not lessons.

**Source / evidence:** `git bundle` backup verified before the nested `.git` was removed; post-move `grep -rn "workspace/secure-api-lab"` returns zero hits.

---

## 2026-08-13 — The interview sprint's format work is promoted to the evergreen learning engine; the track is de-timeboxed; a learning-science reference doc is added

**What changed:**

1. **The `⏱ TRACK ADDENDUM` in `.claude/commands/learn.md` is deleted, and everything in it is now evergreen.** It was explicitly marked *"Delete this whole block on 2026-08-18."* Promoted out of it and into all five tracks: the **chunk loop** (teach ~8 min → 2–4 inline checks → one tiny snippet → stop), the **depth bars**, the mandatory **`Breaks if wrong:`** clause on `[A]` units, and the three **check formats**.
2. **Depth bars `[A]`/`[B]`/`[C]` replace Tier 1/Tier 2 as the system's vocabulary**, in `learn.md`, `sharpen.md`, `concept_queue.md`, and `CLAUDE.md`. Three levels with a "done sounds like" sentence and a minute budget beat two levels with neither, and the budget is what makes rationing a ~90-unit curriculum possible. **Legacy `T1`/`T2` rows are mapped (T1 ≈ `[A]`/`[B]`, T2 ≈ `[C]`/`[B]`) and migrated only when touched** — a bulk rewrite of ~150 rows is system-tinkering.
3. **The Ladder is named** — fill-in-the-blank → short answer → spot-the-bug → completion problem → the project. Rungs 1–3 in-session per chunk, rungs 4–5 the solo worksheet. **Spot-the-bug is generalized off security** with a per-track defect catalog (`ai`: prompt injection, unbounded context; `py`: mutable default, N+1, leaked resource).
4. **The delayed-`[x]` rule.** A teaching session may only mark `[~]`. Banking requires the worksheet green **or** a clean cold re-ask at a new **Step 1.5**, which opens every session by re-asking the last session's `Tripped` list. Step 3 is also reframed explicitly as a **pretest** — a wrong guess is the mechanism, not a setback.
5. **`📝 Learning notes` (Asked · Landed · Tripped · Watch) is promoted from the api track to all tracks.** `Tripped` is now load-bearing rather than a record: it is consumed by Step 1.5 and by `/drill`, and `/drill` strikes items from it on a Solid verdict.
6. **`/drill` interleaves.** 3–5 items across *different domains* with *varied question forms*, rather than one topic several ways, and it now skips anything reviewed within the last week.
7. **New: `career/helpful_notes_and_guides/Learning Science Protocol.md`** — seven cited entries with effect sizes, matching the Focus & Time Block Protocol's format. Scope split stated in both: **Focus Protocol owns attention and initiation; this owns encoding and retention.** Wired into `SYSTEM.md` Layer 4 and `CLAUDE.md`.
8. **The track is de-timeboxed and renamed:** `career/api-security-aws-prep/` → **`career/secure-api-engineering/`**. §11 (story bank) deleted, §10 (system-design set-piece) demoted to a recurring `/drill` exercise, §5 mostly re-barred `[A]`→`[B]`, the 7-day map and Interview Intel removed (the JD survives as a short "why these units" market-evidence note). `secure-api-lab` keeps all 8 issues as the Ladder's top rung.
9. **One ACTIVE track at a time**, declared on the Card. `secure-api-engineering` is active; `ai`, `py`, `soft` are dormant; `new` stays always-available. **A bare `/learn` goes straight to the active track — the menu is gone.**
10. **A learning-rep counter is added to the Card's Streaks.** Brick, check-ins, and ownership touches were counted; the rep — the thing the system exists to produce — was not.

**Why:** the secure-API role closed on years-of-experience before an interview happened. The sprint's *content* was interview-shaped but its *format* was the best work in the system's history, and it was five days from automatic deletion. Reese's framing, verbatim: *"I don't think there is a world where integrating the learning I was GOING to do in that is a bad idea… I think having multiple ways to learn UP TO a project might be the move going forward."* That instinct turned out to be a documented effect (guidance fading), which is what made it worth encoding as the Ladder rather than as a preference.

**Source / evidence:** live research this session, all cited in `Learning Science Protocol.md`. The findings that actually changed behavior rather than confirming it:
- **Delayed judgments of learning.** [Knouse, Paradise & Dunlosky 2006](https://pubmed.ncbi.nlm.nih.gov/17085626/) — adults with ADHD show *higher relative accuracy for delayed* metamemory judgments, while [calibration trends toward overconfidence](https://link.springer.com/article/10.1007/s12144-026-09164-9). This is the direct counter to the 08-11 failure mode (four misconceptions survived confident-sounding answers) and is why `[x]` left the teaching session.
- **Guidance fading / expertise reversal.** [Fading worked solution steps](https://link.springer.com/content/pdf/10.1023/B:TRUC.0000021815.74806.f6.pdf), [expertise reversal](https://www.researchgate.net/publication/226748784_The_expertise_reversal_effect_and_worked_examples_in_tutored_problem_solving) — this is the Ladder, and it independently confirms the fading-scaffold row Reese invented at `career/patterns.md:148` on 07-28.
- **Delay-of-reinforcement gradient in ADHD.** [Feedback timing modulates learning in adults with ADHD](https://www.nature.com/articles/s41598-018-33551-3) — the mechanism behind per-chunk grading, and the missing citation under the 07-27 reward-loop note.
- **Correction made:** `sharpen.md` claimed the testing effect at **g ≈ 0.55**. That number is the *exercise → inhibitory control* figure from the Focus Protocol, mis-transcribed. The testing effect is [**g = 0.50** (Rowland 2014)](https://pubmed.ncbi.nlm.nih.gov/25150680/) / **g = 0.61** (Adesope 2017). Fixed.

**What was deliberately NOT done:** the nine-row Daily Protocol stays suspended (it lived four days in July); `/session-start` and `Learning System Guide.md` remain stale and are flagged, not fixed; no bulk re-bar of existing roadmap rows. The 08-04 STOP item is *"building containers during sprints"* — this pass was scoped to consolidation of work that already existed, done outside the peak window, and it is paid for by a rep the following morning.

**Left open, deliberately:** **nothing currently supplies an external deadline.** The seven-day sprint out-produced any comparable stretch in the record and it had a date on it. The only hard date left is the AI Editor's NFL Week 1 (~09-10), now unpaused — which forces a peak-window allocation decision between it and `secure-api-engineering`. Logged in `CAREER_LOG.md` Active Struggles; Reese's call, not the coach's.

---

## 2026-08-11 — Every roadmap section carries a `📝 Learning notes` block; §1 taught before §2 despite the map

**What changed:**

1. **A `### 📝 Learning notes` block is now appended to every section** of `career/api-security-aws-prep/summary.md`, written *during* the session rather than reconstructed after. Four fixed headings: **Asked** (questions he raised unprompted — a better map of the mental model than a check answered) · **Landed** (restated cold, safe to build on) · **Tripped** (wrong or fuzzy, *plus the corrected line* — this doubles as the pre-built `/drill` list) · **Watch** (coach-level patterns, not content). Spec written into the roadmap's *How a session runs* section. Rule: the block gets written even when the section is unfinished — a partial block beats a missing one.
2. **The 7-day map's day assignment was overridden on day 2.** The map put §1 on Sun 08-10 and §2+§3.A–B on Mon 08-11, but 08-10 went to building the track, not walking it. §1 was run today instead of §2. The sprint is now ~1 day behind the written map and §2 must compress into Tuesday.
3. **Standing teaching instruction added:** before teaching an `api` unit from zero, check whether Reese has already *operated* it and merely lacks the vocabulary. §1 demonstrated the failure mode in both directions — he couldn't define ASGI, but already had the "CPU work leaves the request path, that's what Celery does in CreatorClip" answer and didn't recognize it as a Section 1 answer.

**Why:**

- **(1)** This track is taught from zero under a hard clock, and its specific failure mode is marking a unit `[x]` off a confident-sounding explain-back that was actually 80% right. In the first session alone, four misconceptions survived answers that *sounded* correct — "WSGI is better for CPU-bound work," "bad ASGI degrades to WSGI" (it's strictly worse), "the ASGI connection is app-lifetime," "`await` groups coroutines." None would have been recoverable from a `[x]` and a summary. Reese proposed the notes page himself and asked that the convention be written down so future sessions follow it.
- **(2)** §1.2, §1.3, and §1.6 are the three `[A]`s that §4's JWT validation design and §8's PHI story rest on. Teaching auth-in-a-dependency (§3–§4) before dependency injection is owned inverts the build order; §2 is ~85 min and mostly `[B]`, so it's the cheaper thing to slide.
- **(3)** The gap analysis of 08-10 already split the JD into *recalibration* vs *acquisition*, and the 08-10 revision (below) correctly dropped that as a **teaching** directive. This is narrower and survives that: teach from zero regardless, but *source the worked example* from what he's already run, because the recall is free and the salience is real.

**Source / evidence:** the 2026-08-11 session log (`career/api-security-aws-prep/reflection_log/2026-08-11.md`) — Reese's proposal verbatim: *"You think adding a notes page at the end of each section is good? Like simply saying what I asked and understood and what tripped me up."* Currency claims in that session verified live against [FastAPI — Concurrency](https://fastapi.tiangolo.com/async/) and [FastAPI — Server Workers](https://fastapi.tiangolo.com/deployment/server-workers/) (the gunicorn worker-class recipe is absent from current docs; one uvicorn process per container is the stated container guidance).

**Date:** 2026-08-11

---

## 2026-08-10 (later same day) — The `api` track is taught from scratch with three depth bars, in chunks, with inline checks

**What changed** (revising the entry below, written hours earlier):

1. **The "recalibration vs acquisition" split is dropped as a teaching directive.** Every unit starts `[ ]` and is taught from zero, including FastAPI and CI/CD. The earlier analysis survives only as *which worked example to use* — where shipped code exists, the example is CreatorClip or CFO Agent instead of a toy.
2. **Three depth bars added to every unit**, with a minute budget: `[A]` BUILD IT ~30m (implement cold + name the failure mode) · `[B]` EXPLAIN IT ~15m (the decision, not internals) · `[C]` NAME IT ~5m. Roughly 15 / 20 / 15 units.
3. **Sections broken into named chunks** (`1.A`, `4.C`, …) of ~20–30 min, each one teaching loop.
4. **A scoped `⏱ TRACK ADDENDUM` block added to `.claude/commands/learn.md`**, overriding Steps 5, 6, and 7.5 for the `api` track only: chunk loop instead of single delivery; inline checks per chunk instead of one end-of-unit explain-back; one worksheet per **section** (~9) instead of per unit (~60).
5. **A third check format added — spot-the-bug**: a 3–8 line snippet with exactly one real vulnerability, named before being told. Required at least once per security section.
6. **`concept_queue.md` re-tiered** with the same bars; `[C]` units deliberately excluded from the `/sharpen` queue.
7. **The retired "client one-liner" worksheet requirement removed from `learn.md` Step 7.5**, which still mandated it despite the decision to drop it.

**Why:**

- **Reese's call, and it's the right one:** *"assume I am learning everything from scratch… the pipeline is best spent understanding the 'what' and 'how deep'."* Revision 1 was a checklist of topics, which silently defers the depth decision to whatever comes next in the file. Under a 7-day clock that is how the peak window gets spent on the wrong thing.
- **The bars exist because the arithmetic doesn't work.** Taught from scratch, the 11 sections price at ~19h teaching + ~9h building = **~28 hours against ~21 available.** Rationing was going to happen either way; the only choice was whether it happened deliberately or by running out of days. Stated consequences: §1–§7 and §10 taught properly; **§8 HIPAA and §9 CI/CD capped at `[B]`/`[C]`** (the JD's *Desired* column, not its requirements); §11 story-drafting moved to evenings; **Issue 8 is the designated cut, never Issue 7.**
- **On chunking and inline checks:** the existing `/learn` teaches a full unit then runs one explain-back. For material this dense, that puts every check at the point of weakest recall. Chunk-level checks are the testing effect applied at the right granularity — and they're phone-friendly, which matters for an ADHD brain under time pressure.
- **On spot-the-bug:** short answer proves you can describe a concept; a snippet with `options={"verify_signature": False}` in it proves you'd catch it in a code review. The second is what a security interview actually tests, and the format didn't exist in the system yet.
- **On the addendum being scoped and dated:** rewriting the shared `/learn` skill a week before an interview would disturb the `ai`, `py`, and `soft` tracks for no benefit. The block is explicitly marked for deletion on 2026-08-18.

**Source / evidence:** Reese's direction (2026-08-10); an exploration pass over `career/lesson_assignments/2026-06-22_llm-call-anatomy.py` (the reference template), `2026-07-20_zero-few-shot-role-prompting.py` (including its in-file COACH NOTES grading convention), and `learn.md` Steps 4–9 / `sharpen.md` / `drill.md`, to confirm the new formats match the house style rather than replacing it. Confirmed the house question mold running through all three skills — *why THIS over THAT · when it matters · what breaks if you get it wrong* — and built every check format on it. Depth-bar system, inline-vs-worksheet placement, and one-project-per-section confirmed with Reese via AskUserQuestion.

**Follow-ups owed 08-18:** delete the `⏱ TRACK ADDENDUM` block and the peak-window-default bullet from `learn.md`. Keep the spot-the-bug format if it proved useful — it generalizes to the `ai` and `py` tracks.

**Date:** 2026-08-10

---

## 2026-08-10 — Seven-day interview sprint: a fourth `/learn` track added, the AI YouTube Editor paused, the job-pipeline pivot temporarily suspended

**What changed:**

1. **New track — `career/api-security-aws-prep/`**, reachable via `/learn api` (also `apisec`, `interview`). Eleven sections covering FastAPI at depth, REST/OpenAPI-as-contract, OAuth2/OIDC/Okta, JWT validation, mTLS, the AWS platform/edge stack, API testing, HIPAA/PHI, CI/CD, a system-design set-piece, and honest positioning. Registered in the Step 0 routing table of `.claude/commands/learn.md`, which now reads "four curated curricula" and gives this track the peak window by default through 08-17.
2. **New build repo — `career/lesson_assignments/secure-api-lab`**, driven by `/issue-workflow` over 8 dependency-ordered issues, ending in a real ECS/ALB/ACM/WAF/CloudWatch deployment.
3. **🏈 AI YouTube Editor paused 08-10 → 08-17.** It had outranked the Weekly and Monthly blocks since 08-04; the interview sprint now outranks it.
4. **⚡ The 07-25 job-pipeline pivot is suspended for the sprint**, and reinstated 08-18.
5. **Skills Tracker notes corrected** in `CAREER_LOG.md` — FastAPI, REST API design, CI/CD concepts, GitHub Actions. Levels moved Gap → Building as a *factual correction*, not a mastery bump.

**Why:**

- A screening cleared for a backend role whose JD is a single coherent thing — secure async FastAPI, IdP integration, AWS edge, HIPAA — with the next round ~08-17 covering verbal Q&A, live coding, *and* system design. Seven days, ~3hr/day available.
- **The gap analysis split in two, and conflating the halves was the main risk.** A full-repo grep returned **zero mentions** of mTLS, Okta, OIDC, SAML, ECS, ALB, Route 53, API Gateway, ACM, Private CA, WAF, Shield, CloudWatch, or Swagger — genuine acquisition-from-zero. But FastAPI (~37k LOC in CreatorClip + CFO Agent), async (defended cold), OAuth2 (shipped, YouTube publishing), testing (1,774 test functions), and CI/CD (5+ workflows, auto-deploy on main) were all already in production **and all self-rated "Gap."** Those need rehearsal, not teaching. Half the sprint's value is not wasting peak windows re-learning things he already does.
- **On the paused Editor:** `agenda.md` budgeted ~18 usable days to NFL Week 1 and the repo had already been dark 6 days. The interview is a larger and more time-bound lever than the Editor, and the sprint's content (secure APIs, AWS, auth) serves the Cognizant role regardless of outcome — so it doesn't violate the 07-25 pivot's *intent* (mastery over scattershot applications) even though it suspends its letter. Coupled obligation: **message the lead** rather than going silent.
- **On the tracker correction and why levels only moved to Building:** `CAREER_LOG.md` Active Struggles carries a standing rule from 2026-06-22 — *"Bump tracker levels only as concepts are actually defended, not from resume evidence alone."* That rule was honored. What was fixed is that two notes were **factually false** ("haven't built with it"; "no hands-on experience"), and "Gap" asserts something untrue. Cold defense is scheduled 08-16; any bump past Building is earned there. The risk being mitigated is real and specific: walking into an interview and under-selling production experience because your own file told you it was a gap.
- **On the floor:** `habits/tracker.md:105` documents six all-or-nothing collapses — *"a 10 and a 0, and no median day."* A 7×3hr plan is precisely that shape, so every sprint day carries a ~45-minute floor version that counts as a completed day.

**Source / evidence:** the job description (transcribed verbatim in the track's Interview Intel section); two parallel repo-exploration agents (2026-08-10) producing the skills inventory and the zero-footprint grep; live web research the same day verifying every Currency Watch claim — [FastAPI's python-jose→PyJWT migration](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/), [OAuth 2.1 still at draft-15](https://oauth.net/2.1/), [ALB native JWT verification shipped 2025-11-12](https://aws.amazon.com/about-aws/whats-new/2025/11/application-load-balancer-jwt-verification/), [ALB mTLS passthrough vs verify modes](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/configuring-mtls-with-elb.html), [AWS Private CA $400/mo vs $50/mo short-lived](https://aws.amazon.com/private-ca/pricing/), and [Okta client-credentials/custom-auth-server requirements](https://developer.okta.com/docs/guides/implement-grant-type/clientcreds/main/). Scope decisions (real AWS deploy vs paper, separate repo, full Editor pause) confirmed with Reese via AskUserQuestion.

**Follow-ups owed 08-18:** reinstate the weekend rule and the 07-25 pivot; delete the peak-window-default bullet from `learn.md` Step 0; resolve or update the Active Struggles entry with the interview outcome; re-scope the Editor with the lead.

**Date:** 2026-08-10

---

## 2026-08-04 — Coaching posture flipped: mentor generates insight, not therapist draws it out

**What changed:** New root file **`COACHING.md`** — the Mentor Doctrine — now the governing posture for every coaching session and for ordinary conversation in this repo. The core rule: **every session must leave a read on the table**; a session that only asked questions and mirrored him back is a *failed* session. Defines the four insight moves (cross-time read with dates · named call · reframe · the thing he didn't ask about), how to deliver a read ("here's what I see — does that track?"), and the only three cases where holding beats reading (raw grief · explicit "let me just talk" · genuine ambiguity in the record).

Files edited to match:
- `CLAUDE.md` — new "Coaching Posture" section at the top, pointing at `COACHING.md`
- `reflect.md` — Step 2 is now **form a read before speaking**; deleted *"your job is to draw things out of the user, not present things to them"*, *"lead with listening, not analysis... make them feel heard, not assessed"*, *"only challenge when they're clearly being dishonest with themselves"*, and *"if a contradiction exists, ask about it gently and let them see it themselves."* "Reflective listening" dropped from the toolkit; new **Insight toolkit** added above the (now demoted) Question toolkit; steps renumbered (the file had two "Step 5"s)
- `weekly-review.md` — *"let them arrive at it themselves, don't present it like a finding"* → **present patterns as findings with dates attached**; challenge whenever the record supports it, not only on self-dishonesty
- `monthly-review.md` — *"ask about it gently — let them arrive at the honest read themselves"* → **say it plainly with the evidence**; minimum deliverable is one month-spanning cross-time read + one named call
- `checkin.md` — unchanged in length; gains a hard-capped **one-sentence** optional read, explicitly outranked by the re-entry rule and forbidden when it would land as criticism at 10:40pm

**Why:** Reese's call, opening this session: *"I want Claude to be like a person who is able to generate insight now rather than just 'hearing me out.'"* The audit confirmed the gap was real and was in the *mechanics*, not the identity — every skill already declared "you are a mentor, not a therapist" in its Tone section while the step-by-step instructions enforced textbook Rogerian practice (withhold conclusions, let the client discover it). Net effect: `/brutally-honest` was the only skill in the system permitted to state a finding, so the only two settings were *validate* and *audit with receipts*, with nothing in between. The doctrine fills that middle. Tone is explicitly unchanged — process praise, "and" not "but", cue-level habit diagnosis, gaps-are-data — the only change is that the coach now shows up with something.

**Source / evidence:** Reese's request, 2026-08-04. Offending lines quoted above were pulled verbatim from the pre-change files. New file: `COACHING.md`. Related: memory `feedback_mentoring_tone.md` (2026-04, established the mentor *tone*) — this decision supplies the missing *mechanics*.

---

## 2026-07-07 — `/learn new`: an on-demand mode (Reese names the topic)

**What changed:** Added a fourth `/learn` mode — **`/learn new <topic>`** (aliases `adhoc`, `work`, `just-in-time`) — where Reese supplies the topic himself instead of it coming from a curated roadmap. New home: `career/on-demand-learning/` (`summary.md` is a *ledger/index* of what's been learned on demand, not a pre-planned unit list; + `reflection_log/`). Same `/learn` rigor (research-first → probe → teach → explain-back → build-before-bank). **Adaptive** on two axes: technical topic → writes a `.py` worksheet in `lesson_assignments/` and may enter `concept_queue.md` for `/sharpen`; conceptual topic → no worksheet, bank by using it (like `soft`). At persist, the "roadmap update" is appending a ledger row, not ticking a `[ ]`. When a cluster of related topics forms, the mode offers to **graduate** it into its own full track (the precedent: soft-skills, created earlier today). `.claude/commands/learn.md` updated: intro, Step 0 table + adaptation bullet, Step 1 (skip roadmap scan), Step 8 (ledger append).

**Why:** Reese's request — work regularly hands him something new he must learn *before* he can use or add it, and he wanted that just-in-time learning **banked here** rather than lost. The three existing tracks are all pre-curated roadmaps; none had a slot for emergent, work-driven topics. This closes that gap without polluting the curated tracks, and the graduation path means a recurring on-demand topic can become a real curriculum when it earns it.

**Source / evidence:** Reese's request during the 2026-07-07 `/learn soft` session, immediately after the three-track restructure. Files: `.claude/commands/learn.md`, new `career/on-demand-learning/`.

---

## 2026-07-07 — `/learn` goes from two tracks to three; mid-python repurposed; soft-skills added

**What changed (three linked decisions):**
1. **`/learn` now drives THREE parallel tracks, not two.** Step 0 of `.claude/commands/learn.md` updated: `ai` (AI Engineering — master track), `py` (Python Mastery), and new `soft` (Senior Engineering — Soft Skills). Track selected by token; ASK-ONCE fallback now names all three.
2. **The mid-python track was repurposed, not deleted.** The specific mid-level Python role that seeded `career/mid-python-developer-prep/` ($115k FastAPI weather-data shop) **closed before it was filled.** Rather than discard the work, its purpose was re-pointed from "demolish this one interview" → "Python mastery underpinning the AI-eng path." The FastAPI/weather intel is retained as realistic practice material, not *the* target job. Summary header reframed; `/learn` table updated.
3. **New `soft` track is worksheet-exempt and does NOT use `concept_queue.md`.** Soft skills have no code to green-light, so Step 7.5's `.py` worksheet is skipped for this track; the Step 7 "build" becomes a **real interaction** (interview answer, Slack/PR message, design doc). They're not defended cold in `/sharpen` either — soft skills are deployed under real conditions. Roadmap lives at `career/senior-engineering-soft-skills/summary.md` (6 units, Larson/Reilly/Fournier/Orosz as the resource pool).

**Why:** (1+2) Reese's mid-level dev job closed, but he explicitly chose to preserve the prep rather than let the loss collapse the work — Python mastery is genuinely foundational for AI engineering, so the content's value survives the job. (3) He asked to make senior/soft-skills a full track ("just as important as everything else"). At ~1yr in, aiming $120k+, the social/communication layer is the differentiator on top of technical skill — and unlike an API it has no runnable-test artifact, so the machinery was adapted honestly rather than faked.

**Source / evidence:** Reese's request during the 2026-07-07 `/learn` session (Unit 1 — Scope of Impact, the first soft-skills unit). Files touched: `.claude/commands/learn.md`, `career/mid-python-developer-prep/summary.md`, new `career/senior-engineering-soft-skills/`.

---

## 2026-06-22 — `/learn` now leaves a solo worksheet (lesson assignments)

**What changed:** Every `/learn` session now produces a self-contained, runnable **lesson assignment** at `career/lesson_assignments/YYYY-MM-DD_<kebab-unit>.py` — a struggle-first worksheet Reese can re-do alone. Added as **Step 7.5** in `.claude/commands/learn.md`. Three parts: (1) a short soliloquy on the target, (2) tiny isolated coding exercises with boilerplate pre-filled (concept/flow over syntax) and **Claude pre-writes the assert-based tests** for red/green solo feedback, (3) concept questions with a stated requirement + a gated answer key. Reference template: `career/lesson_assignments/2026-06-22_llm-call-anatomy.py`.

**Cross-skill guardrail:** `/sharpen` and `/drill` were updated with an "inspiration, not a crutch" note — they may borrow *angles* from a worksheet but must never read its prompts verbatim or surface the answer key before cold recall. Cold defense stays cold.

**Why:** Reese asked for it — a conversational `/learn` evaporates once the chat scrolls away; a runnable worksheet with pre-written tests turns the lesson into repeatable, phone-friendly homework with built-in feedback, and preserves the struggle-first principle when he works solo. The worksheet hits the *other* facets of the unit (not the Step-7 build he already did), widening coverage of the same primitive.

**Source / evidence:** Reese's request (2026-06-22) during the §1.1 `/learn` session. First worksheet (`2026-06-22_llm-call-anatomy.py`) shipped as the template; his `llm_cost.py` build confirmed the unit landed.

**Date:** 2026-06-22

---

## 2026-06-22 — Learning system: concept-driven engine replaces course-driven curriculum

**What changed:** The AI Engineering Master Guide was demoted from a course-completion curriculum ("complete in order, no skipping") to a **reference / source-of-truth**. The primary daily learning engine is now `/sharpen` + `career/concept_queue.md` — concept-driven, struggle-first, tied to Reese's own shipped code, logged to `CAREER_LOG.md`, maintained by `/drill`. Courses are reframed as **gap-fillers pulled on demand**, not a syllabus.

**Specifically:**
- Master Guide gained a "How to Use This Guide" section; Phase 1 retitled to a "Course Library — gap-fillers, pulled on demand"; Learning Philosophy rewritten around the sharpen→build→bank→drill loop.
- `concept_queue.md` Notes hardened with the rule: *concepts pull resources; resources don't push concepts.* Syllabi may be mined for candidate concepts, but they enter the pool **unprioritized** — never transcribed wholesale into a completion checklist.
- `CLAUDE.md` ADHD Learning Protocol reconciled: "One active course / Pre-commit a project / Build before next lesson" replaced with a concept-driven primary engine + a non-negotiable build anchor ("build before you bank") + course rules scoped to gap-filler mode only.
- **Capstone preserved as dedicated** (not folded into autoclip). The build mandate stays explicit so concept-grilling doesn't become passive consumption with extra steps.

**Why:** Structured courses don't survive the ADHD motivation system — Reese abandons them mid-way. The concept-queue loop delivers immediate reward, phone-friendly access (Claude Code mobile), and always-visible progress in `CAREER_LOG.md`, while directly producing the thing that matters for the AI-consultant target: defensible "why THIS over THAT" judgment, not passive exposure.

**Source / evidence:** Reese's own proposal (2026-06-22) + the `/sharpen` skill and `concept_queue.md` shipped the same day (commits `100600d`, `896c3b6`). The main tradeoff considered: a full deletion of the guide would have dropped the capstone build mandate and North Star context — rejected in favor of demote-to-reference + keep-dedicated-capstone.

**Date:** 2026-06-22

---

## 2026-06-22 — Technical learning moves fully in-catalog: `/learn` skill + live-researched curriculum replace online courses

**What changed:** Built a third learning skill, **`/learn`** (`.claude/commands/learn.md`), the *acquisition-from-zero* front of the pipeline: `/learn` (acquire, researched live) → `/sharpen` (defend cold) → `/drill` (retain). It walks a new technical curriculum at **`readings/ai-engineering-curriculum/summary.md`** — a sequenced, tiered **skeleton** of ~60 units across 8 sections (Foundations, LangChain Core, Agents, LangGraph, RAG, MCP, Evals/Observability, Async/Production) plus the Tier-2 periphery. Online technical courses are **no longer taken**; their content was mined into the curriculum and the actual teaching is generated **live against current docs** each session, so it never goes stale.

**Specifically:**
- Curriculum is a skeleton (objectives + tier + source + currency flags), not pre-written lessons — per the earlier 2026-06-22 decision that pre-baked content goes stale.
- Added a **⚠ Currency Watch** section capturing the breaking changes live research surfaced: LangChain v1 (`create_agent` over `AgentExecutor`, `langchain-classic`, `system_prompt`, TypedDict state), MCP 2025-11-25 (SSE-as-transport deprecated, structured output, elicitation, tasks, OAuth 2.1), RAGAS collections API + metric renames, LangGraph v1 (`interrupt()`, durability modes, supervisor/swarm split out), prompt-eng 2026 (prefilling removed, adaptive thinking, over-prompting backfires).
- Wired the three-stage pipeline into the Master Guide ("How to Use"), `concept_queue.md` (pipeline position), and `CLAUDE.md` ADHD Protocol.
- Two ledgers kept distinct: curriculum tracks *acquisition*; concept_queue tracks *defense*; CAREER_LOG tracks *mastery + cadence*.

**Why:** Online courses don't survive the ADHD motivation system AND go stale fast (a 2024 course teaches deprecated patterns). Learning in-catalog with live research solves both: immediate-reward + phone-friendly + always-tracked, AND always-current. Reese's own framing: "the technical things can be completely learned through here, as long as everything is backed and researched live (which is also helpful so the courses aren't outdated)."

**Source / evidence:** Reese's proposal (2026-06-22) + 5 parallel research subagents that pulled the current syllabi/docs for Eden Marco LangChain/LangGraph, MCP Masterclass + spec, RAG-evals + RAGAS, LangChain Academy + LangGraph/LangSmith, and Anthropic prompt-eng — each returning current topics plus a "potentially outdated" delta. Those deltas became the Currency Watch. Design forks confirmed via AskUserQuestion: new `/learn` skill (not folded into `/sharpen`), skeleton-map (not pre-written), research real syllabi live (not docs-only).

**Date:** 2026-06-22
