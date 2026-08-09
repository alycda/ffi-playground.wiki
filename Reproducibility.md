# Reproducibility & Support Matrix

Who runs this repo how, on what, and which check proves it works.

The **attendee contract** is deliberately small: `rustup` + `cargo` + a C
compiler + `git` + `cbindgen` — the five-row table in the
[[Workshop Setup Guide|Workshop-Setup-Guide]], verified by
`./scripts/self-check.sh` (or its wrapper, `just check`). Everything else in
the repo exists to make that contract *reproducible*, not to grow it: nothing
attendee-facing requires nix, direnv, or any presenter tooling.

## The paths

The repo README offers four provisioning routes. They serve different people:

| Path | Who | Platforms | What it is |
|---|---|---|---|
| **💀 Manual** | Attendees (this *is* the contract) | macOS, Linux, Windows via WSL2 | Install the five tools yourself; run the self-check. The presenter-tool rows in the README's manual table (`presenterm`, `mdbook`, `cheat`, `asciinema`, `tmux`) are for running the *deck and book*, not the exercises — skip them unless you want them |
| **Nix (`shell.nix`)** | Anyone who already has nix; the facilitator | macOS, Linux, WSL2 | One command, whole toolchain incl. presenter tools. Convenience layer over the same contract — never a prerequisite. Unpinned today; pinning is [#6](https://github.com/alycda/ffi-playground/issues/6) |
| **Devcontainer** | Clean-room users; anyone without local install appetite | Anywhere Docker runs | `.devcontainer/` — installs nix + home-manager *inside* the container. Slow first build; the `ANTHROPIC_API_KEY` prompt is optional and nothing in the workshop reads it |
| **Codespaces** | Safety net under evaluation | Browser | Same container, GitHub's hardware. Works but builds slowly without prebuilds — status in [#4](https://github.com/alycda/ffi-playground/issues/4) |

Platform notes that drove the split:

- **Windows doesn't support nix, but does support Docker** — WSL2 is the
  supported native path; the container is the fallback. 
- **Swift must run natively on macOS** (Xcode Command Line Tools), not via
  nix or Docker. Swift-in-nix-on-Linux breaks on glibc symbol conflicts, so
  containers don't attempt Swift. Swift track on Linux = a swift.org
  toolchain installed *outside* any container.
- **Fighting glibc is the agent's job** — an environment-debugging agent
  skill is planned as [#5](https://github.com/alycda/ffi-playground/issues/5);
  until then, open an issue with your `self-check` output.

## Language-track support

| Track (Exercise 3) | macOS | Linux (native/WSL2) | Container |
|---|---|---|---|
| Python | ✅ | ✅ | ✅ |
| Kotlin/JNI | ✅ (brew/sdkman JDK + kotlinc) | ✅ (sdkman) | ⚠️ install JDK + kotlinc yourself |
| Swift | ✅ native (Xcode CLT) | ⚠️ swift.org toolchain, outside any container | ❌ not supported (glibc conflicts) |
| Dart | ✅ | ✅ | ⚠️ install the Dart SDK yourself |

## What proves what

| Check | Proves | Status |
|---|---|---|
| `./scripts/self-check.sh` (a.k.a. `just check`) | The five-tool contract on *your* machine, including compiling and linking a real C executable — a broken SDK path can hide behind an installed compiler | ✅ live |
| Verify workflow (per-step CI: `cargo test` per step crate on ubuntu + macos; uniffi python on both OSes; kotlin on ubuntu with pinned kotlinc + JNA; swift on macos) | Every step folder builds and its binding tests pass on plain, non-nix GitHub runners — i.e., the vanilla path itself | ⏳ port pending — arrives with the step folders |
| Setup-guide-as-CI (a bare runner follows the setup guide literally) | The instructions attendees actually read, from scratch, on both OSes | ⏳ planned |
| `pages.yml` | The book builds and publishes | ✅ live |

CI runs on `ubuntu-latest` + `macos-latest` — plain rustup-style
environments, not nix, not containers — which is exactly the point: the
runners exercise the same vanilla path the attendee contract promises.

## Not supported, on purpose

- **Native Windows/MSVC** — WSL2 or a container instead.
- **Swift inside any container** — see the glibc note above.
- **Version pinning across the room** — `shell.nix` is unpinned today, so
  even nix users float on their channel. If identical versions across every
  laptop turn out to matter, that's a flake ([#6](https://github.com/alycda/ffi-playground/issues/6)),
  not more instructions.
