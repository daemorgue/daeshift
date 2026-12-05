# Sources for test-design

Each rule's source. Pages were checked on 2026-11-10 and again, with
the new sources, on 2026-12-05. The measurements are daemorgue's own,
recorded in doc-3 on its board.

## How much to test

Kent Beck, [answering on Stack
Overflow](https://stackoverflow.com/questions/153234/how-deep-are-your-unit-tests):
"I get paid for code that works, not for tests, so my philosophy is to
test as little as possible to reach a given level of confidence".
Checked through the Stack Exchange API, since the page blocks scripts.

Ham Vocke, [The Practical Test
Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html):
"Every single test in your test suite is additional baggage and
doesn't come for free."

[*Software Engineering at Google*, chapter
11](https://abseil.io/resources/swe-book/html/ch11.html), the Beyoncé
Rule: "If you liked it, then you shoulda put a test on it", the
counterweight: test what you do not want to break.

## Finding the cases

Equivalence partitioning and boundary-value analysis
([Wikipedia](https://en.wikipedia.org/wiki/Equivalence_partitioning),
after ISTQB): "only one test case of each partition is needed"; more
cases from one partition "will not find new faults". [Boundary-value
analysis](https://en.wikipedia.org/wiki/Boundary-value_analysis) adds
the values at each edge.

## Tables, not copies

The Go wiki, [TableDrivenTests](https://go.dev/wiki/TableDrivenTests):
"Each table entry is a complete test case with inputs and expected
results"; "If you ever find yourself using copy and paste when writing
a test, think about whether refactoring into a table-driven test ...
might be a better option." pytest's [parametrize
guide](https://docs.pytest.org/en/stable/how-to/parametrize.html) is the
Python form. CommonMark's
[spec_tests.py](https://github.com/commonmark/commonmark-spec/blob/master/test/spec_tests.py)
runs a specification's numbered examples as data.

## Tests that add nothing

- The [testsmells.org](https://testsmells.org/pages/testsmells.html)
  catalog names Redundant Assertion, Ignored Test and Duplicate Assert
  among detectable smells; "cannot fail" and "skipped tests" follow
  them.
- [*Software Engineering at Google*, chapter
  13](https://abseil.io/resources/swe-book/html/ch13.html): "perform
  interaction testing only for functions that are state-changing";
  otherwise it "is usually redundant" and "makes your test brittle".
- Google Testing Blog, [Change-Detector Tests Considered
  Harmful](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html):
  tests that mirror the implementation break on every refactor.
- The list's examples come from tired-labs/tiredize (doc-3): 1,143
  tests for 1,688 statements, whose largest share (429 tests) came
  from one pull request that applied a checklist (edge case,
  idempotency, state mutation, unicode and others) to every element
  type to reach 100% coverage.

## Planning and writing tests

[*Software Engineering at Google*, chapter
12](https://abseil.io/resources/swe-book/html/ch12.html):

- "rather than writing a test for each method, write a test for each
  behavior"
- "stick to straight-line code over clever logic"
- "Descriptive And Meaningful Phrases" (DAMP), preferred over removing
  every repeated line from tests

Kent Beck's [Test Desiderata](https://kentbeck.github.io/TestDesiderata/)
values tests that are "Behavioral", "Structure-insensitive" and
"Readable — tests should be comprehensible for reader, invoking the
motivation for writing this particular test", hence a reason for each
planned test. Guillermo Rauch, quoted by [Kent C.
Dodds](https://kentcdodds.com/blog/write-tests): "Write tests. Not too
many. Mostly integration."

The two reasons for no test ("already reports the problem clearly",
"cannot realistically happen") are daemorgue's own, kept from the first
version. The regression-or-one-time sort is daemorgue's own rule, from
dotclaude's testing knowledge. The old line "When unsure, it is a
regression test" was dropped on 2026-12-05: it leaned every doubt
toward more tests.

## Judging a suite

- Petrović and Ivanković, [State of Mutation Testing at
  Google](https://research.google/pubs/state-of-mutation-testing-at-google/)
  (ICSE SEIP 2018): mutation testing "is widely considered the
  strongest test criterion in terms of finding the most faults".
- Martin Fowler,
  [TestCoverage](https://martinfowler.com/bliki/TestCoverage.html):
  coverage "is a useful tool for finding untested parts of a codebase"
  and "of little use as a numeric statement of how good your tests
  are"; "I would be suspicious of anything like 100%".
- Measured on tiredize (doc-3), with mutmut: the full suite caught
  2,823 of 3,250 planted faults; without 542 suspect tests, 2,727,
  and the 96 lost were each caught by one of only 37 of them; the 185
  tests that reach every branch caught 2,559. Tests on the same lines
  check different things, so coverage cannot pick which to keep.

## Why coding agents need these rules

- Generated tests: [Test smells in LLM-Generated Unit
  Tests](https://arxiv.org/abs/2410.10628) (TOSEM 2026) finds them
  "consistently" smelly; Meta's
  [TestGen-LLM](https://arxiv.org/abs/2402.09171) (FSE 2024) keeps a
  generated test only if it builds, passes reliably and measurably
  improves the suite.
