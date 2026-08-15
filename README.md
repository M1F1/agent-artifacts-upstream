# platform-toolkit

Shared working material from the platform team: the checklists and conventions we keep asking each
other for. One directory per thing under `packages/`.

| Package | What it is |
|---|---|
| `packages/release-evidence` | A procedure for making a release provable rather than asserted. |
| `packages/branch-conventions` | How this organisation names branches, commits and tags. |

## How to consume this

Take the subtree you want at a tag. Nothing here is built, installed or published — there is no
package manifest, no version file and no release process beyond `git tag`. Consumers pin a tag and
copy what they need.

Tags are `vMAJOR.MINOR.PATCH` and are never moved. If a document changes, the next tag carries the
change; the old tag keeps saying what it said.

## Licence

MIT, see [LICENSE](LICENSE). `packages/release-evidence` carries its own copy because it is meant to
travel on its own.
