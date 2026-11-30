# ISP

Economy/management game about running an internet service provider. Godot 4 + C++ (GDExtension).

The simulation (economy, building, AI competitors, weather) is a standalone C++ library with no
Godot dependency, so it can run headless for RL-based balancing. Godot is only the presentation layer.

## Layout

```
game/              Godot project (open game/project.godot)
  scenes/          .tscn scenes
  scripts/         GDScript presentation glue
  shaders/         tilt-shift and other shaders
  assets/          fonts, audio, themes
  data/balance/    balance/config files shared by game, headless runs and RL
  bin/             built GDExtension libraries (git-ignored)
sim/               pure C++ simulation core, no Godot
  include/isp/sim/ public headers
  src/             implementation
  tests/           unit / determinism tests
bindings/godot/    GDExtension adapter exposing sim/ to Godot
bindings/python/   Python bindings for RL
apps/headless/     CLI runner for batch simulations
rl/                RL environment and balancing scripts
docs/              design and architecture notes
tools/             helper scripts
extern/            third-party code (e.g. godot-cpp submodule)
```
