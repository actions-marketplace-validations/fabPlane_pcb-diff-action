# KiCad PCB Diff

A GitHub Action that reviews KiCad board changes on pull requests. For every `.kicad_pcb` that
differs between the pull request's merge base and its head, it posts one comment and keeps it up to
date with:

- a one-line summary: parts added / removed / moved / changed / renamed, tracks, vias, zones, nets,
  and the board size when the outline changed;
- **Before** and **After** drawings in one shared frame: grey is unchanged, red copper was removed,
  green copper was added, amber parts moved or were edited;
- a **Detail** crop of the changed region when the change is small relative to the board;
- collapsible tables of part and net changes.

The same report goes to the job summary, and the drawings plus a `report.json` are uploaded as a
workflow artifact. Boards are parsed and drawn in TypeScript, so there is no KiCad install and a
run takes a few seconds.

## Usage

```yaml
name: PCB diff
on:
  pull_request:
    paths: ["**/*.kicad_pcb"]

permissions:
  contents: write        # push drawings to the pcb-diff-assets branch
  pull-requests: write   # write the comment

jobs:
  diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: fabPlane/pcb-diff-action@v1
```

A default shallow checkout is enough; the action fetches the two commits it compares.

## Inputs

| Input | Default | |
| --- | --- | --- |
| `paths` | `**/*.kicad_pcb` | Globs to watch, newline- or comma-separated; `!glob` excludes. |
| `base` / `head` | merge base / PR head | Compare any two revisions, for example from `workflow_dispatch`. |
| `comment` | `true` | Keep one comment on the pull request up to date. |
| `assets-branch` | `pcb-diff-assets` | Where drawings are stored; empty keeps them in the artifact only. |
| `image-format` | `png` | `png` needs `rsvg-convert` (installed on Linux runners when missing); `svg` needs nothing. |
| `title` | `PCB diff` | Report heading. |
| `upload-artifact` | `true` | Upload drawings and `report.json`. |
| `pr-number` | triggering PR | Pull request to comment on. |
| `github-token` | `github.token` | |

## Outputs

| Output | |
| --- | --- |
| `changed-boards` | Number of boards with design changes. |
| `boards` | JSON array of the changed board paths. |
| `report-dir` | Directory holding the drawings, `report.json` and `comment.md`. |

## How drawings reach the comment

GitHub comments cannot embed image data, so the action commits the drawings to an orphan
`pcb-diff-assets` branch under `pr-<number>/` and links to them by commit. Each run replaces that
pull request's folder. The commit is built from blobs and a private index, so your checkout is
never touched. The branch only grows; delete it at any time to reclaim space (old comments lose
their images).

Pull requests from forks get a read-only token: the action then cannot push drawings or comment,
warns, and leaves the report in the job summary and the artifact. Do not switch the workflow to
`pull_request_target` to work around that, because it would run the fork's files with a write
token.

Text taken from board files (references, values, footprints, net names, paths) is always rendered
as inline code, so a board cannot inject mentions, links or HTML into the comment.

## Limits

- PCB only: schematic (`.kicad_sch`) changes are not drawn yet.
- Drawings are footprint pads, copper, vias, zones and the outline. There is no silkscreen, and
  all copper layers are drawn together.
- A file whose text changed without a part, copper, net or outline change is listed as "touched
  without design changes".
- Runs on Linux runners. Other runners need `rsvg-convert` on the PATH, or `image-format: svg`.

## Development

```sh
bun install
bun test
bun run typecheck
```

The diff engine comes from [fabPlane/fabdesk](https://github.com/fabPlane/fabdesk)
(`packages/board-diff`). Licensed under Apache-2.0.
