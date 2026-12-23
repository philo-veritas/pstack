---
name: debug-hypothesis
description: Use when debugging any bug whose cause isn't obvious — wrong output, crash, flaky test, performance regression, "it works locally but not in CI" — and whenever a first fix attempt has failed. Runs an Observe → Hypothesize → Experiment → Conclude loop, so a fix is written only after evidence confirms the cause.
---

# Hypothesis-Driven Debugging

**Don't write fix code until evidence confirms the cause.** "I think I know
what it is" is a hypothesis: test it like the others.

Skip this for typos, missing imports, compiler messages that name the exact
problem, or a root cause you have already confirmed. If a fix attempt fails,
switch to this loop before trying another.

## 1. Observe

Separate what you know from what you assume.

- Reproduce the bug and capture the exact error or wrong output. If it can't
  be reproduced, record the conditions you tried; that is a finding.
- Reduce it to a minimal reproduction.
- Record the environment that matters: OS, runtime, dependencies, config.
- Note what does work. The bug lives on the boundary.

## 2. Hypothesize

List more than one plausible cause, so the favourite is compared against
alternatives. Consider data (wrong input, type, encoding), logic (condition,
off-by-one, ordering, race), environment (config, version, permissions) and
state (stale cache, leaked state, initialization order).

For each, write what supports it, what conflicts with it, and the smallest
test that could disprove it:

```markdown
### H1: Race condition in session middleware (testing first)
- Supports: only happens under concurrent requests
- Conflicts: none yet
- Test: add mutex around session read, check if bug disappears

### H2: Stale cache returning expired token
- Supports: works after restart
- Conflicts: cache TTL is 5min, bug appears within 30s
- Test: disable cache, reproduce
```

Test first the one with the best support and least conflict; break ties by
the cheapest test.

## 3. Experiment

Try to falsify the hypothesis, not to confirm it.

- Decide beforehand which result confirms it and which rejects it.
- Change one variable at a time, with diagnostic code only: logs, assertions,
  hardcoded values. A test that needs a large change means the hypothesis is
  too vague; split it.
- Record the result, including inconclusive ones, then revert the experiment.

## 4. Conclude

- **Confirmed:** state the root cause in one sentence, write the fix, and add
  a regression test that fails without it. Check that the original
  reproduction now passes.
- **Rejected:** record why, re-rank the rest against the new evidence, and
  test the next. If none are left, return to Observe.
- **A fix that didn't work** is a rejected hypothesis. Don't retry a variation
  of it or set aside the evidence against it.

Commit only if the user has asked for commits; keep fix and test together.

## Investigation log

If the first experiment doesn't settle it, keep observations, hypotheses and
results in a file, because context compaction can drop them. Use the project's
place for working notes, or `DEBUG.md` if it has none. Leave it out of commits
unless the user wants it kept, and give its path in your report.
