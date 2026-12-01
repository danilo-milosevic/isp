# ISP Game: Simulation Architecture Plan

How to split the C++ simulation into swappable, extendable modules. Companion to the Design Doc (Iteration 2).

## 1. Goals

- **Swap** a map topology, flow model, economy, AI or event set without touching the other modules.
- **Extend** with new components, actions, events, customer segments or cards by adding data or a registered handler, not by editing the core.
- Stay **deterministic, headless and fast**.
- **Rule of restraint:** abstract only at seams where a second implementation is plausible. Everywhere else, write concrete code and extract an interface when the second implementation (or a test double) appears.

## 2. Layers

```
Layer 4  Frontends     Godot UI (input + graphics) | CLI | RL env and Python   all via SimApi
Layer 3  Controllers   player (from the input system) | AI bot | automation rules | replay
Layer 2  Modules       map | network | demand | economy | events | staff
Layer 1  Kernel        World, Params, Scheduler, Rng, Ids, Tables, ActionQueue, EventBus, Hash
Layer 0  Content       data definitions: components, terrain, segments, events, cards, params.toml
```

Dependencies point **down only**. Modules never include each other's headers. They communicate through kernel services (section 7).

## 3. Kernel

| Piece | Responsibility |
| --- | --- |
| `Id<Tag>` | Strongly typed handle: 32-bit index plus generation. Replaces pointers everywhere. |
| `Table<T>` | SoA container with named columns, free-list and stable ids. Each module registers its tables in the World. |
| `World` | Owns tables, modules, clock and RNG. Constructible from (config, seed), cloneable, hashable. |
| `Scheduler` | Fixed timestep. Each module declares a rate (every N ticks) and a phase. |
| `Rng` | Own implementation (PCG or xoshiro). **One stream per module**, derived from the master seed, so adding a module does not change other modules' random sequences. |
| `ActionQueue` | Ordered, typed commands from all controllers. |
| `EventBus` | Sim events (something happened), double-buffered and delivered in a defined phase. |
| `Hasher` / `Snapshot` | State hash for determinism tests; read-only snapshots for UI and AI. |
| \`Params\` | All global tuning values (loan rates, taxes, land growth, churn speed) in one World-owned object. See section 16. |

Money is integer cents and bandwidth is integer units. No floating point in authoritative state.

## 4. Module contract

```cpp
struct ModuleInfo {
  std::string name;
  uint32_t    rate;          // run every N ticks
  int         phase;         // ordering within a tick
  std::vector<std::string> reads;  // modules whose views it uses
};

class IModule {
public:
  virtual ~IModule() = default;
  virtual ModuleInfo info() const = 0;
  virtual void init(World&, const Content&) = 0;
  virtual void tick(World&, TickContext&) = 0;
  virtual void hash(Hasher&) const = 0;
};
```

Rules:

- A module **owns its tables** and is the only one that writes them.
- Other modules read through a **read-only view interface** the owner publishes (e.g. `IMapView`, `INetworkView`).
- Changes requested from outside go through **actions** or **events**, never direct writes.
- Execution order comes from declared `reads` and `phase`, not from include order.

## 5. The seams (swappable interfaces)

### 5.1 Map

```cpp
class IMapTopology {
public:
  virtual uint32_t cell_count() const = 0;
  virtual std::span<const FieldId> neighbors(FieldId) const = 0;
  virtual int32_t  distance(FieldId, FieldId) const = 0;
  virtual void     cells_on_line(FieldId, FieldId, std::vector<FieldId>& out) const = 0;
  virtual RegionId region_of(FieldId) const = 0;
};
class IMapGenerator { virtual void generate(uint64_t seed, const MapParams&, FieldTables&) = 0; };
```

Implementations: `HexTopology`, later `VoronoiTopology`, `SphereTopology`. Field attributes (height, terrain, owner, value, obstruction) live in **separate columns** independent of topology, so changing the cell shape does not touch them.

### 5.2 Network

Split into three small, separately swappable pieces:

- `IPathfinder`: finds a route between two nodes over fields.
- `IRouteCostModel`: cost of crossing a field for a link type (terrain, obstruction, easement penalty, conduit limit K). Cost rules are plugins, so K can be switched off for v1.
- `IFlowSolver`: `solve(graph, demands) -> flows`. Start with `ProportionalShareSolver`; add `MultipathSolver` or `MaxFlowSolver` later behind the same interface.

The graph itself (nodes, edges with routes) is concrete, since it is the core data structure.

### 5.3 Components (data, not classes)

Avoid a class per component. A component is a **definition plus stats**:

```
ComponentDef { id, category, footprint, slot_count, stats{ capacity, latency, upkeep, power_draw, heat, range, ... }, requires[], traits[] }
```

Behavior comes from a few small **traits** the simulation understands (provides capacity, consumes power, produces heat, hosts modules, routes traffic). New component = new data entry. A new kind of behavior = a new trait handled by one module.

### 5.4 Demand and customer choice

- `IDemandModel`: spawns and grows cohorts per field and segment.
- `IChoiceModel`: how a cohort picks an ISP and tier (weighted score of price, quality, reputation).
- Segments and tiers are **content**, not code.

### 5.5 Economy

Everything money-related goes through a **Ledger** (account, amount, category, tick). Modules emit charges and income as events; the economy module aggregates them.

- `IPricingModel`, `ICreditModel` (credit rating, interest), `ITaxModel` can each be replaced.
- New income or cost types are new ledger categories, not new fields on the economy module.

### 5.6 Actions

```cpp
class IActionType {
public:
  virtual ActionTypeId id() const = 0;
  virtual Result validate(const WorldView&, ActorId, const ActionData&) const = 0;
  virtual void   apply(World&, ActorId, const ActionData&) const = 0;
  virtual void   serialize(const ActionData&, Writer&) const = 0;
};
```

Actions are **registered** into an `ActionRegistry`. The action log (for replay and AI) is the serialized sequence. Adding an action means adding a type and registering it; nothing else changes.

### 5.7 Modifiers, events and cards (one mechanism)

Unify cards, events, regulations and later the tech tree as **modifiers on stats**:

```
Modifier { target (stat or table query), op (add | mul | set), value, duration, source }
```

A stat's effective value = base value plus the stack of active modifiers. Then:

- A **card** is a set of permanent modifiers (benefit and downside both present).
- A **world event** is a trigger, an optional forecast lead time, and a list of effects (modifiers plus registered effect handlers such as `DamageFields`).
- An `IEventSource` decides when events fire: random-seeded, scripted scenario or none.

### 5.8 Controllers

```cpp
class IController {
public:
  virtual void decide(const WorldView&, ActionSink&) = 0;
};
```

Player input, the AI competitor, **automation rules** (data-driven rule sets) and replay playback all implement this. The simulation cannot tell them apart.

### 5.9 Observers

Read-only exporters over snapshots: CLI metrics, the UI snapshot for Godot, the AI observation vector. They never mutate state, so the UI and training code can change freely.

## 6. Tick pipeline

```
0  Frontends, between ticks: the input system calls SimApi.submit -> ActionQueue;
   the UI calls SimApi.preview for costs and validity (no mutation)
1  Controllers decide (bot, automation, replay)       -> ActionQueue
2  Apply actions in a fixed order (tick, actor, sequence): validate, then apply
3  Modules tick by phase: events -> map -> network (reroute if dirty, then flow)
                          -> demand -> economy -> staff
4  Deliver EventBus; queue UI-facing events for drain_events
5  Observers: publish snapshot (double-buffered) and dirty lists, metrics, RL observation
```

Suggested rates: flow every tick, satisfaction smoothed daily, demand growth daily, economy monthly, events checked daily, rerouting only when the topology is marked dirty.

## 7. Cross-module communication

| Channel | Direction | Example |
| --- | --- | --- |
| Read view | owner to reader, read-only | Economy reads `INetworkView` to count powered nodes |
| Action | controller to owner module | `BuildLink` handled by the network module |
| Sim event | any module to any listener, next delivery | Network emits `LinkFailed`; economy charges repair, demand lowers satisfaction |

No module calls another module's methods directly, and there are no globals.

## 8. Data-driven content

- Content lives in JSON or TOML: components, terrain types, segments, tiers, cards, event defs, tuning constants.
- String ids are resolved to numeric ids at load. The content version is included in the state hash.
- Tuning and balance changes then need no recompile, and Claude can propose balance edits as data diffs.

Tuning values such as loan rates, tax curves and land prices are not hard-coded in modules. They live in a `Params` object loaded from `params.toml` (section 16).

## 9. Abstraction without paying for it in C++

- **Virtual interfaces at coarse boundaries** only: per tick, per solve, per action. Never per entity or per field.
- Hot loops run on **raw spans of table columns** inside the module, so internals stay concrete and fast.
- Implementations are chosen at world creation by a **factory registry** keyed by name from config (`flow_solver = proportional`).
- If profiling ever shows virtual-call cost at a seam, switch that seam to templates or concepts. Not before.
- Compile-time registration is enough; runtime plugin loading is not needed.

## 10. Directory layout

```
sim/
  kernel/        id.h table.h world.h params.h scheduler.h rng.h event_bus.h hash.h
  content/       defs.h loader.cpp params.toml
  actions/       registry.h core_actions/ (build, link, buy, loan, price, ...)
  modules/
    map/         topology.h hex.cpp generator.cpp
    network/     graph.h pathfinder.h route_cost.h flow_solver.h proportional.cpp
    demand/      demand_model.h choice_model.h
    economy/     ledger.h pricing.h credit.h tax.h
    events/      modifier.h event_source.h effects/
    staff/       employees.h
  controllers/   bot/ automation/ replay/
  observers/     metrics.h snapshot.h observation.h reward.h
  api/           sim_api.h preview.h query.h      (the only header frontends include)
  env/           env.h action_mask.h              (reset/step for RL)
sim_tests/       per-module tests and interface contract tests
cli/             headless runner, sweep mode
gdext/           godot-cpp wrapper over SimApi
bindings/python/ pybind11 wrapper over SimApi and Env
godot/           UI project: InputMapper, SimDriver, renderers
```

## 11. Example: swapping the flow solver

```cpp
class IFlowSolver {
public:
  virtual ~IFlowSolver() = default;
  virtual void solve(const NetworkGraph&, std::span<const Demand>, FlowResult&) = 0;
};

class ProportionalShareSolver final : public IFlowSolver { /* v1 */ };
class MultipathSolver        final : public IFlowSolver { /* later */ };

// registration (once, at startup)
SolverRegistry::add(proportional, [] { return std::make_unique<ProportionalShareSolver>(); });

// config picks it; the network module never names a concrete type
auto solver = SolverRegistry::create(config.flow_solver);
```

## 12. Testing the seams

- **Contract tests per interface**, run against every implementation. For `IMapTopology`: neighbors are symmetric, distance obeys the triangle inequality, `cells_on_line` includes both endpoints. For `IFlowSolver`: no edge exceeds capacity, flow is conserved.
- **Module tests with fakes**: a tiny fake map and a fixed demand table let the economy be tested without the network.
- **Determinism test**: same seed plus same action log gives the same state hash, run in CI with sanitizers.

## 13. Build order

1. Kernel (ids, tables, world, params, rng, scheduler, hash) with tests.
2. Action registry, action log, replay.
3. `SimApi` facade (step, submit, preview, snapshot, drain\_events) with the CLI as its first frontend, so the API exists from day one.
4. Map module (hex) plus contract tests.
5. Network module: graph, pathfinder, route cost, proportional solver.
6. Demand module with two segments.
7. Economy: ledger, pricing, loans, credit rating.
8. Modifiers, events and cards.
9. Controllers: automation rules, then a heuristic bot.
10. `Env` wrapper and CLI sweep mode.
11. `gdext` wrapper, then the Godot UI (InputMapper, SimDriver, renderers).
12. Python bindings for RL training.

Each step should run in the CLI before the next begins.

## 14. Pitfalls

- **Over-abstraction.** An interface with one implementation and no test double is just indirection. Start concrete at first, then extract.
- **Stringly-typed hot paths.** Strings at load time only; numeric ids at runtime.
- **Hidden coupling** through shared globals or modules reading each other's tables. Use views, actions and events.
- **Order dependence.** If a result changes when two modules swap order, the dependency is undeclared.
- **Float drift** and `std::` distributions breaking determinism across platforms.

## 15. Open questions

| Question | Leaning |
| --- | --- |
| Own `Table<T>` or an ECS library (EnTT, flecs)? | Own thin tables first; revisit if component queries get complicated |
| How granular is the stat and modifier system? | Named numeric stats on defs, with a modifier stack per target |
| Runtime plugins or compile-time registration? | Compile-time |
| Action payload format | Compact binary structs with a registry-defined serializer |
| Automation rules: data-only or embedded script? | Data-only first, script later |

## 16. Parameters (global tuning values)

Tuning values live in **one `Params` object owned by the World**, not in C++ globals. That makes them easy to change and optimize, and keeps many simulations in one process independent.

**Why not literal globals.** RL training and balance sweeps run many Worlds in parallel with different values. A global would be shared between them, and it would make state depend on hidden data, which breaks determinism and replays.

```cpp
enum class ParamId : uint16_t {
  LoanBaseRate, LoanSpread, CreditCeilingMult,
  TaxRate, LandPriceGrowth, ChurnSpeed, DemandGrowth,
  WearRate, EventFrequency, /* ... */ Count
};

struct ParamMeta { const char* name; int64_t min, max, def; const char* group; };

struct Params {
  std::array<int64_t, size_t(ParamId::Count)> v;      // integer or fixed-point units
  int64_t get(ParamId id) const { return v[size_t(id)]; }
};

// effective value = base param + active modifier stack (events, cards, laws)
int64_t World::stat(ParamId id) const;
```

Rules:

- **Defaults** come from `params.toml`. A run can override any value: `World(config, seed, overrides)`.
- **Modules read through `world.stat(id)`**, so a loan rate that rises during an event is just a modifier on top of the base value.
- **Metadata** (name, min, max, default, group) is registered with each param. Optimizers use it for search bounds, and a dev panel uses it to build sliders.
- **Params are part of the state hash**, so replays stay verifiable.
- **Changing a value mid-run** (a debug panel, a tuning tool) goes through a logged `SetParam` action, never a direct write. It is available only in dev builds or sweeps, not as a player action.
- Adding a param is one enum entry, one metadata line and one line in `params.toml`.

| Group | Examples | Read by |
| --- | --- | --- |
| Finance | base rate, spread, credit ceiling, tax rate | economy |
| Market | land price growth, tier price anchors, churn speed | economy, demand |
| Network | wear rate, overload damage, latency penalty | network |
| World | event frequency, forecast lead time | events |
| Competition | AI aggression, expansion rate | bot |

## 17. Frontend API: input system and graphics layer

The Godot UI never touches the World. Every frontend (Godot, CLI, RL environment) goes through one **`SimApi` facade**, the only header outside `/sim` that frontends include. Godot reaches it through `gdext`, Python through pybind11.

```
Input system -> InputMapper -> ActionData -> SimApi.submit  -> ActionQueue -> World
UI           -> SimApi.preview (const, no mutation)         -> cost, validity, route
Graphics     <- Snapshot, dirty lists, events, queries <- SimApi <- World
CLI / RL     -> the same SimApi (step, reset)
```

```cpp
class SimApi {
public:
  static std::unique_ptr<SimApi> create(const Config&, uint64_t seed, const ParamOverrides&);

  void          step(uint32_t ticks);                         // frontends own pause and speed
  SubmitResult  submit(ActorId, const ActionData&);           // queued for the next step
  PreviewResult preview(ActorId, const ActionData&) const;    // validity, cost breakdown, route

  Snapshot      snapshot() const;                             // immutable, double-buffered
  std::span<const SimEvent> drain_events();                   // notifications for the UI
  QueryResult   query(const Query&) const;                    // panels: field info, why unhappy

  void          set_param(ParamId, int64_t);                  // dev only, logged as an action
};
```

### Input

- The **input system** (clicks, drags, hotkeys, menus) lives in Godot. An `InputMapper` turns gestures into typed `ActionData`, for example a drag between two nodes becomes `BuildLink(a, b, waypoints)`.
- Player actions use the **same queue and the same validators** as the bot and automation rules. They are logged and replayable, and the UI gets no special powers.
- **`preview` drives the UI feedback**: greyed-out buttons, the route preview with easements and clearing costs, the red ghost when a placement is invalid. It is a pure function of a const World.
- **UI-only things** (camera, selection, overlays, panel state) never enter the sim or the action log.
- Every action carries an `ActorId` (local player, AI ISP, RL agent, later a remote player). Actions apply in a fixed order of (tick, actor, sequence), so mixed sources stay deterministic.

### Time control

- Pause and x1/x2/x4 are **frontend concerns**. A `SimDriver` in Godot accumulates real time, multiplies by the speed, and calls `step(n)` for whole ticks. Pause means not calling `step`.
- While paused, the player can still `submit` and `preview`. Queued actions apply at the start of the next step.
- Headless runs call `step` in a loop with no driver, which is how training and sweeps run faster than real time.

### Graphics layer

- Rendering reads a **`Snapshot`**: an immutable, double-buffered copy of render-relevant state taken at a tick boundary. Graphics never holds pointers into the World.
- Snapshots carry **dirty lists** (changed fields, nodes, links, chunks), so the renderer updates only what changed. This matters for a big map.
- The map is exposed in **chunks**, so Godot can build, cull and update terrain per chunk and load fine detail lazily.
- With a fixed timestep and a variable frame rate, the renderer **interpolates between the last two snapshots** for smooth visuals.
- **Events flow out by polling** (`drain_events`): link failed, forecast issued, contract offered, loan due. The UI turns them into toasts, sounds and animations. The sim never calls back into Godot from inside a tick.
- **Panels use `query`**: field info, node stats, the why-is-this-area-unhappy breakdown. Queries are read-only and not part of the state hash, so the UI can add new ones without touching the simulation.

### Threading

Start single-threaded: Godot calls `step` on the main thread. Keep the API shaped so the sim can later move to a worker thread without changing callers: commands enter through a queue, and state leaves through snapshot swaps.

| Concern | Sim side | Frontend side |
| --- | --- | --- |
| Pause and speed | `step(n)` | `SimDriver` accumulator |
| Player input | `submit`, `preview` | `InputMapper`, ghosts, tooltips |
| Rendering | `snapshot`, dirty lists | Godot nodes and meshes, interpolation |
| Notifications | `drain_events` | toasts, sounds, animations |
| Info panels | `query` | UI scenes |

## 18. RL environment and tuning

The same sim supports two kinds of optimization: **training agents** (the AI competitor, automation policies) and **tuning parameters** (game balance). They use different methods, and both build on `Params` and `SimApi`.

### Environment wrapper

```cpp
class Env {
public:
  Observation reset(uint64_t seed, const ParamOverrides&);
  StepResult  step(std::span<const ActionData> actions);   // observation, reward, done, info
  ActionMask  action_mask(ActorId) const;                  // legal actions from the validators
  void        set_reward(std::unique_ptr<IRewardFn>);
};
```

`Env` is a thin layer over `SimApi`, so the agent plays through exactly the same actions, validators and rules as a human.

### Requirements

- **Many Worlds per process.** No globals or singletons, so vectorized environments can run in parallel threads.
- **Stable observation encoding**, produced by an observer: finances, credit rating, network utilization, demand, forecasts, and the effective (modified) values of key params.
- **Action mask** from the validators, so the agent only samples legal actions. Large action spaces are handled hierarchically: pick an action type, then a target from a masked set.
- **Reward as a separate `IRewardFn`** (profit, market share, survival, or a blend), so it changes without touching game rules.
- **Frame skip:** one RL step advances a configurable number of ticks (for example one in-game day), which keeps episodes short and training fast.
- **Python bindings** (pybind11) over `Env`, for use with PyTorch or similar. The structure keeps `/sim` free of Godot, so this works without changes.
- **Determinism:** a seed plus the action log reproduces any episode, which makes bugs and surprising agent behavior debuggable.
- **Smaller action spaces first:** a policy that tunes automation rule thresholds is far easier to train than one issuing raw build actions.

### Parameter tuning

Balancing loan rates, tax curves or land prices is a black-box optimization problem, not RL.

1. `cli sweep --params p.toml --seeds 100` runs K seeded headless games per parameter set.
2. Metrics are aggregated: bankruptcy rate, game length, median net worth, strategy diversity, how often each component type is built.
3. An optimizer outside the sim (CMA-ES, Bayesian optimization, or plain random search) proposes the next parameter set within the min and max bounds from `ParamMeta`.
4. Repeat. Then retrain the bot on the tuned params, and re-tune with the new bot.

### Performance notes

RL needs millions of steps, so the earlier decisions matter: integer math, flat tables, coarse virtual interfaces, rerouting only when topology changes, and a flow solver that scales with the graph rather than the map.

## 19. Performance

Keep authoritative simulation and map generation on the CPU, and use the GPU only for visuals. Most speed comes from algorithms and data layout, not from moving work to the GPU.

### Map generation: CPU for data, GPU for looks

- **Authoritative data** (height, terrain, obstruction, costs) is generated on the CPU, multithreaded per chunk, with integer or fixed-point noise so every machine produces identical maps for a seed.
- **Why not the GPU for this:** floating-point results differ across vendors and drivers, which breaks replays and saves. Headless training and CI have no GPU context. Generation runs once per world, and the results are needed on the CPU anyway, so readback would cost time.
- **GPU in Godot** handles visual-only work: terrain meshes and normals, water shaders, cosmetic detail that does not affect gameplay, and overlays such as the utilization heatmap.

### Speedups, in order of payoff

1. **Algorithmic:** reroute only the affected connected component when topology changes; cache shortest-path trees per source; hierarchical pathfinding over regions for long routes; subscriber cohorts; lazy wear (store `last_updated`, compute on access).
2. **Many Worlds in parallel** for RL and sweeps. Independent simulations scale almost linearly with cores and need no locking.
3. **Cache generated maps** per (seed, map params) and reset episodes by copying the stored initial state.
4. **Cache-friendly layout:** order fields along a Morton or Hilbert curve, split hot columns (capacity, utilization, health) from cold ones, use narrow types.
5. **SIMD on table passes:** branch-light loops over contiguous columns auto-vectorize. Check compiler reports before writing intrinsics.
6. **Deterministic parallelism inside one World:** split by region or independent subgraph and combine results in a fixed order, never in thread-finish order.
7. **No allocation in the tick:** preallocated scratch buffers and arenas for pathfinding and flow.
8. **Build flags:** `-O3`, LTO, later PGO. Avoid `-ffast-math` and uncontrolled FMA contraction for any authoritative floating-point math.
9. **Fast clone and reset:** keep World state in a few contiguous blocks so a reset is a memcpy. This also helps saves and rollback.

Batched GPU simulation suits uniform, branch-free workloads and fits a graph-and-economy sim poorly. Run simulations on CPU cores and use the GPU for neural network training and inference.

### Benchmarks (in the CLI, tracked per commit)

| Scenario | Size | Measure |
| --- | --- | --- |
| Map generation | 1,000,000 fields, 1 thread and all threads | seconds |
| Route build | 10,000 fields, 500 nodes, 100 link requests | ms per route |
| Flow solve | 500 nodes, 2,000 edges, 50,000 cohorts | ms per solve |
| Full year | 10,000 fields, 500 nodes, 1 simulated year | seconds |
| RL throughput | 1 World per core, frame skip of 1 day | steps per second per core |

Profile before optimizing. The bottleneck is usually one function nobody guessed.
