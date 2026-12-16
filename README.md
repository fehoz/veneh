# veneh

This repository holds veneh, a dependency-free Python helper that makes multiline join on log files predictable.

veneh: compact log utility for multiline join (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about multiline join
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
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
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written.

## Example report

```
veneh: line 1: warn - multi-line stack traces break line-oriented tools
veneh: line 2: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
veneh: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
veneh: line 4: ok - log rotation can split one event across two files
veneh: line 5: ok - timestamps come in several formats in the same file once ser
veneh: line 6: ok - time zones are often implied rather than written
veneh: line 7: warn - multi-line stack traces break line-oriented tools
veneh: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
