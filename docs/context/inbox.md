# Inbox

<!-- Owner: Claude Code. Questions and proposed design changes for the Claude Project.
     The Claude Project resolves each entry, records the outcome in decisions.md or design.md,
     and marks it Resolved here on the next push. -->

## Open

<!-- ### YYYY-MM-DD: <title>
- Context: <what was found>
- Question or proposal: <...>
- Impact if ignored: <...> -->

### 2026-11-29: Shift+Return does not insert a new line in Claude Code inside tmux
- Context: on the MacBook, Claude Code runs inside tmux 3.8 (outer terminal Ghostty, going by `~/.tmux.conf`), and Shift+Return no longer inserts a new line. By default tmux does not pass extended key codes such as Shift+Return through. `~/.tmux.conf` is a symlink into the dotfiles repo and has no `extended-keys` setting (checked by Code). Workaround meanwhile: type `\` then Return.
- Question or proposal: this belongs to the dotfiles repo, not this template. Add to the shared `~/.tmux.conf`: `set -g extended-keys on` and `set -as terminal-features 'xterm*:extkeys'` (for Ghostty, `xterm-ghostty:extkeys` may be needed to match its TERM), then restart the tmux server. Not tested by Code. Record it in the Dev Setup hub if it works.
- Impact if ignored: multi-line prompts in Claude Code inside tmux need the `\` workaround on every machine that uses the shared config.

## Resolved

### 2026-11-29: README opens with a description, not the question
- Outcome (brief.md success criteria, decisions.md 2026-11-29): the README opens with what the template provides; no question line.

### 2026-11-29: README not listed as a place to rename the image tag
- Outcome (design step 9, decisions.md 2026-11-29): the README is dropped from the tag-rename list; the create-a-project steps say to replace the template README (done in `eea9ee6`).

### 2026-11-26: `docker` not found over non-interactive SSH on the MacBook
- Outcome (CLAUDE.md, decisions.md 2026-11-26): guarded `~/.orbstack/bin` in the shared `~/.zshenv`; OrbStack starts at login on both Macs; check `orb status` before a remote Docker run. Checked by Code on 2026-11-27 (status.md Results).

### 2026-11-26: No Apptainer cache directory on the PC
- Outcome (design Interfaces, decisions.md 2026-11-26): `NXF_APPTAINER_CACHEDIR=$HOME/.apptainer/nxf-cache` in the shared `~/.zshenv`, PC only; the template sets no `cacheDir`. Variable checked by Code on 2026-11-27; a run that fills the cache not yet checked.

### 2026-11-26: Python pinned to 3.14 in `pixi.toml`
- Outcome (CLAUDE.md, design step 2 and 6c, decisions.md 2026-11-26): pinned to `python = "3.13.*"` instead, for stability; changing it is a hub decision. Done in `0d0466f`.

### 2026-11-26: MacBook runs Pixi 0.85.0
- Outcome (design step 6c, decisions.md 2026-11-26): the same-version rule stands; the Studio, PC and CI moved up to 0.85.0 and `requires-pixi = ">=0.85.0"`. Done in `0d0466f`.

### 2026-11-23: Pixi install method differs between machines
- Outcome (decisions.md 2026-11-25): official installer on every machine, upgrades deliberate. Homebrew Pixi removed from the MacBook on 2026-11-26. See the 2026-11-26 entry on the MacBook version.

### 2026-11-24: `.gitattributes` is not in the plumbing list
- Outcome (CLAUDE.md, decisions.md 2026-11-25): `.gitattributes` and `.editorconfig` are plumbing files.

### 2026-11-24: Switch to full Snakemake after Phase 0
- Outcome (design step 6b): moved before step 7. Done in `1ef68ed`.

### 2026-11-24: Add an `.editorconfig` to the template
- Outcome (design step 6b): `.editorconfig` plus a CI whitespace check. Done in `eefce5b`.

### 2026-11-24: Step 4 check needs a container before step 5 makes one
- Outcome (design step 4, decisions.md 2026-11-25): recorded as done.

### 2026-11-25: How later projects install tools into the container
- Outcome (design step 5, decisions.md 2026-11-25): no tools in the Phase 0 image; default for later projects is Pixi from the same `pixi.lock`, to confirm in Phase 3.

### 2026-11-25: CI step order and the image name in `nextflow.config`
- Outcome (design step 6, decisions.md 2026-11-25): build the image, then `pixi run test`. Projects rename the tag in their create-a-project steps; digest pinning when images are first pushed.

### 2026-11-25: Image label for the repo URL
- Outcome (CLAUDE.md, decisions.md 2026-11-25): the GitHub handle and repo URL may appear; the `source` label is added when images are first pushed.
