# Security

utils follows the shared rules of the organization honeyglass against supply chain attacks; they
stand in [honeyglass/actions' SECURITY.md](https://github.com/honeyglass/actions/blob/main/SECURITY.md).

## Report a vulnerability

Do not open an issue for a vulnerability. Report it in private, through
[the form of this repository](https://github.com/honeyglass/utils/security/advisories/new).
Only you and the people who maintain the repository see the report until the fix is published.

## What utils adds

| Rule | Protects against | Set in |
| :--- | :--- | :--- |
| The package has no dependencies, only tools for its development | a package in your tree that you never chose | `package.json` |
| `pnpm test` fails when the committed `dist/ts/` differs from a fresh build of `ts/` | code in `dist/`, which your project runs, that the source a reviewer reads does not hold | `package.json`, script `test` |
| `pnpm test` fails when the repository tracks a `.gitattributes` file | a download from GitHub whose files differ from the files in the repository | `package.json`, script `test` |

## Before you install

utils is not on npm. Install it from GitHub pinned to a full 40-character commit sha of `main`, as
the [README](README.md#installation) shows: a branch or a tag can be moved to other code, a commit
sha cannot. The two checks above hold for commits on `main`; an organization admin can bypass them.
