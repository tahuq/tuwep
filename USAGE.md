# Using tuwep

This usage guide shows how to run tuwep on image metadata, from a one-off thumb sort check to a step in a CI job.

```sh
python -m tuwep sample.exif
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
| `--first N` | check only the first N tags |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
