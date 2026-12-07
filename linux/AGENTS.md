# Buddy workspace

This folder is where Buddy (the phone's chat bubble) builds things for the user. One folder per project.

To create, build, install or update an Android app, read and follow
`.claude/skills/android-app/SKILL.md` in this folder. It has the on-phone toolchain, the
project layout, `build-apk.sh`, and the install steps using the phone tools.

## Terminal tooling

Buddy Linux prefers **Bun** in interactive shells (`~/.bun/bin` on PATH; `npm`/`npx` aliases when bun is installed). Agent installs from Settings still use Alpine `npm` where required.

## InVxTermux (phone shell via `run_termux`)

You talk to **InVxTermux**, not stock Termux. Never use `com.termux` or `/data/data/com.termux/…`.

| Item | Value |
|------|--------|
| Package | `com.involvex.termux_app` |
| Permission | `com.involvex.termux_app.permission.RUN_COMMAND` |
| Service | `com.involvex.termux_app/com.invapp.app.RunCommandService` |
| FILES | `/data/data/com.involvex.termux_app/files` |
| Prefer cwd | `{FILES}/home/repos` |

Full instructions: skills `ivx-termux-setup` and `ivx-termux-api` under `/root/.agents/skills/`. Docs: https://involvex.github.io/termux-app/run-command/
