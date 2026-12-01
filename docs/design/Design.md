# ISP Network Game: Design Doc (Iteration 2)

An ISP economy and planning game in the spirit of Factorio and SimCity. Merges the original notes with decisions made during review.

## 1. Vision and pillars

The player builds and runs an internet provider: connect growing demand, stay profitable, survive surprises.

- **Capacity vs. cost** is the central tension. Everything adds or removes bandwidth, latency, upkeep or risk.
- **Architecture for surprises.** Redundancy, routing policy and automation beat raw spending when events hit.
- **The map matters.** Terrain, height, obstructions and ownership shape cost and strategy.
- **Simulation first.** Deterministic, headless-capable, UI-independent, usable for AI training.

## 2. Core loop

1. **Observe**: homes, businesses and data centers appear over time and demand more speed, lower latency and sometimes cheaper plans.
2. **Build**: buy or lease fields, place nodes, route links, fill module slots.
3. **Earn**: satisfied subscribers pay per-tier fees; contracts and leasing add income.
4. **Bottleneck**: congestion, upkeep, power and heat limits, events, aggressive rivals.
5. **Adapt**: upgrade, add redundancy, automate, expand. Back to 1.

The simulation runs in real time with pause and x1, x2, x4 speed. Actions can be queued while paused.

**Lose:** bankruptcy (negative net worth beyond the credit limit for a sustained period). **Win (selectable):** own a continent or country, reach a market share target, reach a net worth target, or exit (sell the company). Sandbox mode has no end. After an exit, the earned money converts into meta-progression (unlocks, better starting cards) rather than only raw starting cash, to avoid trivializing later runs.

## 3. Map

- Cells are **hexagons** for v1 (uniform neighbor distance, simple range and line-of-sight). Triangles and other shapes are dropped. Voronoi cells are a possible later generator.
- A field is **a cell with a position and an adjacency list**, not a grid coordinate. All map code goes through an interface: `neighbors(field)`, `distance(a, b)`, `cells_on_line(a, b)`. This keeps hex, Voronoi and a sphere swappable.
- The map is **big, chunked and hierarchical**: coarse regions (country, continent) contain fine fields, generated lazily. Ownership and prices update sparsely.
- Per-field data (start with structure of arrays):
  - position, height (int8), terrain type (water, land, rock, forest, city, etc.), obstruction (trees, buildings, rock) and clearing cost
  - owner (none or ISP), value, conduit capacity K
  - region id and other fields to be added
- Height and terrain type are separate but validated (no water at height 100).
- **Sphere (future):** needs an icosphere or cube-sphere tessellation (hexes plus 12 pentagons), great-circle distance for latency, wrap-around neighbors. The adjacency interface makes this a generator swap.

## 4. Network model

The network is a **graph**: nodes are components, edges are links. Simulation cost scales with the graph, not the map area.

### Links as routed edges

- Cables are **free-form edges** between two nodes, but each carries a **route**: the ordered list of fields it passes through.
- Building a link auto-routes with A\* over field costs; the player can drag waypoints. The route preview shows total cost, easements and risks before committing.
- **Build cost** = sum over the route of terrain, height change, obstruction clearing, and easement penalties. Water requires a submarine cable type.
- **Clearing is persistent**: once trees are cut, later links through that field are cheaper.
- **Foreign fields:** cables may cross fields owned by others at a penalty (fixed multiplier on field value in v1, recurring easement fee as an option). Unowned land has little or no penalty. The auto-router includes the penalty in its cost.
- **Conduit limit K (optional for v1):** each field carries at most K links (open land high, mountain pass low, water very low). Upgradable with tunnels or bridges. Makes chokepoints strategic.
- **Route-based risk:** a cable through a flood-prone low field is hit by floods; one through forest is exposed to storms.
- **Wireless and satellite** occupy only their endpoint fields and need **line of sight** (height plus obstructions). Lower capacity, cheap over distance, terrain-dependent.

### Flow simulation

- Aggregate flow, no packets. Every node and edge has `capacity`, `latency`, `reliability`, `range`, `upkeep`, `power_draw`, `heat`.
- Subscribers are **cohorts** per field (count, segment, tier, demand), not individuals.
- Each cohort routes along its best path; saturated edges share capacity proportionally. Multipath and a max-flow solver come later.
- **Satisfaction** = served / demanded bandwidth with a latency penalty and reliability factor. It changes subscriber count with **inertia** (lag), so one outage does not instantly empty the network.
- Overload accelerates wear; failures cascade to dependent nodes.

**Worked example.** A source (capacity 100) connects by fiber (capacity 60) to a tower serving a city of 40 subscribers at 2 each (80 demand). The fiber caps delivery at 60, so satisfaction is 75%. Fix: upgrade the fiber or add a parallel link.

## 5. Components

Each component occupies one field (large installations may take several). Components wear over time and need electricity.

- **Backbone and edge:** source, internet exchange point, data center, submarine landing station, CDN cache node (cuts upstream load and latency).
- **Links:** copper, coax, fiber, microwave, satellite uplink, power-line broadband; upgrade tiers within each.
- **Nodes:** router, switch, load balancer (splits flow over parallel paths), local exchange, street cabinet, tower, cell site. Routers have switching capacity and connection limits.
- **Last mile:** per-field connection upgrades (DSL, cable, fiber to the home) raising customer tier and revenue.
- **Support:** repair depot, warehouse, office/HQ, network operations center.
- **Power:** generators, solar farms and grid connections are real placements with power-line edges. Nodes need a power link or on-site generation plus battery buffer.

### Modules (slots)

Batteries, coolers, backup power links, capacity cards and security are **slots on a component**, not separate placements. Slot count depends on component size and tier. Power and cooling become per-node balance sheets (power drawn vs. supplied, heat vs. cooled). Overheating reduces capacity or causes failure. This keeps decisions about *what* to install rather than *where* to micromanage.

## 6. Customer segments

Segments drive demand, pricing and targeting. Each has different wants and a different rule for choosing an ISP.

| Segment | Appears in | Wants most | Price sensitivity |
| --- | --- | --- | --- |
| Households | residential fields | stable throughput, low price | high |
| Remote workers | residential, suburbs | reliability, upload, latency | medium |
| Gamers and streamers | cities | low latency, high throughput | medium |
| Small business | commercial fields | reliability, support | low |
| Anchor customers (data centers, universities) | special fields | huge throughput, SLAs | low |

Subscribers choose between ISPs by a weighted score of price, quality (satisfaction, latency, reliability) and regional reputation. Weights differ per segment. Tiers (low, mid, high) are priced by the player; segments pick tiers by their needs and budget.

## 7. Economy

- Start with some money. Time step is real-time with a fixed internal timestep; the economy settles on a monthly cycle.
- **Costs:** fields, components, upkeep, electricity, employees, taxes, transit, loan interest.
- **Revenue:** tier fee x subscribers x satisfaction, field leasing, contracts, selling transit, foreign financing.
- **Loans and credit rating:** rating depends on net worth, income vs. debt, and missed payments. It sets the borrowing ceiling and the interest rate. Missed payments lower it. Events can hit it. A small, expensive emergency loan prevents death spirals.
- **Scaling friction** (anti-snowball): more components to repair, higher costs, more workers, higher taxes, rising land prices, more aggressive competition. Competition pressure should be telegraphed ('a rival is expanding into your region'), not invisible.
- **Death-spiral protection:** lost subscribers reduce income, which reduces maintenance, which worsens service. Provide recovery tools (emergency loans, cheap repair mode, relief events).

## 8. Employees

Employees have specializations, perks, salaries, and assignments to a region or node.

- **Specializations:** field technician (repair speed), network engineer (efficiency, upgrade quality), builder (cheaper and faster construction), negotiator (lower easements, better loans), security (resists sabotage).
- **Perks:** small traits such as 'works well in storms' or 'cheap but slow'.
- Salaries rise with skill; employees can level up or be poached by rivals.
- **v1:** a few specializations, one perk each, region assignment.

## 9. Competitors

- **AI ISPs first**, multiplayer later.
- AI uses the **same typed action set** as the player, so multiplayer becomes another controller on the same simulation.
- Rivals buy land, build networks, compete for subscribers, peer or cut off peering, and may sabotage.
- Sabotage is mostly indirect (buying corridor fields, lobbying, intel) rather than pure destruction. Add **fog of war** on rival networks, with intel as an action.

## 10. Contracts, peering and transit

- **Contracts:** business SLAs (uptime and latency guarantees with penalties), municipal coverage deals (connect X villages by a deadline for a subsidy), anchor customers (high income, high load). They provide optional short-term goals and make reliability worth money.
- **Transit:** pay a larger network per volume to reach the wider internet; modeled as a per-volume cost at your source nodes.
- **Peering:** a direct link to another ISP, usually cheap or free if balanced; cuts transit cost and latency. A rival can raise prices or cut you off (an event).
- **Selling transit:** a strong backbone earns income from smaller ISPs.
- **v1:** transit cost only; peering and contracts as a light first pass.

## 11. Actions and automation

A **closed, typed set** with validity checks, used by the player, AI agents and automation alike:

`Buy/Rent(field)`, `Build(component, field)`, `BuildLink(a, b, route)`, `Upgrade`, `Demolish`, `Maintain`, `InstallModule`, `Hire/Assign`, `SetPrice(tier)`, `Loan`, `Repay`, `AcceptContract`, `Sabotage`/`Intel`.

### Automation layers

1. **Rules (v1):** condition to action (e.g. utilization > 80% for 3 days then upgrade link; health < 30% then dispatch technician; link fails then reroute to backup).
2. **Visual logic:** node-graph or block editor combining conditions and priorities.
3. **Scripting (late):** sandboxed language with an instruction budget per tick.

**Routing policy** is programmable: priority classes (low-latency traffic first, bulk gets leftovers), load-balancing weights, failover order, per-segment shaping.

**Guardrails:** automation can only issue validated actions; it costs investment (NOC, engineers, limited evaluations per tick); every firing is logged ('rule X fired because Y'); it must stay deterministic.

## 12. Events

Map-linked and, where possible, **forecast** so they feel fair.

- Rising loan rates, field prices, law and tax changes, new regulations
- Natural disasters and weather (storms hit towers, floods hit low fields and cables on them)
- Rival actions (peering cut-offs, price wars)
- Technology events (new standards, equipment obsolescence; once a tech tree exists)

Redundant design is rewarded: events hit the map, and good topology survives them.

## 13. Modifiers (cards)

- The player activates 2 or 3 cards, each with a **benefit and a downside**.
- Cards support playstyles (e.g. 'Wireless Pioneer': towers cheaper, cable dearer; 'Cheap Repeaters': lower component cost, higher tax rate).
- Offered at game start or milestones as a build-defining, roguelike-style choice.

## 14. Simulation, performance and AI interface

- **Fixed timestep**, decoupled from rendering. Speed-ups mean more steps per frame. Headless, faster-than-real-time runs for AI training.
- **Recompute routing only on topology change** (build, destroy, failure, overload); cache shortest-path trees per source.
- **Different systems at different rates:** flow every step, satisfaction smoothed over days, economy monthly, events rarely.
- Cohort-based subscribers; chunked map; sparse ownership updates; adjacency in flat arrays (CSR).
- **Determinism:** seeded RNG, no UI dependencies in the sim, replayable action logs.
- **AI interface:** defined observation space (graph state, finances, demand), typed action space with validity masks, and a reward (profit, market share, or a blend). Long term, an agent can tune automation rule sets rather than only raw actions.

## 15. UI and observability requirements

The simulation must expose data for:

- Utilization heatmap, red links on saturation, cascade and failure indicators
- A 'why is this area unhappy' panel (congestion, latency, price, outage)
- Route preview with cost breakdown (terrain, clearing, easement, risk)
- Automation log
- Finance and credit rating overview

## 16. Scope

### v1 vertical slice

Hex map, routed cable edges with easement penalty, about five component types, module slots (power and cooling), three customer segments, tier pricing, credit rating loans, rule-based automation, AI competitors using the typed action set, basic events with forecasts, 2 or 3 cards.

### Later

Tech tree and research, regulation and licenses, peering and richer contracts, visual and script automation, employee perks depth, Voronoi cells, sphere, multiplayer, conduit upgrades if needed.

## 17. Open decisions

| Decision | Current choice | Status |
| --- | --- | --- |
| Cell shape | hex, Voronoi later | decided |
| Links | routed edges | decided |
| Foreign field crossing | allowed with penalty | decided |
| Modules | slots | decided |
| Competitors | AI, multiplayer later | decided |
| Data layout | structure of arrays | default |
| Conduit limit K | optional for v1 | open |
| Easement: one-time vs recurring | fixed multiplier first | open |
| Win condition for v1 | net worth or market share | open |
| Customer choice formula | weighted score | open |
| Map size and hierarchy levels | big, chunked | open |
| Engine and language | Godot UI, C++20 simulation library (see Architecture Plan) | decided |
