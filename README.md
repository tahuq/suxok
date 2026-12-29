# suxok

suxok exists because nfd lint on file paths kept going wrong in our scripts.

Nfd lint checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/suxok/releases) and [wiki](https://github.com/tahuq/suxok/wiki)

## The problem

What goes wrong in practice: path length limits differ between systems and APIs; and separately, reserved names like CON and NUL cannot be files on Windows.

## Quick start

```sh
python -m suxok sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/suxok
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |

## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one.

## Example run

```
[WARN] suxok path=1 path length limits differ between systems and APIs
[WARN] suxok path=2 reserved names like CON and NUL cannot be files on Windows
[WARN] suxok path=3 case-insensitive file systems make Readme.md and README.md c
[WARN] suxok path=4 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] suxok path=5 symlinks can make two different paths point to one file
[WARN] suxok path=6 Windows accepts both slashes but some APIs only one
[FIXABLE] suxok path=7 path length limits differ between systems and APIs
[WARN] suxok path=8 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

suxok only handles nfd lint for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
