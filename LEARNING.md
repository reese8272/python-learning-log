---
subject: Depth lane (work-driven learning)
key: life-log
privacy: public
status: active
created: 2026-11-30
progress_file: career/concept_queue.md
progress_format: checklist
notes_in: career/on-demand-learning/reflection_log/YYYY-MM-DD.md
bank_on: reask-or-build
build: worksheet
second_opinion: none
---
# LEARNING: life-log

Pointer file for the `/learn` skill (and its `drill` and `sharpen` modes). The method lives with
the skill; this file says how learning runs **in this repo** and where everything is kept. The
queue, the ledger and the logs stay where they already are.

**Resume point:** none owed. Since `/audit` #3 (2026-12-04) the AI Engineer list is a reference map: start from whatever paid work threw at him, and use the unit that covers it.

## How /learn behaves here

- **There is no active track and no track menu.** The four curricula are paused and are a reference
  shelf, not a backlog. Do not walk a roadmap. Un-pausing one is an `/audit` decision, never a
  mid-session one.
- **A bare `/learn` means `/learn new`** (`adhoc`, `work` and `just-in-time` mean the same). Ask what work threw at him: something he could not
  explain today. Teach that, researched live, tied to his own code, and logged in the on-demand
  ledger. If nothing surfaces, say so and run a drill instead.
- **There is no peak window.** A session runs whenever he
  opens it.
- **Order of value:** `sharpen` (defend cold) converts more than acquiring more; `drill` is the
  cheapest rep and the most neglected. When in doubt, drill.
- Anchor every idea to his real projects (the clip tool, the finance agent, `secure-api-lab`, the
  capstone, current work).

## Map

| What | Where |
|---|---|
| Queue to defend (`sharpen` picks the highest-priority unowned item; `[C]` units are never queued) | `career/concept_queue.md` |
| On-demand ledger (`new` appends a row: Date · Topic · Trigger · Bar · Banked · Notes) | `career/on-demand-learning/summary.md` |
| Session logs for on-demand topics | `career/on-demand-learning/reflection_log/YYYY-MM-DD.md` |
| Skills Tracker and Judgment Log (`drill` stamps Last Reviewed; `sharpen` adds a row with the this-over-that line, the context, Can Teach yes/no and Last Reviewed; bump a skill level only when it truly moved) | `career/CAREER_LOG.md` |
| Worksheets, one per section | `career/lesson_assignments/` (reference shape: `2026-06-22_llm-call-anatomy.py`) |
| Evidence base for the method | `career/helpful_notes_and_guides/Learning Science Protocol.md` |
| Which mode to use when | `career/helpful_notes_and_guides/Learning System Guide.md` |
| Reusable patterns | `career/patterns.md` |

### Paused catalogs (explicit tokens only)

A token still works as a one-off override. Say once that the track is paused before starting.

| Token | Track | Roadmap (units and their Learning notes blocks) | Session log | Worksheet name |
|---|---|---|---|---|
| `api`, `apisec`, `secapi` | Secure API Engineering | `career/secure-api-engineering/summary.md` | `career/secure-api-engineering/reflection_log/YYYY-MM-DD.md` | `apisec-<section>-<kebab>.py` |
| `ai`, `ai-eng` | AI Engineering | `readings/ai-engineering-curriculum/summary.md` | `readings/ai-engineering-curriculum/reflection_log/YYYY-MM-DD.md` | `YYYY-MM-DD_<kebab-unit>.py` |
| `py`, `python`, `mid-python` | Python Mastery | `career/mid-python-developer-prep/summary.md` | `career/mid-python-developer-prep/reflection_log/YYYY-MM-DD.md` | `mid-py-<section>-<kebab>.py` |
| `soft`, `senior`, `soft-skills` | Senior Engineering, Soft Skills | `career/senior-engineering-soft-skills/summary.md` | `career/senior-engineering-soft-skills/reflection_log/YYYY-MM-DD.md` | none (see below) |

## Session rules for this repo

- **Notes.** For an on-demand topic the Asked · Landed · Tripped · Watch block goes in that day's
  session log. For a catalog unit it is appended to the roadmap under that section, and the session
  log records the unit, the sources, how the checks went, the build, and a bolded
  **Stopped at: … Next step: …** line with the re-entry question already written. Add the roadmap's
  Entry Log line either way.
- **Currency.** Before teaching a catalog unit, read its ⚠ Currency Watch flag and the Currency
  Watch section at the top of that roadmap; say what a course would teach wrong.
- **Banking.** A session marks `[~]` only. `[x]` needs a clean cold re-ask in a later session or
  the worksheet running green.
- **On-demand (`new`).** He supplies the topic; if he gave none, ask. Set the bar by how deep the
  work needs it. Decide early whether it is technical (worksheet named `YYYY-MM-DD_<kebab-topic>.py`,
  and the concept may enter the queue) or conceptual (no worksheet; banked by using it). If a
  cluster of related topics forms, offer to graduate it into its own track.
- **`soft`.** The domain is people, not code: "his code" becomes his real situations, the bar is
  say-it-and-apply-it, there is no worksheet, and the build is a real interaction captured in the
  session log. Soft skills do not enter the queue.
- **Worksheets** are written per section, in the order soliloquy → concept questions → exercises →
  project, with pre-written tests under `if __name__ == "__main__"` and a gated answer key at the
  bottom. Where a track has a real project repo, the project part is that section's issue (for
  `api`: `career/lesson_assignments/secure-api-lab/docs/issues.md`).
- **Drill sources here:** unreviewed Tripped items first; then Judgment Log rows with Last Reviewed
  `-`; then Skills Tracker rows at "Building", "Can explain the what" or "Can explain the why" with
  the oldest review date; also the capture list. Known outstanding: sockets (missed twice as of
  2026-08-18).
- **System changes** (a new track, a renamed file, a different tracker) are not made in a session.
  They go to `PARKING.md` as one line and are decided at an `/audit`.

## Defect catalog for spot-the-bug

Pull the planted bug from the track's real failure modes, not generic ones.

- **`api`**: signature verification disabled · missing `aud`/`iss` check · algorithm confusion
  (`alg: none`, RS256→HS256) · a blocking call inside `async def` · a secret in a log line ·
  unbounded `response_model` leaking fields.
- **`ai`**: prompt injection via unsanitized retrieved context · unbounded context growth · no
  retry or timeout on an API call · a tool with an over-broad schema · chat history passed without
  truncation · an eval that grades on the training example.
- **`py`**: mutable default argument · N+1 query in a loop · a resource leaked by not using a
  context manager · a bare `except:` · mutation while iterating · a closure capturing a loop
  variable.

## Privacy: this repo is public

Generic concept wording only. Never write client file names, line numbers, code or gaps here.
Anchors and grading keys for units tied to client work stay with that work, outside this repo.
