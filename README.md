pytest-skip
=============

This is a [pytest](https://pytest.org) plugin which allows to (de-)select or skip tests by name from a list loaded from a file.

pytest-skip expands upon the capabilities of the original [pytest-select](https://github.com/ulope/pytest-select) plugin
by adding
- `--skip-from-file` option to skip tests instead of deselecting
- `--xfail-from-file` option to mark tests as expected to fail (xfail) instead of deselecting or skipping
- `--xfail-norun-from-file` option to mark tests as `xfail(run=False)`: reported as xfail without running them
- support to (de-)select, skip or xfail parametrized tests without needing to specify test instance qualifiers
- support for blank and comment lines in the selection files
- better integration with the `pytest-xdist`, plugin warning and error messages are passed to the master node with proper stdout or stderr outputs
- sharding functionality to distribute tests across several nodes
- an ability to select/skip parameters combinations matching a certain regular expression.
Put your regexp in the square brackets as a raw string and end the line with `@regexp` suffix:
`file.py::test[r"REGEXP"]@regexp`


Usage
-----

This plugin adds new command line options to pytest:

- ``--select-from-file``
- ``--deselect-from-file``
- ``--skip-from-file``
- ``--xfail-from-file``
- ``--xfail-norun-from-file``
- ``--select-test``
- ``--deselect-test``
- ``--skip-test``
- ``--xfail-test``
- ``--xfail-norun-test``
- ``--select-fail-on-missing``
- ``--select-no-warn-on-missing``
- ``--xfail-strict``
- ``--xfail-overrides-skip``
- ``--num-shards``, ``--shard-id`` and ``--sharding-mode``

The first five expect an argument that resolves to one or multiple, semicolon-separated, UTF-8 encoded text file(s)
containing one test name per line. Text file may contain blank and comment lines (starts from `#`). All five
(select, deselect, skip, xfail, xfail-norun) options can be used simultaneously.

The next five expect one or multiple, semicolon-separated, test names to be selected, deselected, skipped, marked
xfail or marked xfail without running.

The next two change the behaviour in case (de-)selected, skipped or xfailed test names are missing from the to-be executed tests.
By default a warning is emitted and the remaining selected tests are executed as normal.
By using the ``--select-fail-on-missing`` flag this behaviour can be changed to instead abort execution in that case.
The ``--select-no-warn-on-missing`` flag silences the warning instead; ``--select-fail-on-missing`` takes precedence over it.

``--skip-from-file``/``--skip-test`` and ``--xfail-from-file``/``--xfail-test`` differ in an important way: a skipped
test's body never runs, while an xfailed test's body does run and is simply expected to fail. If an xfailed test
unexpectedly passes, it is reported as ``XPASS`` rather than a plain pass, which is useful to surface tests that were
expected to fail but no longer do.

**Important**: by default, an ``XPASS`` does **not** fail the overall pytest run or change its exit code. This
matches pytest's own default (non-strict) ``xfail`` behaviour. In other words, ``--xfail-from-file``/``--xfail-test``
alone will surface a regression-fix in the ``XPASS`` line of the output, but it will **not** turn a CI run red on
its own. If you want an unexpected pass to actually fail the run (and the exit code), either pass ``--xfail-strict``
on the command line, or set ``xfail_strict = true`` in your own project's pytest configuration (which applies to
all xfail markers, not just the ones added by this plugin).

If a test name is listed in **both** ``--xfail-from-file``/``--xfail-test`` **and**
``--skip-from-file``/``--skip-test`` or ``--deselect-from-file``/``--deselect-test``, the skip/deselect option takes
precedence: the test is skipped or deselected as usual, and the xfail marker is **not** applied to it (marking a
test that never runs as xfail would be meaningless). This is not a silent no-op: pytest-skip emits a warning naming
the colliding test so the conflict isn't hidden. A test that is only left out by
``--select-from-file``/``--select-test`` is not a collision: the xfail request is dropped without a warning, as
for ``--skip-from-file``/``--skip-test``.

If the test function (or its ``pytest.param``) already carries its own ``@pytest.mark.xfail`` decorator, that
decorator takes precedence over the xfail marker added by ``--xfail-from-file``/``--xfail-test``: its reason and
``strict`` setting apply. An xfail mark on the class or module (``pytestmark``) does not: the plugin's marker, which
is added to the test itself, wins over it. xfail-norun behaves
differently, see below.

``--xfail-norun-from-file``/``--xfail-norun-test`` take the same test names (including ``@regexp`` lines) and mark the
matching tests with ``xfail(run=False)``: the test's setup and body never run, and it is reported as ``XFAIL`` with
the reason ``[NOTRUN] Xfailed by pytest-skip``. Use it for tests that are known not to apply, so they cost no run
time, are not hidden as skips, and are not counted as passes. Because the body never runs, the test can never
``XPASS`` and ``--xfail-strict`` has no effect on it. pytest's own ``--runxfail`` flag still overrides this and runs
the test.

Precedence for xfail-norun:
- skip/deselect (and select) win over xfail-norun exactly as they win over xfail, with the same kind of warning
  for skip/deselect and no warning for a test left out by select.
- If a test name is listed in **both** the xfail and the xfail-norun options, xfail-norun wins: the test is not run
  and is reported as ``XFAIL``. A warning names the test.
- If the test already carries its own ``@pytest.mark.xfail`` decorator, the xfail-norun marker still wins, so the
  body is not run.
- A test's own true ``skip``/``skipif`` marks (also on its ``pytest.param``, class or module) win by default: pytest
  checks skip marks before xfail marks, so the test is reported ``SKIPPED``. With ``--xfail-overrides-skip``, a test
  marked by xfail-norun is reported ``XFAIL`` without running instead. The flag does not change
  ``--xfail-from-file``/``--xfail-test`` entries, whose body would have to run, nor ``--runxfail``, under which skip
  marks apply again, and is off with ``-p no:skipping``, where tests run as without the flag. Skip marks are not
  evaluated with the flag, so a ``skipif`` whose condition raises gives ``XFAIL``, not ``ERROR``. Tests with no skip
  mark are not affected by the flag. Skips raised while the module is collected (module-level ``pytest.skip``,
  ``pytest.importorskip``) are not affected: the test is never collected. A skip raised by a ``tryfirst``
  ``pytest_runtest_setup`` hook in a subdirectory conftest can still win.

The sharding parameters allow users to split the test sets into even portions across multiple shards for parallel execution.
The tests that are filtered out for a shard will be deselected.

Test names are expected in the same format as seen in the output of
``pytest --collect-only --quiet`` for example.

Both plain test names or complete node ids (e.g. ``test_file.py::test_name``) are accepted.

Example::

    $~ cat select.txt
    test_something
    test_parametrized[1]
    test_parametrized
    tests/test_foo.py::test_other
    test_parametrized_complex[r"[8|16]-.*-.*"]@regexp
    tests/test_foo.py::test_params[r"int32-.*-.*"]@regexp

    $~ cat deselect.txt
    tests/test_foo.py::test_params[r"bf32-.*-.*"]@regexp

    $~ cat skip1.txt
    test_parametrized[1]
    test_parametrized[2]

    $~ cat skip2.txt
    test_parametrized[r"[579]"]@regexp

    $~ cat xfail.txt
    test_parametrized[3]
    test_parametrized_complex[r"32-.*-.*"]@regexp

    $~ pytest --select-from-file select.txt
    $~ pytest --deselect-from-file deselect.txt
    $~ pytest --select-from-file select.txt --deselect-from-file deselect.txt --skip-from-file "skip1.txt;skip2.txt"
    $~ pytest --skip-from-file "skip1.txt;skip2.txt" --num-shards=4 --shard-id=0 --sharding-mode=round-robin
    $~ pytest --skip-from-file "skip1.txt;skip2.txt" --num-shards=4 --shard-id=0 --sharding-mode=contiguous-split
    $~ pytest --xfail-from-file xfail.txt
    $~ pytest --xfail-test "test_parametrized[3];test_parametrized[4]"
    $~ pytest --xfail-from-file xfail.txt --xfail-strict
    $~ pytest --xfail-norun-from-file xfail.txt
    $~ pytest --xfail-norun-test "test_parametrized[3];test_parametrized[4]"
    $~ pytest --xfail-norun-from-file xfail.txt --xfail-overrides-skip


Install from source
-------------------

```bash
git clone --recursive https://github.com/vlad-penkin/pytest-skip
# Run this command from the pytest-skip directory after cloning the source code using the command above
pip install .
```

Install in development mode
---------------------------

To install plugin in development mode run::

```bash
pip install -e .
```

Questions
---------

Why not use pytest's builtin ``-k`` option
******************************************

The ``-k`` selection mechanism is (currently) unable to deal with selecting multiple parametrized
tests and is also a bit fragile since it matches more than just the test name.
Additionally, depending on the number of tests, giving test names on the command line can overflow
the maximum command length.

Version History
---------------
- ``v0.4.0`` (unreleased):
    - Added `--xfail-overrides-skip` option: a test marked by `--xfail-norun-from-file`/`--xfail-norun-test` is
      reported as `XFAIL` without running even when its own, `pytest.param`, class, module or conftest-added skip
      marks are true.
    - Now requires pytest 9.0 or newer and Python 3.10 or newer (pytest 9 dropped Python 3.9).
    - Added `--select-no-warn-on-missing` option to silence the warning about missing (de-)selected, skipped or
      xfailed test names. `--select-fail-on-missing` takes precedence over it.
    - Fixed a `KeyError` in the xdist controller when a worker reports no seen test names.

- ``v0.3.0`` - 11/1/2026:
    - Added `--xfail-from-file` and `--xfail-test` options to mark tests as expected to fail (xfail) instead of
      deselecting or skipping them. Unlike skip, an xfailed test's body still runs; an unexpected pass is reported
      as `XPASS`. By default this does NOT fail the run (matching pytest's own non-strict xfail default); use the
      new `--xfail-strict` option (or your project's `xfail_strict = true` config) if you want an unexpected pass
      to fail the run.
    - Added `--xfail-strict` option to make xfail marks applied by this plugin strict.
    - When a test name collides between `--xfail-from-file`/`--xfail-test` and
      `--skip-from-file`/`--skip-test`/`--deselect-from-file`/`--deselect-test`, skip/deselect now deliberately take
      precedence and the xfail marker is not applied; a warning is emitted naming the collision instead of silently
      dropping the xfail request.
    - Added `--xfail-norun-from-file` and `--xfail-norun-test` options to mark tests as `xfail(run=False)`: the
      test is reported as `XFAIL` without running it. On a name collision with the xfail options, xfail-norun wins.

- ``v0.2.0`` - 9/12/2025:
    - Added sharding functionality (`--num-shards`, `--shard-id`, `--sharding-mode`) to distribute tests across multiple nodes
    - Added ability to (de-)select or skip tests directly by name (`--select-test`, `--deselect-test`, `--skip-test`)
    - Extended `--*-from-file` options to accept multiple, semicolon-separated files simultaneously
    - Introduced support for selecting/skipping parameter combinations with regular expressions using the `@regexp` syntax
    - Improved integration of simultaneous use of `--select-from-file`, `--deselect-from-file`, and `--skip-from-file`

- ``v0.1.0`` - 4/4/2025:
    - Initial release
