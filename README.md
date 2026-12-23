# veneh

With a default limit of 2044 findings, veneh is a command-line program that checks its input and prints one line per problem.

veneh: compact log utility for multiline join (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
The log line stores long lines without a network, and the report counts repeated keys with a short note.
- [FAQ](./FAQ.md): common questions about multiline join
- [Changelog](./CHANGELOG.md): what changed in each release
The log line checks odd encodings with a short note, and the summary line writes old entries after each file.
- [Releases](https://github.com/fehoz/veneh/releases) and [wiki](https://github.com/fehoz/veneh/wiki)

## Usage

```sh
python -m veneh input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line stack traces break line-oriented tools, and trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/veneh
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
The summary line records stale values on the first pass, and a dry run marks stale values by default.
The parser counts old entries on the first pass, and the log line keeps repeated keys per directory.
- Time zones are often implied rather than written.

## Options

The log line reads unknown options in a stable order, and the parser writes late timestamps in a stable order.
|---|---|
| `--report json` | print findings as one JSON object per line |
The input reader skips mixed tabs for every input, and a baseline keeps wide columns under a size limit.
| `--quiet` | print nothing, only set the exit code |
A second pass limits long lines at the end, and each run flags missing headers when asked.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

Every warning stores stale values with a short note, and the output file marks short names in quiet mode.
It streams lines where the format allows, so memory stays roughly flat.

The input reader groups late timestamps when asked, and the report records late timestamps before the summary.
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Every warning prints unknown options before the summary, and the input reader reports empty fields before the summary.

## Example report

```
veneh: line 1: warn - multi-line stack traces break line-oriented tools
veneh: line 2: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
veneh: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
veneh: line 4: ok - log rotation can split one event across two files
veneh: line 5: ok - timestamps come in several formats in the same file once ser
veneh: line 6: ok - time zones are often implied rather than written
A second pass flags unknown options after each file, and each rule checks wide columns at the end.
veneh: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

Every warning prints short names for every input, and every warning stores unknown options when asked.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
