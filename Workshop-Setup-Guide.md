**Using Advent of Code as an FFI Playground** · RustConf 2026 · Tuesday, September 8, 9:00 AM–12:30 PM · Montreal

You'll build a working Rust FFI library from scratch: wrap a real Advent of
Code solution in a C glue layer, then call it from a language of your choice.
You'll leave with a working multi-language project, a replicable methodology,
and hands-on intuition for the pitfalls that make production FFI hard.

Doing the following **before you travel** means
you spend the workshop writing FFI, not fighting installers on venue Wi-Fi.

---

## 1. Required toolchain

You need all five of these. This is the whole contract:

| Tool | Install |
|------|---------|
| **Rust** (stable) | https://rustup.rs — then `rustup update stable` |
| **A C compiler** | macOS: `xcode-select --install` · Linux: `sudo apt install build-essential` (or `dnf groupinstall "Development Tools"`) · Windows: see below |
| **git** | Comes with Xcode CLT on macOS; `apt`/`dnf install git` on Linux |
| **cbindgen** | `cargo install cbindgen` |
| **A laptop + charger** | Power at every seat, but bring the charger |

**Windows:** use **WSL2** and follow the Linux column inside it — that is the
supported path for this workshop (native MSVC is not). Never installed WSL2?
Run `wsl --install` in an **administrator** PowerShell and reboot
([Microsoft's guide](https://learn.microsoft.com/windows/wsl/install); if it
errors, virtualization needs enabling in BIOS/Windows Features). Then, inside
Ubuntu, run `sudo apt update` once before the Linux column's commands. Prefer
containers? The repo ships a devcontainer that works anywhere Docker does — 
but note Docker Desktop on Windows itself requires WSL2 or Hyper-V, so if your 
machine can't enable virtualization (common on locked-down corporate laptops)
then see [Issue #4](https://github.com/alycda/ffi-playground/issues/4).

**Rust experience:** you should be comfortable writing basic Rust (functions,
structs, error handling). Deep expertise is *not* required, and neither is
any prior FFI experience — that part is the workshop's job.

## 2. Clone and self-check

```bash
git clone https://github.com/alycda/ffi-playground
cd ffi-playground
./scripts/self-check.sh
```

The self-check verifies the required toolchain and prints a green
`✅ You're ready for the workshop!` when everything works. If something is
red, the message tells you the specific fix — re-run until green.

## 3. Pick ONE language track

Exercise 3 calls your Rust library from a higher-level language. Pick
**exactly one** track before arriving and install its toolchain — you do
not need them all:

| Track | You need | Install |
|-------|----------|---------|
| **Python** | Python 3.10+ with cffi | From the repo root: `python3 -m venv .venv && source .venv/bin/activate && python -m pip install cffi` (then re-run the self-check in that same shell) |
| **Swift** | swiftc | macOS: `xcode-select --install` (done in step 1) · Linux: https://swift.org |
| **Kotlin/JNI** | JDK 17+ and kotlinc | https://sdkman.io (recommended) · brew users: `brew install kotlin openjdk` **plus** `sudo ln -sfn "$(brew --prefix)/opt/openjdk/libexec/openjdk.jdk" /Library/Java/JavaVirtualMachines/openjdk.jdk` (brew's openjdk is keg-only — without the link, `java` stays off PATH) |
| **Dart** | Dart SDK 3.0+ | https://dart.dev/get-dart |

"Enough to read simple function calls" is all the fluency the track needs.
Not sure? Python is the shortest install; Swift is free if you're on a Mac.
The self-check reports track readiness in its second section.

## 4. Advent of Code account + your inputs

The puzzles come from [Advent of Code](https://adventofcode.com):

1. Create an account (or log in) at adventofcode.com.
2. Browse the workshop's day menu: [`days/README.md`](days/README.md).
3. **Download your puzzle inputs now** for any days you might pick — inputs
   require login, and venue Wi-Fi on workshop morning is not a plan.
4. Keep your inputs out of the repo and off the projector — AoC asks that
   real inputs and puzzle text never be republished
   ([their FAQ](https://adventofcode.com/about#faq_copying)). The exercises
   use the small *examples* from puzzle statements, which are fine.

## 5. Cache your dependencies - TODO

---

**Checklist before you travel:**

- [ ] `./scripts/self-check.sh` prints green
- [ ] One language track chosen and installed
- [ ] AoC account created, inputs downloaded for candidate days
- [ ] Exercise crates built once (deps cached)
- [ ] (Optional) Exercise 1 solved

Questions or a setup problem you can't crack? Open an issue on the repo