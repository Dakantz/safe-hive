# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal sandbox for running coding agents (Claude Code, `pi`) inside a Docker container per project. No build system, tests, or linter: it's a Fish launcher script, a Dockerfile, and config/state directories that get bind-mounted into containers.

## Commands

```fish
bin/hive build            # build image `benedikt-agent` from Dockerfile.base (passes host UID/GID)
bin/hive                  # start/attach container for $PWD and run `claude`
bin/hive pi               # run pi instead
bin/hive --shell -- 'cd x && npm test'   # run via bash -lc
bin/hive -v ../data <cmd> # extra mount (leading flag only, applies at container creation)
bin/hive list | stop | rm | reconnect
bin/ollamad start|stop    # macOS host only: install ollama.plist as a LaunchDaemon (needs sudo)
```

`hive build` hardcodes `~/agents` as build context, so this repo must live at `~/agents`.

## Architecture

- **`bin/hive`** (Fish). One long-lived container per working directory, named `benedikt-agent<pwd-with-non-alnum→->`. The container runs `sleep infinity`; every invocation is a `docker exec`, so agent exits never stop the container. Mounts are fixed at creation: requested `-v` volumes are stored in the `hive.volumes` label and a mismatch with an existing container is a hard error (fix: `docker rm -f <name>`). Flags (`--root`, `--shell`, `-v`) are parsed before subcommand dispatch; `--` forces everything after it to be a container command.
- **Shared agent state** is bind-mounted from this repo into every container: `.claude/`, `.claude.json`, `.pi/`, `.history`, `.bash_history`. So these directories are live config for all containers, not throwaway files. `.pi` is gitignored; `.claude*` are untracked.
- **Container hardening**: `--cap-drop=ALL`, `--tmpfs /tmp`, `--network=host`, cwd mounted at the same absolute path. `--root` adds `--user root --privileged`.
- **`Dockerfile.base`**: Ubuntu, renames the `ubuntu` user to `benedikt` with host UID, installs toolchains (node, python, Java 25/maven, Firefox, Chromium, GDAL, typst, bubblewrap), runs `install-dependencies.sh` (geckodriver, bun, uv), copies `.agents/` (skills) into `~/.agents`, then installs pi into `~/.local/share/pi-agent` (outside `~/.pi`, because hive mounts over `~/.pi`) and Claude Code.
- **`.agents/skills/`**: agent skills baked into the image (`puppeteer` driven by bun, `paper-editing-help`). Changes require `hive build` and recreating containers.

## Gotchas

- `--image` is documented in `hive --help` but its parsing is commented out; image is always `benedikt-agent`. `rm` works but isn't in the help.
- `install-dependencies.sh` downloads the `linux-aarch64` geckodriver: the image assumes an ARM host (Apple Silicon).
- `UV_PROJECT_ENVIRONMENT=.uv-agent` in containers, so uv venvs don't collide with the host's `.venv`.
