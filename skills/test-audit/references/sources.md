# Sources for test-audit

The steps are the experiment daemorgue ran on tired-labs/tiredize on
2026-12-05, recorded in doc-3 on its board.

- Measured there: the full suite caught 2,823 of 3,250 mutants. With
  542 suspect tests left out it caught 2,727; each of the 96 lost
  mutants was caught by one of 37 left-out tests, so keeping those 37
  restores every catch. The 185 tests that reach every branch caught
  only 2,559, which is why coverage is a hint and never a verdict.
- Mutation testing as the judge: Petrović and Ivanković, [State of
  Mutation Testing at
  Google](https://research.google/pubs/state-of-mutation-testing-at-google/)
  (ICSE SEIP 2018), "widely considered the strongest test criterion".
  [mutmut](https://mutmut.readthedocs.io/en/latest/) is the Python
  tool.
- Keeping a generated or changed test only when it measurably improves
  the suite follows Meta's
  [TestGen-LLM](https://arxiv.org/abs/2402.09171) (FSE 2024), which
  filters every candidate test before a person sees it.
- Skipped tests as a smell: Ignored Test in the
  [testsmells.org](https://testsmells.org/pages/testsmells.html)
  catalog.
- The coverage tracer note is from the same run (doc-3): on Python
  3.15 with coverage.py's default core, 244 of 1,038 tests got a
  context; with `COVERAGE_CORE=ctrace`, all of them did.
- pytest's [parametrize
  guide](https://docs.pytest.org/en/stable/how-to/parametrize.html) and
  [strict xfail](https://docs.pytest.org/en/stable/how-to/skipping.html)
  for the table and expected-failure forms.
