# Status

<!-- Owner: Claude Code. Rewritten by /handoff at the end of each session. -->

Last updated: 2026-11-29, machine: Studio, commit: 1a43c9e (`main` up to date with `origin/main`, clean tree before this handoff). Steps 1-9 done. Closing is done by the Project (see Next).

## Done

- Step 1 (scaffold). `.gitignore` drafted by Code, reviewed by James, committed in `ae3e293`. `.pixi/` ignores the whole Pixi folder; `.pixi/config.toml` is not tracked.
- Pixi: official installer (`~/.pixi/bin/pixi`) on all three machines, 0.85.0 on the Studio, MacBook and PC (upgraded by James in step 6c; `pixi --version` checked by Code on all three over SSH, 2026-11-26).
- Non-interactive SSH: `pixi`, `git` and `tmux` found on the PC and the MacBook (used by Code for the step 7 re-run). After the 2026-11-26 `~/.zshenv` decision (decisions.md), checked by Code on 2026-11-27: `docker` resolves to `~/.orbstack/bin/docker` in a non-interactive shell on the MacBook (local `zsh -c`) and over `ssh studio`; `orb status` is `Running` on both; `ssh ubuntu-pc` prints `NXF_APPTAINER_CACHEDIR=~/.apptainer/nxf-cache`. Not yet checked: `ssh macbook 'command -v docker'` from another machine, and a Nextflow run on the PC using the cache.
- Step 2 (Pixi environment), committed in `275e6ce`, changed in steps 6b and 6c: `pixi.toml` with `requires-pixi = ">=0.85.0"`, platforms `osx-arm64` and `linux-64`, tasks `test-snakemake`, `test-nextflow`, `test` (depends on both); `pixi.lock` (lock version 7); `.gitattributes` from `pixi init`.
- Step 3 (Snakemake hello-world), written by James, committed in `d5cd866` and `2af6321`: `workflow/Snakefile` (`write_greeting` with `{params.txtstring:q}`, `transform_greeting` with `tr`, `rule all`); `config/config.yaml` keys `pathvars.outdir = "results/snakemake/helloworld"` and `txtstring = "Hello World"`.
- Step 4 (Nextflow hello-world), committed in `5ba3d46`, `f6ee037`, `2379f9e`: `workflow/main.nf` (written by James; typed `params { greeting: String }`, processes `sayHello` and `convertToUpper`, `publish:` / `output { }` to `helloworld`); `workflow/nextflow.config` (drafted by Code, reviewed by James): `params.greeting = 'Hello World'`, `outputDir = 'results/nextflow'`, `process.container = 'bio-project-template:dev'`, profiles `test`, `docker`, `docker_amd64`, `apptainer`. Keys for the template `CLAUDE.md`: `params.greeting`, `outputDir`. Known limit accepted by James: greetings containing `$`, `` ` ``, `"` or `\` are changed by bash.
- Step 5 (container), committed in `635d48b`: `containers/Dockerfile` is `FROM ubuntu:24.04` with OCI labels (title, description, licence MIT) and no added tools. `pixi run test-nextflow` stays on `-profile test,docker`; on the Macs it runs with Docker's platform-mismatch warning.
- Step 6 (CI), committed in `20ad230`: `.github/workflows/ci.yml` on push and pull request, `ubuntu-26.04`, actions pinned by SHA, builds `bio-project-template:dev`, then `pixi run test`.
- Step 6b (template finalisation), committed in `1ef68ed` and `eefce5b`: full `snakemake = "9.27.*"` in place of `snakemake-minimal`; `.editorconfig` (`*.md` keeps trailing whitespace, `pixi.lock` rules `unset`, indentation left commented out); CI step "Check whitespace" (`git diff --check 4b825dc642cb6eb9a060e54bf8d69288fbee4904`, `*.md -whitespace` in `.gitattributes`, `pixi.lock` skipped through `-diff`). The `python = "3.14.*"` pin added in 6b was replaced in 6c.
- Step 6c (Pixi 0.85.0 and Python 3.13), committed by James in `0d0466f`:
  - (a) James upgraded Pixi on the Studio and the PC to 0.85.0 (MacBook already on it).
  - (b) Edits drafted by Code, reviewed by James: `requires-pixi = ">=0.85.0"` and `python = "3.13.*"` in `pixi.toml`, `pixi-version: v0.85.0` in `ci.yml`. The comments stay as decided; James left the Python comment (`pixi.toml` lines 21-22) unchanged.
  - (c) James ran `pixi lock`, `pixi install --locked` and `pixi run test` on the Studio (passed, reported by James). Code checked the lock: `python-3.13.18…cp313` for both `linux-64` and `osx-arm64`; Snakemake 9.27.2 and Nextflow 26.10.7 unchanged; 16 packages per platform changed only from a `py314` build to a `py313` build at the same version. One `py314` string remains, `linux-64/icu-79.1-py314hb486520_0`: a C library with no Python dependency in the lock, present since `275e6ce`; not raised.
  - New `pixi.lock` SHA-256 `ea43a39e2527de528bb6ef472604c97056d6ff11185da09cf36d287c06b0d7ba` (same in the committed `0d0466f`).
- Step 7 (cross-machine run), re-run at `0d0466f` with the step 6c lockfile: same lock hash, Python 3.13.18 and full `pixi run test` passing on the PC and the MacBook (run by Code over SSH), and on the Studio (see Results and Deviations). The first run at `eefce5b` (lock `0c6d6ca3…`) passed on all three.
- Step 8 (smoke test), `nf-core/demo` 1.2.0 with the template's Pixi Nextflow 26.10.7, launched from `~/scratch/nfcore` with `-w ~/scratch/nfcore/work`: 8 of 8 tasks on the Studio, the MacBook and the PC (see Results). The 8 is FASTQC ×3, SEQTK_TRIM ×3, COWPY ×1, MULTIQC ×1: the test samplesheet (`conf/test.config` input) has 4 rows but 3 samples; the two `SAMPLE3_SE` rows are merged (FASTQC shows 3 of 3).
- Step 9 (README), written by James with Code as tutor, committed in `6f23fb5`, `eea9ee6` and `1a43c9e`:
  - Opens with a one-line description of what the template provides and no question line, then requirements with install links (Pixi `>=0.85.0`, OrbStack on the Macs, Docker Engine on Linux, optional Apptainer). This matches the changed `brief.md` criterion (decisions.md 2026-11-29).
  - CI status badge under the title (`1a43c9e`): image `actions/workflows/ci.yml/badge.svg`, linked to the CI workflow page. No `?branch=` filter, so it shows the latest run on any branch (James's choice). CI run 46295064005 green on `1a43c9e` (checked by Code with `gh run list`).
  - Sections: `## Quick Start` (`pixi install --locked`, `docker build --platform linux/amd64 -t bio-project-template:dev containers/`, `pixi run test`), `## Create a new project from template` (Use this template; rename the image tag in `ci.yml` and `nextflow.config`; project name in `pixi.toml` and `containers/Dockerfile`; replace the template README with the project's own; layout tree; ignored `results/`, `work/`, `data/`), `## Platform specific notes`, `## NF-Core demo`, `## Coding agent workflow notes`, `## License`.
  - Design step 9 items present (checked by Code): image build before the Nextflow test, platform-mismatch warning on the Macs, no Apptainer cache set by the template, tag-rename list and replace-the-README step as in design step 9.
  - Design check "a fresh clone follows the README and the tests pass": passed on the Studio at `8a247d7` (see Results). Not re-run after `eea9ee6` and `1a43c9e`; neither diff touches the Quick Start section (checked by Code: `eea9ee6` changes the intro and the create-a-project steps, `1a43c9e` adds the badge line).
- Project decisions of 2026-11-29 (`ff586e2`) read in this session's `/sync-context`: README opening, tag-rename list, build record kept in the Dev Setup hub at close. All inbox entries except the tmux one are Resolved.

## In progress

- None.

## Blocked

- None.

## Deviations from the design

- Step 7 re-run on the PC and the MacBook was run by Code over SSH in `tmux`, at James's request (design says James runs). On the MacBook, Code set `PATH=/usr/local/bin:$PATH` for that run only (no file changed) and started OrbStack with `orb start`; OrbStack was left running.
- Step 7 on the Studio: `pixi run test` passed on the working tree before the commit, with the same lock hash as `0d0466f` (reported by James). Not re-run from a clean tree at `0d0466f`.
- For the step 7 re-runs, Code moved each machine's old `results/` to `results.prev-eefce5b/` so Snakemake reran; both folders (4 hello-world text files each) were deleted afterwards at James's request. `git status` clean on the PC and the MacBook afterwards.

## Results

| Output | Host | Path | Produced by (command, commit) |
|---|---|---|---|
| Step 2 check passed: `pixi install --locked` ok; Nextflow 26.10.7, Snakemake 9.27.2 | Studio | `.pixi/envs/default` (ignored) | `pixi install --locked`; `275e6ce` |
| Step 3 check passed: `hello_rule_1.txt` = `Hello World`, `hello_rule_2.txt` = `HELLO WORLD` | Studio | `results/snakemake/helloworld/` (ignored) | `pixi run test-snakemake`; `2af6321` |
| Step 4 check passed with `ubuntu:24.04` | Studio | `results/nextflow/helloworld/` (ignored) | `pixi run test-nextflow`; `f6ee037` |
| Step 5 image built: `bio-project-template:dev`, `amd64` | Studio, PC | Docker image store | `docker build [--platform linux/amd64] -t bio-project-template:dev containers/`; `635d48b` |
| CI run 45719956294 green (step 6) | GitHub Actions | runner workspace (not kept) | `.github/workflows/ci.yml`; `20ad230` |
| Step 6b(a) check passed: `pixi lock`, `pixi install --locked`, `pixi run test` ok (reported by James); Python 3.14.10 for both platforms (checked by Code) | Studio | `.pixi/envs/default` (ignored) | `pixi lock && pixi install --locked && pixi run test`; working tree later committed as `1ef68ed` |
| CI run 45792921356 green | GitHub Actions | not kept | `ci.yml`; `1ef68ed` |
| CI run 45795842749 green: "Check whitespace", image build and `pixi run test` succeeded; Pixi cache restored (checked by Code with `gh run view`) | GitHub Actions | not kept | `ci.yml`; `eefce5b` |
| Step 6b(c) whitespace check tested in a scratch clone: passes on the repo, fails (exit 2) on trailing spaces in `workflow/Snakefile`, ignores them in `README.md` and `pixi.lock` (checked by Code) | Studio | scratch clone (not kept) | `git diff --check 4b825dc642cb6eb9a060e54bf8d69288fbee4904`; `eefce5b` |
| Step 7 (first run) passed on PC, Studio and MacBook with lock `0c6d6ca335460d18fa834cfa5e28f38480a714ba3590f81f8c5727e541605c7e`, Python 3.14.10 (PC checked by Code over SSH; Studio and MacBook reported by James). PC image ID was `b8454587947c` (differs from step 5's `95c67e2fa729`; cause not checked) | PC, Studio, MacBook | `results/` (ignored); PC log `~/step7-test.log` | `docker build … && pixi install --locked && pixi run test`; `eefce5b` |
| Step 6c check passed: `pixi lock`, `pixi install --locked`, `pixi run test` ok (reported by James); lock has Python 3.13.18 for both platforms (checked by Code) | Studio | `.pixi/envs/default` (ignored) | `pixi lock && pixi install --locked && pixi run test`; working tree committed as `0d0466f` |
| CI run 45878616032 green in 33 s: "Set up Pixi" logged `Pixi version: 0.85.0` and `Cache miss` (new lock hash); job conclusion success (checked by Code with `gh run view`; individual step logs beyond Pixi setup not opened) | GitHub Actions | not kept | `ci.yml`; `0d0466f` |
| Step 7 re-run PC: fast-forward to `0d0466f`, clean tree, lock `ea43a39e…`, Pixi 0.85.0, Python 3.13.18, Snakemake 9.27.2 3 of 3 steps, Nextflow both processes ✔, `EXIT=0`, outputs `Hello World` / `HELLO WORLD` for both workflows; image `amd64` ID `b8454587947c` (checked by Code) | PC | `~/repos/bio-project-template/results/` (ignored); log `~/step7b-test.log` | `git pull --ff-only && pixi install --locked && pixi run test` in `tmux` session `step7b` (run by Code); `0d0466f` |
| Step 7 re-run MacBook: same checks as the PC, all passed, `EXIT=0`; image `amd64` ID `ac8362a23b22` (checked by Code) | MacBook | `~/repos/bio-project-template/results/` (ignored); log `~/step7b-test.log` | same, with `PATH=/usr/local/bin:$PATH`, in `tmux` (run by Code); `0d0466f` |
| Step 7 re-run Studio: `pixi run test` passed with lock `ea43a39e…` (reported by James) | Studio | `results/` (ignored) | `pixi run test`; working tree later committed as `0d0466f` |
| Step 8 Studio: 8 of 8 tasks, "Pipeline completed successfully" (pasted by James); trace has 8 rows; log shows Nextflow 26.10.7, `revision: 1.2.0` (checked by Code). Peak RSS: MULTIQC 1 GB (highest), FASTQC 420-571 MB | Studio | `~/scratch/nfcore/results/demo/` (outside the repo) | `pixi run -m ~/repos/bio-project-template nextflow run nf-core/demo -profile test,docker,emulate_amd64 --outdir ~/scratch/nfcore/results/demo -w ~/scratch/nfcore/work -r 1.2.0`, from `~/scratch/nfcore`; template `0d0466f` |
| Step 8 MacBook: 8 of 8 (pasted by James); trace 8 tasks `COMPLETED`, exit 0; Nextflow 26.10.7, `revision: 1.2.0`, `-profile test,docker,emulate_amd64`; no WARN lines in `.nextflow.log` (checked by Code over SSH) | MacBook | `~/scratch/nfcore/results/demo/` | same command as the Studio (run by James); template `0d0466f` |
| Step 8 PC: completed successfully (reported by James); trace 8 tasks `COMPLETED`, exit 0; Nextflow 26.10.7, `revision: 1.2.0`, `-profile test,apptainer`; one WARN: Apptainer cache directory not defined, images stored in `~/scratch/nfcore/work/singularity` (checked by Code over SSH; since fixed by `NXF_APPTAINER_CACHEDIR`, decisions.md 2026-11-26) | PC | `~/scratch/nfcore/results/demo/` | same command with `-profile test,apptainer`, in `tmux` (run by James); template `0d0466f` |
| Step 9 fresh-clone check passed: clone at `8a247d7`, clean `git status`, lock `ea43a39e…`; Snakemake 3 of 3 steps, Nextflow `sayHello` and `convertToUpper` `COMPLETED` exit 0; outputs `Hello World` / `HELLO WORLD` for both workflows; image `bio-project-template:dev` `amd64`, ID `88f3044a17a4` (run reported successful by James; files and logs checked by Code). Image creation date shows 2026-11-10, before the Dockerfile existed, so whether `docker build` ran fresh in this clone is not confirmed; cause not checked | Studio | `~/scratch/readme-check/bio-project-template/` (`results/`, `work/`, `.nextflow.log`, `.snakemake/log/`) | README Quick start steps, from the clone root (run by James); `8a247d7` |
| `~/.zshenv` 2026-11-26 lines in effect: `docker` = `~/.orbstack/bin/docker` and `orb status` `Running` on the MacBook and the Studio; `NXF_APPTAINER_CACHEDIR=~/.apptainer/nxf-cache` on the PC (checked by Code) | MacBook (local), Studio and PC (over SSH) | none | `zsh -c 'command -v docker; orb status'`, `ssh studio 'command -v docker; orb status'`, `ssh ubuntu-pc 'echo $NXF_APPTAINER_CACHEDIR'`; `25ac9d2` |
| CI runs green after the README and closeout commits: 46293520427 (`eea9ee6`), 46294485297 (`ff586e2`), 46295064005 (`1a43c9e`, CI badge); badge verified passing on GitHub (reported by James) | GitHub Actions | not kept | `ci.yml`; `eea9ee6`, `ff586e2`, `1a43c9e` (checked by Code with `gh run list`) |

## Hours

<!-- One row per session. Ask James; never estimate. Write "unknown" if he does not know. -->

| Date | Session hours | Cumulative | Notes |
|---|---|---|---|
| 2026-11-23 | 0.75 | 0.75 | /sync-context, step 1 scaffold, `.gitignore` drafted and committed |
| 2026-11-24 | 2.5 | 3.25 | /sync-context, Pixi versions on 3 machines, step 2 `pixi.toml`/`pixi.lock` committed, step 3 Snakefile started |
| 2026-11-24 (continued) | 1 | 4.25 | Work after the first handoff: config `pathvars`, step 3 dry run and test passed |
| 2026-11-24 (third) | 0.5 | 4.75 | Rerun triggers (`params`, `--list-changes`), shell quoting and `:q`, trailing whitespace |
| 2026-11-24 (fourth) | 2 | 6.75 | Step 3 committed; step 4 started: `main.nf` processes, typed params, workflow outputs |
| 2026-11-25 | 3 | 9.75 | Step 4 finished (`nextflow.config`), step 5 Dockerfile built on Studio and PC, PC Nextflow test, step 6 CI green |
| 2026-11-26 | 1.5 | 11.25 | /sync-context, step 6b (full Snakemake, Python pin, `.editorconfig`, CI whitespace check), step 7 on PC, Studio and MacBook |
| 2026-11-26 (second) | 2.5 | 13.75 | /sync-context, step 6c (Pixi 0.85.0, Python 3.13, relock), step 7 re-run over SSH, nf-core intro, step 8 on all three, reading run outputs |
| 2026-11-27 | 0.5 | 14.25 | MacBook: pull, /sync-context (OrbStack PATH, Apptainer cache decisions), step 9 README outline |
| 2026-11-29 | 0.5 | 14.75 | Studio: /sync-context (no Project changes), step 9 fresh-clone check of the README passed |
| by 2026-11-29 (added late) | 2 | 16.75 | MacBook: James wrote the README (committed in `6f23fb5` on 2026-11-29); session not logged at the time, exact date not recorded |
| 2026-11-29 (second) | 0.25 | 17 | Studio: /sync-context (README and build-record decisions), CI badge in README (`1a43c9e`), handoff |

## Next

1. For the Project: closing. Keep the build context as the record in the Dev Setup hub (`claude/phase-0-build-context.md`, plus this `status.md` and `inbox.md`), restore the placeholder context files (the restored `CLAUDE.md` keeps Tutor mode), set the "Template repository" flag on GitHub, tag `v0.1`.
2. For the Project: the one Open inbox entry (Shift+Return in tmux) belongs to the dotfiles repo and the Dev Setup hub, not this template.
3. Optional before the tag: re-run the fresh-clone check on the final README (`1a43c9e`), on the Studio or on the PC (native amd64 build). Not required by the design. Also not yet checked: `ssh macbook 'command -v docker'` from another machine, and a Nextflow run on the PC that fills `NXF_APPTAINER_CACHEDIR`.
4. Optional cleanup (James's choice): `~/scratch/readme-check` on the Studio; `~/scratch/nfcore` on the Studio, MacBook and PC; `~/step7b-test.log` on the PC and MacBook.
5. Optional (curiosity, not a design step): repeat the smoke test on one machine to see run-to-run spread of FASTQC peak RSS (420-571 MB across machines, no pattern).
