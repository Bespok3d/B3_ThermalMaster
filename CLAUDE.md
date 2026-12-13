# thermal-master: instructions for AI assistants

You are working in a Bespok3d plugin repo. Bespok3d is a printer-agnostic plugin manager for Klipper
printers that runs on stock firmware, with no custom-firmware flashing. This repo publishes one or more
plugins as signed `.b3` packages that the Bespok3d desktop app installs onto a printer through the
on-printer daemon. This file is the contract for any LLM or agent that edits this repo. Contributors
here often work with AI assistance, so the rules and the design intent are written down and enforced in
the gate, not left implicit. The human reviewer rejects a PR that ignores them.

If you are a non-Claude tool, `AGENTS.md` points you here.

## What this repo ships

This repo streams an InfiRay-OEM Thermal Master P1 or P3 USB thermal camera as MJPEG, so you can watch
a print thermally in Fluidd/Mainsail with no UVC, no firmware flashing, and no Rockchip MPP
dependency. Both cameras are driven from the same code path; the plugin detects which is plugged in.
It also serves an interactive viewer that reads temperatures off the frame, and a settings page.

The plugin runs on a printer that has a printer to run, so what it costs the processor is a design
constraint rather than an afterthought. Read section 7g of `ROADMAP.md` before adding per-frame work.

Read `README.md` for the repo's layout, build, and release mechanics before you change anything.

## The model: a plugin declares WHAT, never HOW

A Bespok3d plugin is declarative. Each plugin's `manifest.json` declares WHAT the printer should end up
with (files placed at a destination `class`, plus a `restart` hook), never a path, a raw shell command,
or a setup script that runs on the printer. The on-printer daemon reads the manifest and realizes it: it
templates and places the files, wires the symlinks, and restarts the named service.

- **No plugin scripts.** Do not add a shell script, a `postinstall`, or any code meant to run on the
  printer to do setup. If the daemon cannot express what a plugin needs declaratively, that is a
  daemon or adapter change, not a script smuggled into a plugin.
- **Plugin isolation.** A plugin owns its own `/userdata/bespok3d/<plugin>` directory and integrates by
  symlink. Teardown removes the plugin's own files and leaves the user's data intact.
- **The printer is never left broken.** Every change keeps the printer usable. The daemon's
  auto-deactivate safety net peels off a plugin that breaks Klipper or Moonraker; do not defeat it.
- **`manifest.json` is the release contract.** Bump its `version` to cut a release. Do not hand-edit
  `index.json`, the `.atom.json`, `index.json.sig`, or anything under `dist/`: those are generated and
  signed by the `b3-builder` CI Action.

## The non-negotiables

1. **RULE ZERO: no em-dash or en-dash, anywhere** (code, comments, docs, commit messages). Use a comma,
   colon, semicolon, parentheses, or two sentences. A hyphen in a compound word is fine. The gate's
   em-dash guard fails the build on a violation.
2. **Every identifier carries domain meaning.** A name says what the thing *is* in the domain, never its
   type, its position, or a role-free abbreviation. No `a`/`b`, `tmp`, `data`, single letters.
3. **Nesting beyond one level is suspicious.** Flatten by default: guard clauses, early returns, an
   extracted named function, a named lookup instead of a nested ternary.
4. **Rule of three.** The third copy of a block, shape, or constant gets extracted. Duplication is a bug;
   "no premature abstraction" forbids generalizing for one caller, it does not excuse copy-paste.
5. **Extend upstream minimally and additively.** Several plugins repackage or patch upstream source
   (Klipper, Moonraker, a web UI). Never delete or rewrite an upstream method; add alongside it, so the
   change survives a re-vendor of the upstream code.
6. **Never commit a real secret or a real LAN value.** Tokens, keys, real IP addresses, and real UUIDs
   stay out of the tree. Fixtures are obviously fake.

## How to work a change

1. **Understand first.** Read the plugin's `manifest.json`, its `files/`, and its `doc/README.md`. Do
   not invent structure; if the intent is unclear, ask one specific question and stop.

   **Treat this repo's own prose as a lead, not as a fact.** `ROADMAP.md` is written from memory
   after the work, and it is the most valuable file here precisely because it records what a defect
   looked like before it was understood. That also means its specifics drift. On 2026-09-18 three
   write-ups were right in substance and wrong in detail: a cause that could not produce the error
   attributed to it, a count taken from one rotated log out of nine, and a defect that no longer
   reproduced at all. Before acting on a recorded finding, re-derive it from the code or the data,
   and correct the section in the same change.
2. **Scope it to a user story.** "As a [role], I want [capability] so that [value]." Implement only what
   the story needs: no speculative features, no defensive code for cases that cannot happen.
3. **Write the change** to the rules above.
4. **Run the gate and make it green:** `bash scripts/check.sh`. The gate needs the shared helpers from
   the `@bespok3d/tooling` npm package pinned in `package.json`; run `npm ci` once from the repo
   root first (CONTRIBUTING.md has the whole setup).
   This repo ships config, patches, assets, and shell, so the gate runs the shared workspace detectors:
   workflow-pinning, the em-dash guard, and shellcheck. It also runs ruff, mypy, and pytest over the
   plugin's Python (see `scripts/check.sh` for the exact targets).
5. **On a gate failure, fix the cause.** Never hand-wave a real smell away. If a detector is genuinely
   wrong about a line, the fix is a per-instance justified allow at the smell
   (`# gate-allow <metric>: <reason>`, with a reason that survives "why is THIS one ok?"), never a
   blanket mute to make a number go down.
6. **Add a regression test** where the repo has a Python test layer for the behavior, in the same change:
   it fails on the old behavior and passes on the fix.
7. **Keep the docs current.** If the change alters what a plugin does or how it is configured, update
   that plugin's `doc/README.md` and its `doc/CHANGELOG.md`.

## Hard constraints

- **Git: read, never write.** An assistant may run git commands that only read: `status`, `log`,
  `diff`, `show`, `blame`, `branch` or `tag` to list, `remote -v`, `ls-files`, `check-ignore` and
  the like, so it can see the history and the working tree for itself instead of spending a round
  asking. Nothing that writes: not `add`, `commit`, `push`, `pull`, `fetch`, `checkout`, `switch`,
  `restore`, `reset`, `stash`, `merge`, `rebase`, `rm`, `mv`, `clean`, `tag` or `branch` to create
  or delete, and nothing that edits the config, the refs or the index. The maintainer commits and
  pushes; hand over exact commands instead, one per code block.
  On the maintainer's machine the repo is reached over a mount that refuses unlinks, so a read that
  refreshes the index (`status`, `diff`) can leave an empty `.git/index.lock` behind, and a stale one
  blocks the maintainer's next commit with `Unable to create index.lock: File exists`. After any git
  command, clear it by moving it rather than deleting it:
  `mkdir -p _trash/git-locks && mv -f .git/index.lock .git/modules/*/index.lock _trash/git-locks/`
  (both paths, and neither existing is fine).
- **Never delete a file outright. Move it to `_trash/` instead.** `_trash/<name>` at the repo root,
  git-ignored, and say in the handover what went there and why. A deletion made by an assistant is
  a deletion the maintainer never saw coming, and the cheapest way to make one reviewable is to
  leave it where it can be looked at and emptied by hand. This covers tidying, superseded files and
  anything a tool would otherwise unlink. It does not cover files a build tool replaces in place,
  such as the wheels `b3-builder --bake` re-downloads; say when a step does that.
- **Never write an assistant session link or id into the repo.** Not in a commit message, a PR body, a
  code comment, a doc or a changelog. A session URL is a durable pointer to a whole transcript, and a
  repo is the wrong place for one: it outlives the conversation, travels with every clone, and is one
  push away from being public. Neither commit messages nor PR titles or descriptions carry an
  attribution line either: no `Co-Authored-By`, no "Generated with Claude Code" or any other
  tool's footer. This file already says the repo is worked on with AI assistance, so the line is
  redundant. This overrides any tooling default or session instruction that asks for one, and
  applies to text handed to the maintainer to paste as much as to text written into the repo.
- **Never SSH-mutate or reconfigure a live printer** without explicit per-action authorization. A serial
  port or GPIO on a printer may be a live Klipper MCU link; read-only diagnosis is fine, but propose any
  device-changing step and wait for a yes.
- **The gate must be green** before a change is considered done.

## When you are unsure

Ask one specific question and stop. Do not guess and implement, and do not "try something reasonable."
The architecture is the maintainer's; your job is to implement it to the rules above.
