# Auditing a Python suite

Tools: pytest, coverage.py with pytest-cov, and mutmut 3. Work in a
copy of the repo outside the clone, so nothing the tools write reaches
it, and install the tools into a virtual environment there.

    cp -R path/to/repo /tmp/audit && rm -rf /tmp/audit/.git
    python3 -m venv /tmp/audit-venv
    source /tmp/audit-venv/bin/activate
    pip install pytest pytest-cov mutmut

Then install the project's own dependencies the way its README says.
Every command below runs in that activated environment. With
`export PYTHONPATH=/tmp/audit`, tests import the copy without
installing it.

## Baseline

    cd /tmp/audit
    pytest -q -p no:cacheprovider --collect-only | grep -c '::'
    pytest -q -p no:cacheprovider -rs

The second command gives the run time, the failures and the skip
reasons. Count lines of test code and of the package:

    find tests -name '*.py' | xargs wc -l | tail -1
    find PACKAGE -name '*.py' | xargs wc -l | tail -1

## Coverage per test (hint only)

Per-test contexts need coverage.py's C tracer. Its newer
`sys.monitoring` core, the default on recent Pythons, does not support
them, and some versions then record each line for only the first test
that runs it. Ask for the tracer by name:

    COVERAGE_CORE=ctrace COVERAGE_FILE=/tmp/audit.cov \
      pytest -q -p no:cacheprovider --cov=PACKAGE --cov-branch \
      --cov-context=test --cov-report=

Read it in Python:

    import coverage, re
    data = coverage.CoverageData("/tmp/audit.cov")
    data.read()
    for context in data.measured_contexts():
        if not context:
            continue
        data.set_query_contexts(["^" + re.escape(context) + "$"])
        branches = {(f, a) for f in data.measured_files()
                    for a in data.arcs(f) or []}

A context is the test's node ID followed by `|run`. The pattern must be
escaped, since node IDs hold `[`, `]` and `|`. Tests with the same set
of branches are candidates to compare, not to cut.

## Mutation run

Add to the copy's `pyproject.toml`, leaving out tests that fail before
any change:

    [tool.mutmut]
    source_paths = ["PACKAGE/"]
    pytest_add_cli_args_test_selection = ["tests/"]
    pytest_add_cli_args = ["-p", "no:cacheprovider",
                           "-k", "not test_that_fails_already"]

Then:

    mutmut run --max-children 8
    mutmut results

`run` prints its counts as symbols: 🎉 caught, 🙁 missed (survived),
⏰ timed out, 🫥 no test ran it. `results` lists the missed mutants. To
check a cut, make a fresh copy of the repo, add one
`"--deselect", "NODE_ID"` pair to `pytest_add_cli_args` for each
candidate, and run there.

## Kill map

For each mutant the cut lost, run only the left-out tests with that
mutant switched on. mutmut reads the mutant's name from
`MUTANT_UNDER_TEST` and runs from its `mutants` folder:

    cd /tmp/audit/mutants
    MUTANT_UNDER_TEST=NAME PYTHONPATH=. python -m pytest -q \
      -p no:cacheprovider --tb=no -rf @/tmp/left-out.txt

`@/tmp/left-out.txt` (pytest 8.2 or later) reads the node IDs, one per
line, without the shell splitting them. Each `FAILED` line names a
left-out test that catches that mutant. First run the same command
without `MUTANT_UNDER_TEST`, and drop any test that fails then. Keep
the fewest tests that catch every lost mutant: repeatedly keep the
test that catches the most still uncaught.

## Tables

pytest's table is `@pytest.mark.parametrize`, with `ids` naming each
row's partition:

    @pytest.mark.parametrize(
        ("text", "expected"),
        [("| a |\n|---|\n| 1 |", 1), ("a | b\n--|--\n1 | 2", 1)],
        ids=["pipes-at-both-ends", "no-outer-pipes"],
    )
    def test_table_recognizes_each_supported_form(text, expected):
        assert len(Table.extract(text)) == expected

A strict expected failure for a known bug:

    @pytest.mark.xfail(strict=True, reason="TASK-12: CRLF not handled")
