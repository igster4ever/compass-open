# compass-open

OODA-open sub-skill for `/compass`, invoked by the router when `open_session = false`. Owns
Step 1 (OBSERVE) through Step 4 (lock). **Input:** `namespace`.

Rules that hold throughout: the script is the only write path for loop files; batch every check
into the screens below (never a prompt per check); 3–4 tightly scoped goals beat 6–8 broad ones.

**Compass owns the backlog; other planning skills work inside one goal.** Superpowers (or any
brainstorm/plan skill) never chooses the session's goals and never runs at Step 3. Its plan file is
the detail behind one goal or one backlog bullet: tick its checkboxes as tasks land, and never copy
its tasks or open questions into reality's Backlog.
Maintenance (code review, research, dream, SkillOpt, CLAUDE.md hygiene, skill opportunities)
never runs here: it is `/compass maintain`.

---

### Step 1 — OBSERVE

One read-only call:
```bash
~/.claude/skills/compass/scripts/compass.sh brief <namespace> --with-flags
```
Keep this command verbatim (the compass-pulse mod matches it to show ORIENT). It returns
`brief_markdown`, a reality summary, recent sessions S-1 to S-5, an **Advisory inputs** JSON
line, `code_context.md` when present, and the **Gate flags** JSON line (`orient-flags`). Run
`~/.claude/skills/compass/scripts/compass.sh expand-session <namespace> <session-id>` only for a
recent session that carry-forward depends on.

### Step 2 — ORIENT

Open with a 2–3 sentence situation frame as a blockquote before the `## 🧭 Compass` header: where
we are against intent, what the top learnings signal, any risk. Write it from the data, no hedging;
omit it on a first session or with fewer than 3 learnings.

Then show `brief_markdown` (flag every carry-forward and tactical backlog item as a goal
candidate), followed by:
```
**Drift / gaps:** <1–3 specific gaps between intent and reality>
(Fold any `⚠` line from the brief's `🔎 Ground` block into Drift / gaps.)
📁 Code context (last session): <code_context.md as-is, only when present>
🧰 Maintenance due: <the Gate flags `due` list> — `/compass maintain` when convenient.
```
Omit the maintenance line when `due` is empty. It is one line, never a prompt.

**Conditional advisories:** if any of `session_complexity.elevated` ·
`goal_stats.total_goals > 0 AND goal_stats.hit_rate < 70` · `reality_completeness.regression` ·
`exploration_ratio.low` · `reality_structure_warnings` non-empty holds in the Advisory inputs, load
`~/.claude/skills/compass/scripts/compass.sh prompt orient-brief-advisories --section "ORIENT brief — conditional advisory blocks"`
and append the matching blocks. None → load nothing.

Right after the brief, run silently `~/.claude/skills/compass/scripts/compass.sh surface-learnings <namespace>`.

### Step 2c — Reality validation

If `stale_bullet_count` is 0, skip. Otherwise run
`~/.claude/skills/compass/scripts/compass.sh auto-verify-reality <namespace>`: it stamps every bullet
it finds evidence for. Show its `screen_markdown` as is (nothing when it is empty). With
`manual_count` 0, go on to DECIDE. Otherwise wait for the answers: put every **Y** hash in one
`verify-reality <namespace> '<json array>'` call (Enter on a list with no "Never verified"
bullet → `verify-reality <namespace> --all-manual`); **N** → ask for the new text and queue a
`replace` op for close; **D** → queue a `remove` op for close. A "Never verified" bullet needs its
own answer. Do not go on to DECIDE until every manual bullet has one.

### Step 3 — DECIDE

Propose up to `suggested_goal_count.count` goals (default 4), grounded in the gaps, carry-forward
and tactical backlog. Each goal names an observable deliverable; rewrite any "look at /
investigate / work on" goal into one. Order by execution sequence (dependencies first, structural
before additive, riskier first) and add `*Order: <reason>*`. Tag each goal `E` (exploit) or `X`
(explore). One screen:

```
1. <goal> [E]
2. <goal> [X]
*Order: <reason>*
Enter to lock, or edit / reorder / retag (e.g. "2E", "drop 3", "add: <goal>").
```

### Step 4 — Lock and open

```bash
~/.claude/skills/compass/scripts/compass.sh open <namespace> '{"goals": [...], "goal_types": ["E", "X", ...]}'
```
Put the goals on the host's todo list as the top-level items (plan tasks, if any, nest under their
goal; they never replace it) and, as each goal lands, run
`~/.claude/skills/compass/scripts/compass.sh set-goal-status <namespace> '{"index": <0-based>, "done": true}'`.
If `seeded_count` > 0, say once: `🌱 Seeded <seeded_count> learning(s) from <seed_source>.`

Tally the screens that waited for a response, in one call:
```bash
~/.claude/skills/compass/scripts/compass.sh tally-prompt <namespace> open <screen>[,<screen>...]
```
Keys: `gate`, `orient`, `goals` (3).
`auto-verify-reality` tallies `stale` itself.

Confirm: `✓ Session open. Let's go.` This sub-skill is then done.
