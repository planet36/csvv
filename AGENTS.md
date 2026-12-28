# csvv

## Project state

`csvv` is a single-file Python CLI that filters, sorts, and selects the columns of a CSV file.  It does a little of what `awk`, `sort`, and `cut` do, but it understands CSV quoting and column names.  The initial design is fully implemented and has no open items, so new work starts from a request.  The repo holds these files:

- `csvv` is the tool.
- `tests/` holds the pytest tests.  The `run` fixture in `conftest.py` runs `csvv` as a subprocess with raw bytes on stdin, so encodings and line endings are tested as a user meets them.  The `csvv` fixture imports the script as a module, for table tests of functions such as `to_number`, `condition`, and `resolve`.  `tests/ruff.toml` tells ruff that `conftest` is a local module, so ruff sorts its import correctly.
- `README.md` is the user guide, and it defines the behavior of every option.  Update it, along with `--help`, when an option or its behavior changes.
- `Makefile` builds and installs the man page, installs the tool, and runs the checks (see Commands).  Its layout follows the author's other Makefiles: the SPDX header, `.PHONY` at the end with a link to the GNU manual, and `.DELETE_ON_ERROR`.
- `COMMENT-STYLE.md` holds the rules for all prose in this repo, which covers code comments, docstrings, commit messages, and documentation files such as this one.  The import under "Prose style" loads it at session start.

## What goes in the repo

The repo is public on GitHub (`planet36/csvv`), so it holds only the tool, its tests, `README.md`, `LICENSE`, the `Makefile`, `.gitignore`, and the two files that guide work on it, which are `COMMENT-STYLE.md` and this one.  Code comments and docstrings never refer to this file, because the script is installed without it.  Where a rule from here matters to the code, the comment states it in full.

## Commands

The tool needs no build step.  pytest is a test-only dependency, and ruff, pylint, and mypy are development tools.  help2man builds the man page, so `make man` and `make install` both need it.

The man page, `csvv.1`, is generated rather than committed.  Run `make man` after changing `--help` or `--version` to check how it renders, and run `make check` before committing.

```sh
make                                 # the same as make test
make man                             # build csvv.1 from --help and --version
make install                         # install csvv and csvv.1 under PREFIX (default /usr/local)
make uninstall                       # remove what make install installed
make clean                           # remove csvv.1 and the Python, lint, and test caches
make check                           # make lint, then make test
make lint                            # ruff, pylint, and mypy on csvv and the tests
make test                            # pytest
pylint csvv tests/*.py               # must score 10.00/10
mypy --ignore-missing-imports csvv   # one script per call, since mypy names each one __main__
pytest                               # all tests
pytest tests/test_x.py::test_name    # a single test
```

## Hard constraints

- **Stdlib only, in one file.**  Small, readable code with zero installs is the project's reason to exist, so do not add dependencies or split the tool into a package.
- **One command with a fixed order.**  csvv filters, then sorts, then selects, whatever order the options appear in.  There are no subcommands.  The option names are fixed in the Usage table of `README.md`, and no short option is added without a precedent in a well-known tool.
- **A pipeline of row iterators.**  Each stage takes the header, the input's width, and the rows, and returns `(header, rows)`.  The filter and the select stream, while the sort holds its rows.  Rows are `list[str]`, and a `Header` object maps names to positions.  Never use `DictReader`, because it silently drops duplicate column names.
- **Never rewrite a value on output.**  Convert a value only to compare it, and write the original text.  A number is ASCII text that `int()` or `float()` accepts, tried in that order, except NaN.
- **Numeric mode is never inferred from the data.**  A sort key asks for it with the `n` flag.  A filter comparison is numeric when its VALUE is a number.
- **`-e` never uses `eval`.**  It parses the fixed grammar `COL OP VALUE`.
- **Columns are numbered from 1.**  Slices are inclusive of their stop, `#` forces a position, and with `-H` an exact column name wins over a position.
- **The `csv` caveats are mandatory.**  Open files with `newline=''` and read with `encoding='utf-8-sig'`, stdin included.  Read with `strict=True`, so that a stray or unclosed quote is an error.  Write with `lineterminator='\n'`, and call `csv.field_size_limit(2**31 - 1)` at startup.  Error messages name the source, the record number, and the line number.
- **The exit status is 0 on success, 1 on a data error or a failed read or write, 2 on a usage error, and 130 on Ctrl-C.**  A filter that keeps no rows still exits 0.
- **Leave to `head`, `tail`, `sed -n`, and `column` what they already do well.**  csvv has no table view and does not slice rows.  Tab-separated output piped to `column -t -s $'\t'` serves as a table, so do not add display-width or terminal code.

## Design decisions

`README.md` says what csvv does, and this section says why, so that a settled question is not reopened by accident.

### Columns

- **Column numbers are worked out once, from the first record, and used for every row.**  So `-1` never means one column in one row and another column in the next.
- **`--select` ignores a position out of range, but choosing no column at all is an error.**  A row of no fields can only be written as a blank line, and csvv once wrote one per row with status 0.
- **`--select-regex` is an option of its own rather than a kind of item in `--select`.**  LIST is split at every comma, so a regex inside it could not hold one, and `{m,n}` could not be written.  Both options append to one list (`dest='select'`), which is what joins them in the order given.

### Filter

- **A slice in `-e` means "any column".**  Repeated `-e` options are joined by "and", so "all columns" is one `-e` per column, and only "any" needed new syntax.
- **`!=` and `!~` are always the exact opposites of `==` and `~`.**  With a slice, they therefore pass a row only when no column matches.  Passing a row where some column lacks the match would break that rule.
- **COL takes no comma list, as in `-e 'a,c~x'`.**  Splitting at commas could clash with column names that hold them.

### Sort and numbers

- **`int()` is tried before `float()` so that long integers compare exactly.**  With `float()` alone, `9007199254740993` would equal `9007199254740992`.
- **Python's limit of 4300 digits for `int()` stays.**  Lifting it would let one huge field take quadratic time to parse.
- **Natural order compares a run of digits by its length without leading zeros, then as text.**  It needs no `int()`, so it has no length limit.
- **The `i` flag means the same in every key.**  In a numeric key, it applies to the cells that are not numbers.  Its letter follows `grep -i` rather than `sort -f`.
- **Text that folds the same then compares as written.**  That keeps the order total, and so deterministic.

### Input and output

- **csvv takes at most one FILE.**  Several files with `-H` would raise the question of whose header wins.
- **stdout is flushed inside the error handling.**  Otherwise a failed write, such as to a full disk, surfaces only when Python flushes at exit, where it prints its own message and exits with status 120.
- **A stdin or stdout closed at startup is reported as a failed read or write.**  A closed stdin is fine when the input is a file.
- **`--debug` writes only to stderr.**  `sort --debug` also underlines each key in its output, but such marks would break the CSV.

### Features left out

These ideas were considered and dropped, so do not propose them again:

- detecting the delimiter, which is unreliable on free text and would have to buffer stdin
- short options for tab and comma, since `-F '\t'` covers them and the letters lack a precedent
- a `--tsv` option for tab-separated input without quoting, since the expected input is CSV
- an `--echo-column` option, since `--select` covers it

## Tests

- **Hard inputs are held inline, as bytes passed on stdin.**  They include a byte-order mark, CRLF line endings, embedded newlines, ragged rows, duplicate headers, a numeric header name, empty input, non-UTF-8 bytes, and a field over 131,072 characters.
- **Round-trip tests check that a pass with no options preserves every value**, even where the quoting changes.
- **Table tests cover the slice rules and the number rule**, including negative steps, clamping, the errors for 0, and integers past `2**53`.

## House style

`csvv` follows the house style of the author's other scripts.  Keep it when editing:

- Use `#!/usr/bin/env python3`, an SPDX header (`MPL-2.0`, Steven Ward), a module docstring, and `__author__`, `__license__`, and `__version__` (a date string such as `2026-10-08`).
- Restore SIGPIPE with `signal.signal(signal.SIGPIPE, signal.SIG_DFL)` at import.  Use `errors='surrogateescape'` on input and output, so invalid UTF-8 passes through unchanged.
- Define `main(argv: list[str] | None = None) -> int | None`, and call it as `sys.exit(main())`.
- Use argparse with `RawTextHelpFormatter`, a GNU-style `usage=`, an epilog of examples built from a tuple of lines, and `-V/--version` that prints the version, license, and author.  `-V` uses a layout that help2man reads (a Copyright line, a blank line, the license, a blank line, then "Written by").  An "Examples:" line in the epilog becomes the man page's EXAMPLES section.
- Use full type hints with modern syntax (`type` aliases, `X | Y`).  This needs Python 3.12 or later, but csvv has been tested only with 3.14, where the `csv` caveats were also checked.  The README says so.
- Validate arguments in argparse `type=` callables that raise `argparse.ArgumentTypeError`.  Checks that span options, such as those that need `-H`, go in `needs_header()`.  Use targeted `# pylint: disable=` comments rather than lowering the score.  The file has passed pylint's 1000-line limit, and a module-level `too-many-lines` disable allows that, since the tool stays in one file.  Do not trim code just to get back under it.
- After committing a change to `csvv`, remind the user when `__version__` is older than today's date.  Do not bump it unasked.  When the user asks, the version update goes in a commit of its own.

## Prose style

Before writing any prose, including code comments, commit messages, and chat replies, read @COMMENT-STYLE.md and follow its rules.
