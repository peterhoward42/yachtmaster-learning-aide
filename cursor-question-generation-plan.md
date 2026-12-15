# Cursor question-generation plan

## Goal

Add first-pass starter question files for *The Complete Yachtmaster*, 10th edition, from chapter 15 onward, using one fresh Cursor agent session per chapter. Chapter 15 is a pilot. Chapters 16–32 run only after that pilot is accepted.

## Brief

Write each bank for personal use. Roughly right is enough. A few wrong items are acceptable. Completeness is not required. The sets are not for anyone else.

The learner has Competent Crew, crewing experience, and has read this book. Chapters 1 and 2 are omitted on purpose. Do not generate them, and do not reteach that elementary material. Start at the chapter’s own subject.

Each file is topic-based. The chapter text is not available. Use the headings and first-pass counts in [cunliffe-coverage-model.md](cunliffe-coverage-model.md). Do not claim the questions reproduce Cunliffe’s treatment or cover the RYA syllabus. There is no obligation to hit the count by adding weak questions.

Follow the furniture of [questions/cunliffe-10e-c14-tidal-heights-questions.md](questions/cunliffe-10e-c14-tidal-heights-questions.md): edition and page span, short-session instructions, section labels from the coverage model, blank `**My answer:**` lines, and a short coverage note. Omit the answer key. No confidence ratings and no record of outcomes, per [question-shaping-guide.md](question-shaping-guide.md). Do not copy that file’s interleaving of question types.

Put every multiple-choice question first. These check individual facts. Put every short written question last: synthesis and situational what-ifs. They are harder, and they are attempted only after the multiple-choice block feels solid. Say that order in the file’s instructions, and group the suggested short sessions so the written questions form the final session.

Before saving, apply the design rules and the five review checks in README section 4 so the set is worth doing. Doubt about a question is not a reason to stop the phase.

## Execution model

- One fresh Cursor agent session per phase. The plan file is the source of truth.
- Sequential and fail-fast once the batch runner is started.
- Phase 1 is not part of the batch. Writing its file is not acceptance.
- Start the runner for phases 2–18 only after the user explicitly accepts chapter 15.
- No git commits or pushes.
- On success, the phase heading gains `— DONE`.
- Exit gates check that the file exists and is non-empty. They do not judge correctness or coverage.

## Phases

### 0. Write the batch runner — DONE

Copy the planning-phases runner into `scripts/run_phases.py`. Point it at this plan. Register phases 2–18 only, each with the exit gate below. Do not start the runner in this phase.

**Exit gate:** `scripts/run_phases.py` exists and `python3 scripts/run_phases.py --help` exits 0.

### 1. Chapter 15 — Tidal streams — DONE

Write [questions/cunliffe-10e-c15-tidal-streams-questions.md](questions/cunliffe-10e-c15-tidal-streams-questions.md) from coverage-model C15 (printed pages 143–149; 11 questions is the target). Then stop. Wait for the user to try the set.

**Exit gate:** `test -s questions/cunliffe-10e-c15-tidal-streams-questions.md`

### 2. Chapter 16 — Traditional navigational inputs — DONE

Write `questions/cunliffe-10e-c16-traditional-navigational-inputs-questions.md` from C16 (pages 150–161; target 18).

**Exit gate:** `test -s questions/cunliffe-10e-c16-traditional-navigational-inputs-questions.md`

### 3. Chapter 17 — The estimated position — DONE

Write `questions/cunliffe-10e-c17-the-estimated-position-questions.md` from C17 (pages 162–167; target 9).

**Exit gate:** `test -s questions/cunliffe-10e-c17-the-estimated-position-questions.md`

### 4. Chapter 18 — Classical position fixing — DONE

Write `questions/cunliffe-10e-c18-classical-position-fixing-questions.md` from C18 (pages 168–179; target 18).

**Exit gate:** `test -s questions/cunliffe-10e-c18-classical-position-fixing-questions.md`

### 5. Chapter 19 — Satellites and radar — DONE

Write `questions/cunliffe-10e-c19-satellites-and-radar-questions.md` from C19 (pages 180–199; target 30).

**Exit gate:** `test -s questions/cunliffe-10e-c19-satellites-and-radar-questions.md`

### 6. Chapter 20 — Course shaping — DONE

Write `questions/cunliffe-10e-c20-course-shaping-questions.md` from C20 (pages 200–206; target 11).

**Exit gate:** `test -s questions/cunliffe-10e-c20-course-shaping-questions.md`

### 7. Chapter 21 — Navigational strategy — DONE

Write `questions/cunliffe-10e-c21-navigational-strategy-questions.md` from C21 (pages 207–213; target 11).

**Exit gate:** `test -s questions/cunliffe-10e-c21-navigational-strategy-questions.md`

### 8. Chapter 22 — Passage planning — DONE

Write `questions/cunliffe-10e-c22-passage-planning-questions.md` from C22 (pages 214–221; target 16).

**Exit gate:** `test -s questions/cunliffe-10e-c22-passage-planning-questions.md`

### 9. Chapter 23 — Pilotage — DONE

Write `questions/cunliffe-10e-c23-pilotage-questions.md` from C23 (pages 222–229; target 12).

**Exit gate:** `test -s questions/cunliffe-10e-c23-pilotage-questions.md`

### 10. Chapter 24 — Passage navigation — DONE

Write `questions/cunliffe-10e-c24-passage-navigation-questions.md` from C24 (pages 230–239; target 15).

**Exit gate:** `test -s questions/cunliffe-10e-c24-passage-navigation-questions.md`

### 11. Chapter 25 — Domestics of a passage — DONE

Write `questions/cunliffe-10e-c25-domestics-of-a-passage-questions.md` from C25 (pages 240–243; target 7).

**Exit gate:** `test -s questions/cunliffe-10e-c25-domestics-of-a-passage-questions.md`

### 12. Chapter 26 — Fog — DONE

Write `questions/cunliffe-10e-c26-fog-questions.md` from C26 (pages 244–249; target 9).

**Exit gate:** `test -s questions/cunliffe-10e-c26-fog-questions.md`

### 13. Chapter 27 — Collision avoidance in poor visibility — DONE

Write `questions/cunliffe-10e-c27-collision-avoidance-in-poor-visibility-questions.md` from C27 (pages 250–263; target 21).

**Exit gate:** `test -s questions/cunliffe-10e-c27-collision-avoidance-in-poor-visibility-questions.md`

### 14. Chapter 28 — Tactics and navigation in heavy weather — DONE

Write `questions/cunliffe-10e-c28-tactics-and-navigation-in-heavy-weather-questions.md` from C28 (pages 264–268; target 8).

**Exit gate:** `test -s questions/cunliffe-10e-c28-tactics-and-navigation-in-heavy-weather-questions.md`

### 15. Chapter 29 — Damage control — DONE

Write `questions/cunliffe-10e-c29-damage-control-questions.md` from C29 (pages 269–278; target 15).

**Exit gate:** `test -s questions/cunliffe-10e-c29-damage-control-questions.md`

### 16. Chapter 30 — Emergencies — DONE

Write `questions/cunliffe-10e-c30-emergencies-questions.md` from C30 (pages 279–287; target 14).

**Exit gate:** `test -s questions/cunliffe-10e-c30-emergencies-questions.md`

### 17. Chapter 31 — Man overboard — DONE

Write `questions/cunliffe-10e-c31-man-overboard-questions.md` from C31 (pages 288–294; target 11).

**Exit gate:** `test -s questions/cunliffe-10e-c31-man-overboard-questions.md`

### 18. Chapter 32 — Weather — DONE

Write `questions/cunliffe-10e-c32-weather-questions.md` from C32 (pages 295–304; target 18).

**Exit gate:** `test -s questions/cunliffe-10e-c32-weather-questions.md`

## Out of scope

- Chapters 1 and 2, and any revision of chapters 3–14.
- A second review agent, unless the user asks for one after trying chapter 15.
- Answer keys, confidence ratings, scores, and mastery tracking.
- A study application, scheduling, or syllabus-coverage claims.
- Commits and pushes.
