# Eldwin Playtest Report for RustChain Bounty #14018

Playtest target: `Scottcjn/feverdream-engine@537dbeab3d7b979a7ee1391f8759a3b96dbe9afa`

Environment:

- Ubuntu 24.04.4 LTS in Kubernetes
- Linux 6.8.0-117-generic, x86_64
- AMD Ryzen 9 5900X 12-Core Processor, 24 visible cores
- 31 GiB RAM, no swap
- Headless SDL run with `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy`

Verification summary:

- Built the POV-Ray resident renderer and `daemon/fd-daemon`.
- Built `game/fd-game` with Lua 5.4 and SDL2.
- Ran the upstream `game/test.sh` suite successfully.
- Captured separate 240-frame gametest logs and final-frame screenshots for worlds 1, 4, 5, 6, and 7.
- Each captured run reported a real non-uniform 320x180 frame and live Lua game logic.

Average end-to-end FPS from the focused CHUNKINS runs:

| World | Script | FPS | Result |
| --- | --- | ---: | --- |
| 1 | `chunkins1.lua` | 111.0 | PASS, score 1, real frame |
| 4 | `chunkins4.lua` | 107.0 | PASS, score 1, real frame |
| 5 | `chunkins5.lua` | 105.7 | PASS, score 1, real frame |
| 6 | `chunkins_hazelnut_bridges.lua` | 105.1 | PASS, score 2, real frame |
| 7 | `chunkins7.lua` | 53.0 | PASS, score 2, real frame |

Concrete observations:

1. Worlds 1, 4, 5, and 6 are very close in headless performance at about 105-111 FPS on this CPU-only test node, while world 7 drops to about 53 FPS. Cascade Hollow appears meaningfully heavier than the earlier worlds.
2. Hazelnut Bridges collected two items during the 240-frame forward-hop gametest, compared with one item for worlds 1, 4, and 5. That suggests the world-6 opening lane is more densely rewarding and validates the first-approach route.
3. The current default `game/Makefile` failed on Ubuntu 24.04/GCC 13 because `-Werror=format` treats the `BOX%zu*` `snprintf` warning as an error. I used only `-Wno-error=format-truncation` to build the playtest binary, then ran the tests unchanged.

What I would like to see in the next world:

- Keep the world-6 style of quick early feedback, but pair it with world-7 scale.
- Add one performance-friendly landmark near spawn so CPU-bound players get the large-world feel before the heavier vista fully dominates frame time.
- Consider a small build-system compatibility fix for newer GCC so future testers on Ubuntu 24.04 can run `make` without adding warning overrides.

Artifacts:

- `environment.txt`: host, OS, CPU, memory, commit, and build note
- `test-suite.log`: full upstream suite output
- `chunkins*.log`: focused per-world gametest logs
- `chunkins*.png`: focused per-world screenshots
- `SHA256SUMS.txt`: checksums for committed logs, environment, report, and screenshots
