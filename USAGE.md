# Using qoquf

This usage guide shows how to run qoquf on image metadata, from a one-off altitude audit check to a step in a CI job.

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
