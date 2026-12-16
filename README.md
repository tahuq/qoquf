# qoquf

qoquf validates image metadata for altitude audit and reports problems in a stable, sortable format.

Altitude audit checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about altitude audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qoquf/releases) and [wiki](https://github.com/tahuq/qoquf/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/qoquf
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qoquf sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: metadata can leak location and device details when images are shared. Example two: resizing tools often drop metadata silently.

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[WARN] qoquf tag=1 metadata can leak location and device details when images ar
[FIXABLE] qoquf tag=2 resizing tools often drop metadata silently
[FIXABLE] qoquf tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] qoquf tag=4 XMP and IPTC can hold conflicting values for the same field
[WARN] qoquf tag=5 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
