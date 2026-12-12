# Iron Gate — gamified calisthenics hypertrophy app — SPEC v1.1

Single source of truth for the engine, the exercise library and the tests.
"Iron Gate" is a placeholder name. The app must not use names, logos or art from
"Solo Leveling", "Arise", "Ascend" or any other product.

Owner: Snow. Equipment: pull-up bar + gymnastic rings + bodyweight. Goal: hypertrophy.
Schedule: 3 sessions per week, each under 60 minutes. Returning after an 18-month layoff.

Every rule carries a basis label:
- **[E]** Evidence: a study tests this rule directly.
- **[I]** Inference: combined from studies that test nearby questions.
- **[D]** Design: research is silent; best guess.

---------------------------------------------------------------------------
## 1. Files

| File | Owner | Purpose |
|---|---|---|
| `SPEC.md` | Opus | This document |
| `src/engine.js` | Opus | Pure engine (no DOM, no Date.now, no Math.random) |
| `src/library.json` | Sonnet agent B | Exercise library (schema in §3) |
| `src/app.js`, `index.html` | Opus | UI |
| `tests/spec.test.js` | Sonnet agent A | Black-box tests from this SPEC only |

`src/engine.js` works in Node (`module.exports`) and in the browser (`window.GymEngine`).

---------------------------------------------------------------------------
## 2. Muscles, equipment, patterns

### 2.1 Muscle keys (exactly these 10)
`chest, back, shoulders, biceps, triceps, quads, hamstrings, glutes, calves, abs`
(`shoulders` = front + side + rear delts combined. `back` = lats + upper back.)

### 2.2 Equipment keys (exactly these 7)
`bar` (pull-up bar), `rings`, `floor`, `wall`, `step` (stair/box edge), `chair` (sturdy chair/bench/box), `anchor` (something to hook feet under).
`floor` and `wall` are always available.

### 2.3 Movement patterns (exactly these 12 ids)

| id | muscles (weight) | kind | antagonists |
|---|---|---|---|
| `vertical_pull` | back 1, biceps 0.5 | compound | vertical_push, overhead_push |
| `horizontal_pull` | back 1, biceps 0.5, shoulders 0.5 | compound | horizontal_push, overhead_push |
| `vertical_push` (dips) | chest 1, triceps 1, shoulders 0.5 | compound | vertical_pull |
| `horizontal_push` | chest 1, triceps 0.5, shoulders 0.5 | compound | horizontal_pull |
| `overhead_push` | shoulders 1, triceps 0.5 | compound | vertical_pull, horizontal_pull |
| `biceps_iso` | biceps 1 | isolation | triceps_iso |
| `triceps_iso` | triceps 1 | isolation | biceps_iso |
| `squat` | quads 1, glutes 0.5 | compound | leg_curl |
| `hip_extension` | glutes 1, hamstrings 0.5 | compound | (none) |
| `leg_curl` | hamstrings 1 | isolation | squat |
| `calves` | calves 1 | isolation | (none) |
| `core` | abs 1 | isolation | (none) |

The muscle map is per **pattern**; every exercise in the pattern shares it.
A muscle with weight 1 is a **primary** muscle of that pattern.
`calibrationSafe` patterns (a set to failure cannot make the user fall or drop):
`horizontal_pull, horizontal_push, biceps_iso, triceps_iso, squat, hip_extension, calves`.

Antagonist list is symmetric where both sides list each other; the engine only pairs
two patterns if **each** lists the other OR one lists the other (either direction is enough).

---------------------------------------------------------------------------
## 3. Library schema (`src/library.json`)

```json
{
  "version": 1,
  "muscles": ["chest","back","shoulders","biceps","triceps","quads","hamstrings","glutes","calves","abs"],
  "equipment": ["bar","rings","floor","wall","step","chair","anchor"],
  "patterns": [
    {
      "id": "horizontal_push",
      "name": "Push-up ladder",
      "kind": "compound",
      "muscles": {"chest": 1, "triceps": 0.5, "shoulders": 0.5},
      "antagonists": ["horizontal_pull"],
      "calibrationSafe": true,
      "tiers": [
        {
          "tier": 1,
          "stepRatio": null,
          "exercises": [
            {
              "id": "incline_pushup",
              "name": "Incline push-up",
              "equipment": ["floor", "chair"],
              "unilateral": false,
              "lengthened": false,
              "cues": ["Hands on chair edge, body in one line", "Chest to the edge, full lockout"]
            }
          ]
        }
      ]
    }
  ]
}
```

Rules for the library:
- `tiers` ordered easiest → hardest, `tier` numbers 1..n with no gaps. Each pattern has 5–9 tiers.
- `stepRatio` (tier ≥ 2): expected reps-to-failure on this tier ÷ reps-to-failure on the previous tier
  for the same person, a number in (0.3, 0.95). Tier 1 has `null`.
- Exercises in the same tier are **alternates** of equal difficulty (±1–2 reps). 1–3 per tier.
- `equipment`: every listed item is required. Exercise ids are unique across the library (snake_case).
- `unilateral: true` → reps are logged per side; one set = both sides.
- `lengthened: true` → the variation emphasizes the stretched position (deficit, deep ring dip, Bulgarian split squat, etc.).
- `cues`: 1–3 short strings, each ≤ 80 characters.
- Every exercise must be trainable for 8–20 reps for someone at that tier (dynamic reps only, no timed holds).
- With equipment `bar, rings, floor, wall, step, chair` (no `anchor`), every pattern must have at least 4 usable tiers.

---------------------------------------------------------------------------
## 4. Configuration constants (`GymEngine.CONFIG`)

| Key | Value | Basis |
|---|---|---|
| REP_MIN / REP_MAX | 8 / 20 | [I] 6–15RM or 15–40 reps near failure both work (Iversen 2021); 20 cap keeps session < 60 min [D] |
| RIR_SET | 2 | target RIR for every set except the last of an exercise [E] Refalo 2023/2024 |
| RIR_LAST | 1 | target RIR for the last set of an exercise |
| RIR_EASY | 3 | target RIR for all sets in the first microcycle after a deload [I] 2025 RIR1-4 trial (lower session RPE, same growth) and in deload microcycles [E] Bell 2023 consensus |
| RIR_BIAS_DEFAULT | 1 | true RIR = logged RIR + bias until calibration exists [E] Halperin 2022 (under-predict ~0.95 reps) |
| BIAS_ALPHA | 0.5 | EWMA weight for new calibration errors [D] |
| EWMA_ALPHA | 0.5 | capacity smoothing toward a higher observation [D] (MyFit-style weighting) |
| LOW_READINESS_WEIGHT | 0.5 | multiplier on EWMA_ALPHA on low-readiness days [D] |
| DELOAD_WEIGHT | 0.5 | multiplier on EWMA_ALPHA in deload microcycles [D] |
| NOISE | 0.10 | relative drop treated as noise [I] between-day rep CV > 10% |
| SET_FATIGUE | 0.92 | expected fresh-capacity fraction per later set: set k capacity = C × 0.92^(k−1) [D] |
| MAX_SETS_PER_EXERCISE | 5 | per pattern per session [I] Krieger 2010: 2–3 vs 4–6 sets/exercise no sig. diff |
| START_WEEKLY_SETS | 10 | weekly target per enabled muscle at start [I] > 9 sets/week favorable (Schoenfeld 2017) |
| RAMP_STEP / RAMP_EVERY | 2 / 2 | +2 weekly sets every 2 completed build microcycles [I] Enes 2023/2024 |
| VOLUME_CAP | 20 | weekly sets per muscle [E] Baz-Valle 2022 (12–20 vs > 20 no diff) |
| MAINT_FRACTION | 1/3 (age < 60), 1/2 (age ≥ 60) | non-focus muscles in a focus mesocycle [E] Bickel 2011 (young kept size at 1/3 and 1/9; 60–75 did not) |
| MAINT_FLOOR | 3 | weekly sets, minimum for an enabled muscle [D] |
| SEC_PER_REP | 3 | duration model [D] |
| SETUP_SEC | 10 | per set [D] |
| REST_SEC | 90 | after every straight set and after every superset round [E] Singer 2024 (> 60 s small benefit, no diff > 90 s) |
| PAIR_TRANSITION_SEC | 15 | between A and B in a superset round [D] |
| DROP_TRANSITION_SEC | 10 | before a drop extension [D] |
| WARMUP_MIN | 5 | fixed warm-up in every option [D] |
| SESSION_CAP_MIN | 60 | every quest option must be ≤ 60 min when possible |
| SHORT_OPTION_MAX_MIN | 35 | at least one option ≤ 35 min when possible |
| RAMP_TIME_LIMIT_MIN | 50 | ramp refused if the shortest option of a session would exceed this [D] |
| MIN_PATTERN_SETS / MIN_PATTERN_FLOOR_TARGET | 2 / 6 | allocation floor, see §5.7 [D] |
| DELOAD_SET_FACTOR | 0.5 | deload sets = ceil(normal × 0.5) [D] within Bell 2023 consensus |
| STALL_MUSCLES_FOR_DELOAD | 3 | distinct primary muscles with a cut in one microcycle → reactive deload [D] |
| READINESS_LOW | 2.5 | readiness average ≤ this = low-readiness session [D] |
| READINESS_DELOAD | 2.0 | microcycle readiness average ≤ this (≥ 2 rated sessions) → reactive deload [D] |
| MICRO_SESSIONS | 3 | sessions per microcycle ("week") |
| MICRO_MAX_DAYS | 9 | an unfinished microcycle closes after 9 days [D] |
| BUILD_WEEKS_DEFAULT | 5 | allowed 4–6 [D] sources disagree on length; periodization does not change hypertrophy [E] Moesgaard 2022 |
| CARRY_MAX | 2 | max carried sets per pattern into the next session of the same microcycle [D] |
| XP_SESSION / XP_PER_LOGGED_SET / XP_CALIBRATION / XP_SIDE_QUEST / XP_MICRO_COMPLETE | 100 / 5 / 30 / 15 / 50 | game design |

Level from XP: cumulative XP needed to reach level n is `50 × n × (n − 1)` (level 1 at 0 XP, level 2 at 100, level 3 at 300, level 4 at 600 …).

---------------------------------------------------------------------------
## 5. Engine rules

### 5.1 Capacity
- Each pattern has a current `tier`, a capacity `C` (estimated fresh reps to failure on the current tier, bias-corrected), and `lastTargets` (array of per-set rep targets last prescribed, or null).
- **Corrected RIR** = max(0, logged RIR + `calibration.bias`). Bias starts at RIR_BIAS_DEFAULT (1).
- **Session observation** for a pattern: `obs = max over logged non-drop sets k of (reps_k + correctedRIR_k) / SET_FATIGUE^(k−1)`.
  For a calibration set use `reps + extraReps` (true failure, no bias) in place of reps + correctedRIR.

### 5.2 Targets for the next session
For n sets of a pattern, set k gets RIR_k = RIR_SET (k < n) or RIR_LAST (k = n).
In the first microcycle after a deload, and in deload microcycles, every RIR_k = RIR_EASY.
- `raw_k = round(C × SET_FATIGUE^(k−1) − RIR_k)`
- **Step cap [D, Snow's rule: max one step up per session]**: if `lastTargets[k]` exists for this tier, `target_k = min(raw_k, lastTargets[k] + 1)`.
- Clamp `target_k` to at most REP_MAX and at least 3.
- A drop extension (see 5.6) target = `max(5, round((C / stepRatio_current) × 0.6 − 1))` [D].

### 5.3 Session outcome per pattern (build microcycles)
Let `E = C` before the session.
- **up**: `obs ≥ E` → `C = E + EWMA_ALPHA × w × (obs − E)`, w = 1 (×0.5 if low readiness). `pendingLow = null`.
- **hold**: `E × (1 − NOISE) ≤ obs < E` → C unchanged. `pendingLow = null`. Targets for next session stay equal to this session's targets.
- **below**: `obs < E × (1 − NOISE)`
  - if `pendingLow == null` → set `pendingLow = obs`, C unchanged, targets unchanged (**hold once**) [I].
  - else (second consecutive below for this pattern) → **cut**: `C = (pendingLow + obs) / 2`, `pendingLow = null`, `lastTargets = null` (targets recomputed from new C). Record a cut for this pattern's primary muscles in the current microcycle.
- A low-readiness session still produces below flags.
- After a cut, if `raw_1 < REP_MIN − 2` (i.e. < 6) and tier > 1 → **tier down**: `C = C / stepRatio(old tier)`, tier − 1, `lastTargets = null`.
- **Tier up**: if every prescribed target of the pattern this session was REP_MAX and every non-drop set reached ≥ REP_MAX reps → next session uses tier + 1, `C = C × stepRatio(new tier)`, `lastTargets = null`, `pendingLow = null` [I] Plotkin 2022 (rep progression ≈ load progression for growth).
- Only one change of tier per session.

### 5.4 Deload microcycles
- Sets per pattern = ceil(normal × 0.5). All RIR targets = RIR_EASY. No drop sets. No calibration set.
- Outcome: only **up** is applied, with w = DELOAD_WEIGHT. No below flags, no cuts, no tier changes.

### 5.5 Calibration (RIR accuracy) [E] Halperin 2022, Steele 2017
- One calibration set per non-deload microcycle: the **last set of the first calibrationSafe pattern** in session 1 of the microcycle.
- The user does the target reps, logs `predictedRir`, then continues to failure and logs `extraReps`.
- `error = extraReps − predictedRir`. First calibration: `bias = error`. After that: `bias = bias + BIAS_ALPHA × (error − bias)`.

### 5.6 Quest options (daily quest)
`generateQuests` returns exactly **3 options** for the next session.
- All 3 options contain the **same counted sets per pattern** (therefore the same counted sets per muscle).
- Options differ only in technique (straight / superset / drop) and in which same-tier alternate is used.
- **Superset**: two patterns that are antagonists. Rounds: A set → 15 s → B set → 90 s rest. Never pair two patterns that share a primary muscle. [E] Weakley/meta-analysis: agonist–antagonist supersets keep volume; similar-biomechanical supersets lose volume.
- **Drop (mechanical)**: needs ≥ 2 counted sets and tier ≥ 2 with a usable lower-tier exercise. The last counted set is a set on the current tier followed (10 s) by an extension on the next-lower tier to RIR 1. The extension counts as **1 set** [D]; so a pattern with n counted sets under drop = (n − 1) main sets + 1 extension. Not in deload. [E] Sødal 2023 (drop ≈ traditional hypertrophy, less time).
- **Order**: focus patterns first, then compounds, then isolation. A superset block sits at the position of its earlier member. [I] Nunes 2021: order changes strength, not size.
- **Duration** (seconds) = WARMUP_MIN×60 + Σ blocks.
  - work(reps, unilateral) = SETUP_SEC + reps × SEC_PER_REP × (unilateral ? 2 : 1)
  - straight block, n sets: Σ (work_k + REST_SEC)
  - superset block: each round = workA + PAIR_TRANSITION_SEC + workB + REST_SEC; extra rounds of the longer side = work + REST_SEC
  - drop extension adds DROP_TRANSITION_SEC + work(extension reps); no extra rest.
- Generation (seeded by `dateKey` + session number, deterministic):
  - Option "short": supersets wherever possible, drop on every eligible non-superset block.
  - Two other options: random technique per block; all 3 options must differ in technique layout or alternates.
  - Every option ≤ SESSION_CAP_MIN when possible (convert blocks to supersets until it fits); at least one ≤ SHORT_OPTION_MAX_MIN when possible. The option with the lowest duration gets `short: true`.
- Each option: `{ id, label, durationMin, short, blocks: [...], countedSets: {patternId: n}, muscleSets: {muscle: number} }`.
- Block: `{ type: 'straight'|'superset'|'drop', items: [ { patternId, exerciseId, tier, sets: [ { setIndex, targetReps, targetRir, calibration: bool } ], drop: null | { exerciseId, tier, targetReps, targetRir } } ] }`.
- `muscleSets[m] = Σ over patterns countedSets[p] × weight(p, m)`.

### 5.7 Weekly volume and the plan
- `volume.base[m]` starts at START_WEEKLY_SETS for every enabled muscle; 0 for a disabled muscle.
- Weekly targets T[m]:
  - mesocycle with no focus: `T[m] = base[m]`
  - focus mesocycle: focus muscle → `focusW[m]` (starts at `base[m]` when the mesocycle starts); other enabled muscle → `max(MAINT_FLOOR, round(base[m] × MAINT_FRACTION))`.
- **Pattern allocation (primary-first, v1.1)** [D]: usable patterns = patterns with ≥ 1 usable exercise on the current tier. Deficit d_m = T[m] − Σ_p x_p × w_pm (secondary sets count 0.5).
  1. Every usable **compound** pattern with a primary muscle whose T ≥ 6 starts at x_p = 2 (variety and ≥ 2 sessions).
  2. For muscles in the order back, chest, quads, glutes, hamstrings, shoulders, triceps, biceps, calves, abs: while d_m > 0.25, add 1 set to the pattern where m is primary with the fewest sets so far (tie → compound → id order), each x_p ≤ 3 × MAX_SETS_PER_EXERCISE.
  3. Any pattern with exactly 1 weekly set is raised to 2.
  (v1.0 used a pure greedy cover. The simulation showed that it skipped pull-ups, push-ups and pike push-ups because dips and rows gave secondary credit. v1.1 fixes this.)
- **Session split**: x_p spread over the 3 sessions as evenly as possible (≤ MAX_SETS_PER_EXERCISE per session); remainders go to the session with the fewest total sets.
- **Ramp** (every RAMP_EVERY completed build microcycles): eligible muscles = focus muscles in a focus mesocycle, else all enabled muscles. A muscle ramps by +RAMP_STEP (cap VOLUME_CAP) if, over those microcycles, it had no cut and the sum of rank-progress change of its primary patterns is > 0. The ramp is **refused** (event `timeCap`) if, after the ramp, the shortest option of any session would exceed RAMP_TIME_LIMIT_MIN (50) [D]. (v1.0 used 45; with 10 muscles at 10 sets the shortest option is already about 45 minutes, so no ramp could ever happen.)
- **Carry**: skipped prescribed sets of a pattern are added to the same pattern in the next session of the same microcycle (≤ CARRY_MAX). Never carried across microcycles. A missed session is never made up. (v1.1) Carry is trimmed, largest first, until the shortest option of that session is ≤ SESSION_CAP_MIN [D].

### 5.8 Microcycles and mesocycles
- A microcycle completes when MICRO_SESSIONS sessions are logged, or (checked by `closeStaleMicrocycle`) when > MICRO_MAX_DAYS days have passed since its start.
- On completion: +XP_MICRO_COMPLETE if all 3 sessions were logged; streak +1 (else streak = 0).
- Build microcycle completed → `meso.week += 1`. Then, in order:
  1. Reactive deload check: cuts in this microcycle cover ≥ STALL_MUSCLES_FOR_DELOAD distinct primary muscles, OR ≥ 2 rated sessions with mean readiness ≤ READINESS_DELOAD → next microcycle is a deload (`meso.reactive = true`).
  2. Else if `meso.week ≥ meso.buildWeeks` → next microcycle is a deload (planned).
  3. Else ramp check when `meso.week % RAMP_EVERY == 0`.
- Deload microcycle completed → mesocycle ends; `pendingMesoStart = true`. The UI must call `startNextMeso` before new quests.
- `startNextMeso(state, lib, { focus, buildWeeks })`: focus = 0–2 enabled muscles; **mesocycle 1 never has focus** and mesocycle ≥ 2 may. First microcycle of the new mesocycle uses RIR_EASY (`meso.postDeload = true`).
- First session ever (and after `requestRetest`) is the **placement test**.

### 5.9 Placement test [I]
- One set to failure per usable pattern on a tier the user picks (UI suggests tier 2, or tier 1 if tier 2 is unusable).
- `C = reps`. While `C > REP_MAX + 3` and a usable higher tier exists: tier + 1, `C = C × stepRatio`. While `C < REP_MIN − 2` and tier > 1: `C = C / stepRatio(current)`, tier − 1.
- Sets rank baseline, plans microcycle 1, `needsPlacement = false`.

### 5.10 Readiness [I weak evidence]
Optional per session: sleep, soreness, fatigue, stress, each 1–5 where **5 = best**. Mean ≤ READINESS_LOW → low-readiness session: UI suggests the short option; EWMA weight × LOW_READINESS_WEIGHT. Readiness never lowers targets directly; its only effect is that a capacity increase on a low-readiness day counts at half weight (v1.1 wording fix, raised by the test agent).

### 5.11 Game layer
- XP per session = XP_SESSION + XP_PER_LOGGED_SET × (sets with reps and RIR logged, not skipped) + XP_CALIBRATION (if a calibration set was logged) + XP_SIDE_QUEST × side quests done. **XP never depends on rep counts.**
- Rank progress p for a pattern = `(tierIndex0 + min(C, REP_MAX)/REP_MAX) / nTiers` where tierIndex0 = tier − 1 and nTiers = number of tiers in the library pattern. Ranks: E < 0.15 ≤ D < 0.30 ≤ C < 0.45 ≤ B < 0.60 ≤ A < 0.80 ≤ S.
- Overall rank = rank of the mean p over usable patterns.
- Because C never drops on a single bad session, a single bad session cannot lower any rank.
- Side quests: 3 per day from a fixed pool, seeded by dateKey, identical for all options; optional; no effect on volume.

---------------------------------------------------------------------------
## 6. Engine API (`GymEngine`)

All functions are pure: they return new objects and never mutate inputs. Dates are `dateKey` strings `YYYY-MM-DD`.

```
CONFIG
validateLibrary(lib) -> { ok: boolean, errors: string[] }
createState({ name, age, equipment, enabledMuscles, buildWeeks }, lib) -> state
usablePatterns(state, lib) -> patternId[]
placementPlan(state, lib) -> [{ patternId, suggestedTier, exercises: [{id, name, tier}] }]
applyPlacement(state, lib, { dateKey, results: [{ patternId, exerciseId, reps }] }) -> { state, events }
generateQuests(state, lib, { dateKey }) -> option[3]          // throws if needsPlacement or pendingMesoStart
logSession(state, lib, sessionLog) -> { state, events }
closeStaleMicrocycle(state, lib, { dateKey }) -> { state, events }
startNextMeso(state, lib, { focus, buildWeeks }) -> state
requestRetest(state) -> state
sideQuests(dateKey) -> [{ id, title, xp }]
patternProgress(state, lib, patternId) -> number in [0,1]
rankFromProgress(p) -> 'E'|'D'|'C'|'B'|'A'|'S'
levelFromXp(xp) -> integer >= 1
xpForLevel(n) -> integer
weeklyTargets(state, lib) -> { muscle: number }
exportState(state) -> string (JSON)
importState(json) -> state                                    // throws on wrong schemaVersion / bad JSON
```

`sessionLog`:
```
{
  dateKey: 'YYYY-MM-DD',
  optionId: string,
  readiness: { sleep, soreness, fatigue, stress } | null,
  sets: [ { patternId, exerciseId, setIndex, reps, rir, isDrop: false,
            calibration: null | { predictedRir, extraReps }, skipped: false } ],
  sideQuests: [id, ...]
}
```
`setIndex` is 1-based within the pattern. A drop extension is logged with `isDrop: true` and the same `setIndex` as the main set it follows.

`events`: array of `{ type, ... }` with types: `up, hold, below, cut, tierUp, tierDown, rankUp, rankDown, xp, levelUp, calibration, microComplete, deloadNext, mesoComplete, ramp, timeCap, placement`.

Public state fields (others are private):
```
state.schemaVersion            1
state.profile                  { name, age, equipment, enabledMuscles, buildWeeks }
state.xp, state.level
state.streak
state.needsPlacement           boolean
state.pendingMesoStart         boolean
state.calibration              { bias, samples }
state.patterns[pid]            { tier, exerciseId, C, pendingLow, lastTargets }
state.volume                   { base: {m}, focusW: {m} }
state.meso                     { index, focus, buildWeeks, week, phase: 'build'|'deload', postDeload, reactive }
state.micro                    { index, startDate, sessionsDone, deload: boolean, carry: {pid: n} }
state.log                      array of logged sessions (placement tests are kept in state.placements)
```
