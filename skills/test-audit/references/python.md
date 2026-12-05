# Auditing a Python suite

Tools: pytest, coverage.py with pytest-cov, and mutmut 3. Work in a
copy of the repo outside the clone, so nothing the tools write reaches
it, and install the tools into a virtual environment there.

    cp -R path/to/repo /tmp/audit && rm -rf /tmp/audit/.git
    python3 -m venv /tmp/audit-venv
    /tmp/audit-venv/bin/pip install pytest pytest-cov mutmut
    /tmp/audit-venv/bin/pip install -r /tmp/audit/requirements.txt

Install the project's own dependencies the way its README says. With
`PYTHONPATH=/tmp/audit`, tests import the copy without installing it.

## Baseline

    cd /tmp/audit
    pytest -q -p no:cacheprovider --collect-only | grep -c '::'
    pytest -q -p no:cacheprovider -rs

The second command gives the run time, the failures and the skip
reasons. Count lines with `wc -l` over the test files and the package.

## Coverage per test (hint only)

From Python 3.12 coverage.py measures through `sys.monitoring`, which
records each line only for the first test that runs it. Per-test
contexts need the older tracer:

    COVERAGE_CORE=ctrace COVERAGE_FILE=/tmp/audit.cov \
      pytest -q -p no:cacheprovider --cov=PACKAGE --cov-branch \
      --cov-context=test --cov-report=

Read it with `coverage.CoverageData('/tmp/audit.cov')`: for each
context from `measured_contexts()`, `set_query_contexts()` and
`arcs(file)` give the branches that test reached. Tests with the same
set of branches are candidates to compare, not to cut.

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

`run` prints the counts (caught, missed, timed out); `results` lists the
missed mutants. To check a cut, add one `"--deselect", "NODE_ID"` pair
to `pytest_add_cli_args` for each candidate, delete the `mutants`
folder, and run again in a fresh copy.

## Kill map

For each mutant the cut lost, run only the left-out tests with that
mutant switched on. mutmut reads the mutant's name from
`MUTANT_UNDER_TEST` and runs from its `mutants` folder:

    cd /tmp/audit/mutants
    MUTANT_UNDER_TEST=NAME PYTHONPATH=. python -m pytest -q \
      -p no:cacheprovider --tb=no -rf $(cat /tmp/left-out.txt)

Each `FAILED` line names a left-out test that catches that mutant.
First run the same command without `MUTANT_UNDER_TEST`, and drop any
test that fails then. Keep the fewest tests that catch every lost
mutant: repeatedly keep the test that catches the most still
uncaught.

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
