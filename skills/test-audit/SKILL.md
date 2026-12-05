---
name: test-audit
description: How to audit an existing test suite and cut the tests that add nothing, proving with mutation testing that the cut loses no protection. Covers the baseline numbers, sorting tests by test-design's waste list, the mutation check, merging copies into tables, skipped tests and the report. Use when a suite holds tests that seem to add nothing, or before trimming tests, alongside test-design and the language's testing skill.
---

# Test audit

An audit makes a suite smaller without making it weaker. It removes or
merges the tests that catch no fault the others miss, and proves it
with numbers taken before and after. What counts as waste is in
test-design; read it first. The commands for each language are in
`references/<language>.md`. Read `references/sources.md` only when
asked why a rule exists.

## Rules

- **Measure before cutting.** No test is removed on its name or its
  coverage alone: two tests on the same lines can check different
  things.
- **Mutation testing decides.** A cut is safe only if the suite still
  catches every planted fault it caught before.
- **Decision guards stay.** A test that guards a decision the developer
  made is kept, even when it catches nothing new.
- **Tests only.** The audit changes test files. A bug or a gap it finds
  goes on the board as its own task.
- **The developer approves the cut,** through pull requests small
  enough to read.

## Steps

1. **Take the baseline.** Record in the task notes: tests collected,
   tests skipped, lines of test code, lines of other code, run time,
   and the mutation run's faults caught, missed and timed out. Note
   tests that fail before any change and leave them out of every run.
2. **Sort the suite.** Go through each test file with test-design's
   list of tests that add nothing, and give every test a verdict with
   a one-line reason: keep, merge (into a table) or delete. A test that
   guards a decision the developer made is keep from the start. Tests
   with the same coverage as another are a hint to look closer, never
   a verdict.
3. **Check the cut.** Run the mutation tool with every merge and
   delete candidate left out. If it catches fewer faults than the
   baseline, find which left-out tests catch the lost ones (the kill
   map), and turn the fewest that cover them all back to keep. Repeat
   until the count matches the baseline.
4. **Merge copies into tables.** A kept test that is one of several
   copies becomes a row of one table-driven test, and the copies go.
   Run the mutation check again.
5. **Clear skipped tests.** A skipped test for a missing feature
   becomes a task on the board and leaves the suite. A known bug may
   stay as a strict expected failure that names its task.
6. **Report.** Put a before-and-after table in the task notes and in
   each pull request: tests, lines, run time, faults caught and missed.
   Add the count removed for each kind of waste. List the faults the
   suite still misses as gaps for a later task; the audit does not fill
   them.
7. **Open the pull requests.** Split the cut by test file to stay within
   the project's size limit, each with its own numbers.

## Gotchas

- A mutation run is only as good as its baseline: a test that fails or
  is flaky before any change makes every fault look caught.
- Tests that run the program in a subprocess may be invisible to the
  mutation tool. Check whether they still catch faults by hand before
  cutting them.
- The kill map for one lost fault runs the left-out tests against
  that fault alone. Leave out tests that fail without any fault, or
  they will appear to catch everything.
- Tools differ in whether a timed-out mutant counts as caught. Compare
  the timeout counts as well as the caught ones.
