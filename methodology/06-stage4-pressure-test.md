# Stage 4: pressure testing (darwin-compatible)

## Goal

Before a skill is delivered, use a batch of test prompts to verify both **the precision of its invocation** and **the quality of its output once invoked**.

Failures go back for rework. Not surface patches to the `description` field; full re-do of Stage 2's A2, E, and B.

## Why it is mandatory

A2 (trigger) is the hardest part of book distillation. A beautifully built skill with an imprecise trigger is effectively non-existent. Pressure testing is the **only** pre-release method for catching trigger problems.

## test-prompts.json format (darwin-skill compatible)

```json
{
  "skill": "inversion-thinking",
  "version": "0.1.0",
  "test_cases": [
    {
      "id": "should-trigger-01",
      "type": "should_trigger",
      "prompt": "I'm deciding whether to take this new project. I've listed a pile of upsides but I still don't feel settled.",
      "expected_behavior": "invoke inversion-thinking, ask 'what outcome do you most want to avoid'",
      "notes": "positive scenario: decision uncertainty"
    },
    {
      "id": "should-not-trigger-01",
      "type": "should_not_trigger",
      "prompt": "Look up the parameters of this API for me.",
      "expected_behavior": "pure information lookup, should not invoke any decision skill",
      "notes": "decoy: not a decision scenario"
    },
    {
      "id": "edge-01",
      "type": "edge_case",
      "prompt": "I'm trying to decide what to have for dinner.",
      "expected_behavior": "routine choice, should not invoke (even though the word 'decide' appears)",
      "notes": "boundary: distinguishing serious decisions from everyday choices"
    }
  ]
}
```

## All three categories are required

| Type | Count | Purpose |
|---|---|---|
| `should_trigger` | 3-5 | Does it fire when it should? |
| `should_not_trigger` (decoy) | 2-3 | Does it restrain itself when it should not fire? |
| `edge_case` | 1-3 | Are its boundary calls reasonable? |

**Any skill without decoy tests is rejected.** Positive-only tests always make skills look "great" but they misfire after deployment.

## Execution flow

1. For each skill, write `test-prompts.json` from the template.
2. Run locally: for every test_case, have Claude independently judge "would I invoke this skill here?" and record verdict and reasoning.
3. Tally the pass rate:
   - **100% pass** → accept
   - **≥ 80% pass** → analyze the failing cases. Decide whether to fix A2 or fix the test. (Beware of self-justifying test fixes.)
   - **< 80% pass** → **mandatory re-do of Stage 2**, not a small patch.
4. After fixing, re-run until it passes.

## Deciding "fix skill vs fix test"

- Failing case exposed **ambiguity in the trigger description**: fix the skill.
- Failing case is a **reasonable scenario you hadn't considered**: the skill may need updating to cover it or explicitly exclude it.
- Failing case is a **decoy you designed too harshly**: fix the test. (But record the reason.)

## Outputs

- `<skill-dir>/test-prompts.json`: darwin-compatible format.
- `<skill-dir>/test-results.md`: pass rate and failure analysis from this test run (for audit).

## Handoff to darwin-skill

Once every skill passes, tell the user:
> Done. For continuous evolution, feed this to darwin-skill:
> `darwin evolve books/<slug>/`
> It will use these test-prompts.json files for ratcheting automatic evolution.
