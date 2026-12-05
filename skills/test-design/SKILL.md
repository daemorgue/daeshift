---
name: test-design
description: Rules for choosing and writing tests in any language, covering what earns a test, finding cases from partitions and boundaries, the kinds of test that add nothing, planning tests, table-driven tests and judging a suite by mutation testing. Use when planning, writing or reviewing tests, alongside the language's testing skill (such as bash-testing). To cut back an existing suite, use test-audit.
---

# Test design

A test earns its place by catching a mistake no other test catches.
Every test is code someone must read, run and keep working, so test as
little as possible to reach real confidence, and no less. The tools for
each language (bats, pytest, go test) are in that language's testing
skill. Read `references/sources.md` only when asked why a rule exists.

## What earns a test

These rules pick the behaviors to test; Finding the cases then picks
the cases within each. Test a behavior when at least one is true:

- It is likely to happen in real use.
- Its failure would be costly or silent: the wrong repo, an overwritten
  file, success reported when something failed.
- It guards a decision the developer made, so a later change cannot
  quietly undo it.

A behavior gets no test when any is true:

- The tool it calls already reports the problem clearly.
- It cannot realistically happen.

## Finding the cases

Derive cases from what the behavior promises (the specification, the
contract, the wiki page), not from the code's lines.

1. **Split the inputs into partitions:** groups the specification
   treats the same way. For a behavior that earns a test, each
   partition gets one case, the invalid ones included: rejecting what
   is wrong is behavior too. A second case from the same partition
   finds nothing new.
2. **Add the boundaries** where a partition has an order: the last
   value inside each edge and the first one past it, such as the
   longest name allowed and one character longer. A partition with no
   order, such as a kind of table, has no boundaries.
3. **Stop there.** More cases need a reason the partitions missed.

Several partitions often run through the same line of code, such as
every kind of table one regex accepts. Each still earns its case:
coverage cannot tell them apart, but they are different behaviors.

## Tables, not copies

Cases of one behavior are rows of one table-driven test: one test body,
and a table where each row names its partition, its input and the
expected result. Use the framework's table feature (pytest's
`parametrize`, Go's table of subtests). Where the framework has none,
as in bats, write one test per partition. Never copy a test function to
change its input.

For a behavior shared by several types, such as "sanitize keeps the
length", write one table over the types, not one test per type.

## Tests that add nothing

Do not write these, and remove them when found:

- **Cannot fail:** the check is true whatever the code does, such as
  `assert 1 == 1`, a value compared with itself, or an immutable
  string checked for change after a call.
- **Tests the language or a library:** that a dictionary stores a key,
  that a dataclass keeps its fields.
- **Same partition twice:** one extra field and three extra fields as
  two tests, when the specification rejects both the same way. Keep
  one. (Header levels 1 to 6 are six partitions, since each gives a
  different level; they are six rows of one table, not six tests.)
- **One check copied for every type:** "empty string" or "idempotent"
  written again for each of thirteen element types. Make it one table
  over the types, or test the shared code once.
- **Written to reach coverage:** a copy of another test that exists
  only to raise the number.
- **Skipped tests:** a test that never runs tells nobody anything. A
  missing feature goes on the board. A known bug may stay as a strict
  expected failure that names its task, so the suite says when it is
  fixed.
- **Probes kept after a hunt:** checks written to find bugs stay only
  for the bugs they found, one regression test each.
- **Interaction checks on calls with no effect:** asserting which
  internal functions were called. Check what the call produced.
  Checking a call to an outside system, such as the options sent to
  an HTTP library, is fine when that call is the behavior.

## Planning tests

Before writing any test, the plan lists each one: the behavior, the
partition or boundary it covers, and which reason in What earns a test
it meets. Review these prompts and answer each in one line; most
answers are "no test":

1. Missing or empty input?
2. Run twice, or already done?
3. One item failing in a loop?
4. Something already in the way?
5. The user's data at risk?
6. A developer's decision to guard?

Sort each acceptance criterion before writing anything:

- **Regression test:** behavior a later change could break without
  anyone meaning to. It gets a test that stays in the suite.
- **One-time check:** a change no later code undoes by accident, such
  as a file moved or a setting changed. It gets no test. Record the
  command run and its result in the task notes.

## Writing a test

- One test checks one behavior, through the interface a user or caller
  uses. Write a test per behavior, not per function.
- The name says the behavior in plain words, so a failure explains
  itself: "backup leaves an existing backup untouched". A table row's
  name says its partition.
- No logic in a test body: no conditionals, and no loops beyond the
  language's table idiom. Use straight-line code.
- A test reads on its own, even if that repeats a line from another
  test. Add a shared helper only once three or more tests repeat the
  same setup.
- A test does not break when code is restructured without changing
  what it does.
- Most tests run the program the way a user does, not its parts in
  isolation.
- A test touches nothing outside its own temporary folder.

## Judging a suite

- **Mutation testing** is the judge: a tool plants small faults in the
  code, one at a time, and counts the ones the tests catch. A test that
  catches a fault no other test catches is worth keeping. A test that
  catches only faults other tests also catch adds nothing, unless it
  guards a decision the developer made: that reason alone keeps it.
- **Coverage** finds code no test runs. Never use it as a target, and
  never to decide which tests are redundant: two tests on the same
  lines can check different things.
- The count of tests says nothing about protection.
- To cut back an existing suite, follow the test-audit skill.

## Bugs

A bug found after a merge is fixed starting with a test that reproduces
it: it fails, then passes with the fix.

## Gotchas

- Two tests that look like copies may check different things: one
  asserts a position, the other only a count. Compare assertions, not
  names.
- A check that fails in the middle of a test may not fail the test in
  some languages. Check the language's testing skill for how to assert.
