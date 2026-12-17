# jesaz

Lint-style aud scan checks for JSON Web Tokens, implemented in Python with zero dependencies.

Aud scan checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about aud scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jesaz/releases) and [wiki](https://github.com/tahuq/jesaz/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/jesaz
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jesaz sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tokens |

## The problem

Edge cases drive this project. Example one: exp, nbf and iat are seconds since the epoch, not milliseconds. Example two: HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Clock skew between issuer and verifier needs a small leeway.
- Base64url drops padding, so standard base64 decoders may fail.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[FIXABLE] jesaz token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] jesaz token=2 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] jesaz token=3 the payload is only encoded, not encrypted, unless it is a J
[FIXABLE] jesaz token=4 clock skew between issuer and verifier needs a small leeway
[FIXABLE] jesaz token=5 base64url drops padding, so standard base64 decoders may fai
[WARN] jesaz token=6 alg none must be rejected, or anyone can forge a token
[WARN] jesaz token=7 exp, nbf and iat are seconds since the epoch, not millisecon
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
