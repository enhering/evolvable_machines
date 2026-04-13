# Evolvable Machines

*Embryology as engineering.*

A single genome grows a machine — its body, sensors, nervous system, and behavior — through a developmental process that mirrors how biological organisms build themselves. No design. No wiring. Just evolution.

---

## Core Concept

A linear sequence of instructions (DNA) is shared by all nodes in a growing structure. Each node reads from a different position in the same DNA. As nodes execute instructions, they create new nodes and segments, differentiate into functional types, and wire themselves into a neural network — all within a unified physics simulation. Growth and behavior happen on the same clock.

---

## Architecture

### DNA

A shared, read-only instruction tape.

```
Properties:
  code: vector<Instruction>   // the genome
  
Methods:
  read(index) -> Instruction   // return instruction at index
  length() -> int
```

DNA is immutable during an organism's lifetime. It is only modified between generations by the evolution loop.

### Node

The active agent. Reads DNA, executes instructions, grows structure, and — once differentiated — participates in physics and neural computation.

```
Properties:
  id: string
  position: vec3
  radius: float
  dna: pointer<DNA>            // shared reference
  dna_index: int               // current read position
  state: enum { growing, stopped }
  type: enum { undifferentiated, structural, sensor, actuator, neuron }
  last_output: float           // for neuron recurrence
  ports: vector<Port>          // attachment points
  up: vec3                     // orientation reference
  side: vec3                   // orientation reference
  creation_tick: int           // when this node was created

Methods:
  tick()                       // read next instruction, execute, advance index
  accumulate_and_fire()        // neuron behavior (when stopped + neuron type)
```

Each tick:
1. If `state == growing`: read `dna.read(dna_index)`, execute it, increment `dna_index`
2. If `state == stopped` and `type == neuron`: run `accumulate_and_fire()`
3. If `state == stopped` and `type == actuator`: apply force based on input
4. If `state == stopped` and `type == sensor`: output sensor reading

### Segment

A passive connection between two nodes. Carries signals between neurons and provides structural rigidity.

```
Properties:
  id: string
  node_from: string
  node_to: string
  length: float
  weight: float                // neural connection weight (default 1.0)

Methods:
  propagate() -> float         // return from_node.last_output * weight
```

### Port

An attachment point on a node, defined by a direction vector.

```
Properties:
  direction: vec3              // relative to node orientation
  segments: vector<string>     // segment IDs attached here
```

---

## Instruction Set

Ten atomic instructions. Each does exactly one thing per tick.

| Opcode | Instruction | Parameters | Effect |
|--------|------------|------------|--------|
| 0 | `set_reference` | up: vec3, side: vec3 | Set node orientation vectors |
| 1 | `create_port` | direction: vec3 | Add a port to this node |
| 2 | `attach` | port_index: int, length: float | Grow a segment + new node from a port |
| 3 | `set_child_dna` | index: int | Set the last created child node's DNA start index |
| 4 | `split` | position: float (0–1) | Split the segment this node sits on, creating a new node at position |
| 5 | `differentiate` | type: enum | Become structural, sensor, actuator, or neuron |
| 6 | `set_weight` | value: float | Set the weight of the last created segment |
| 7 | `replicate` | port_index: int | Copy this node to a port, child starts at current dna_index + 1 |
| 8 | `nop` | — | Do nothing (timing control) |
| 9 | `stop` | — | Stop reading DNA permanently |

### Instruction notes

- `attach` creates a new node in `undifferentiated` state with `dna_index = parent.dna_index + 1` by default. Use `set_child_dna` immediately after to override.
- `split` only works if the node is on a segment. It divides the segment into two, inserting a new node. The new node's DNA index must be set via `set_child_dna`.
- `nop` is a timing instruction. Inserting `nop`s delays subsequent growth, which under the unified tick model means controlling *when* body parts appear during simulation.
- `replicate` creates a full copy of the node at the specified port. The copy begins executing DNA at the next index unless overridden.
- Out-of-bounds `dna_index` → implicit `stop`.
- Invalid `port_index` → treated as `nop` (graceful failure).
- Any malformed instruction → treated as `nop`.

---

## Unified Tick Model

There is no separate growth phase. Every tick:

```
for each node in creation_order:
    if node.state == growing:
        instruction = node.dna.read(node.dna_index)
        execute(instruction, node)
        node.dna_index += 1
    else if node.state == stopped:
        if node.type == neuron:
            node.accumulate_and_fire()
        if node.type == actuator:
            node.apply_force()
        if node.type == sensor:
            node.read_sensor()

physics.step()
```

Growth and behavior share the same clock. A wing sprouts while the creature is falling. A neuron starts firing the tick after it stops growing. The line between development and behavior does not exist.

### Node processing order

Nodes are processed in creation order (by `creation_tick`). Deterministic, reproducible, debuggable.

---

## Neural Model

Neuron-type nodes form the nervous system. No separate network — it's part of the body graph.

### Activation

Each tick, a stopped neuron node:

1. Collects inputs: sum of `segment.propagate()` for all incoming segments
2. Applies activation: `output = tanh(input_sum)`
3. Stores `last_output` for the next tick (enables recurrence)

### Recurrence

If the growth process creates a cycle in the graph (node A → node B → node A), the network is recurrent. `last_output` provides the one-tick delay needed for stability. This gives evolution access to:

- Oscillators (two neurons inhibiting each other)
- Integrators (self-connected neurons)
- Memory circuits

No special recurrence mechanism needed. It emerges from topology.

### Sensor nodes

Output a float each tick based on what they sense:

- Gravity direction relative to node orientation
- Velocity magnitude
- Contact with box walls/floor

### Actuator nodes

Apply a force vector scaled by their input each tick. Direction is fixed relative to node orientation. Magnitude comes from incoming neural signals.

---

## Evolution

### Genome representation

The DNA `code` vector is the genome. Each entry is an instruction with its parameters.

### Mutation operators

| Operator | Effect |
|----------|--------|
| Point mutation | Change one instruction's opcode or parameter |
| Insert | Add a random instruction at a random position (shifts all indices) |
| Delete | Remove an instruction (shifts all indices) |
| Duplicate | Copy a subsequence and insert it elsewhere |
| Index shift | Change a `set_child_dna` index value by ±1 |
| Parameter noise | Add small random noise to float parameters (lengths, weights, vectors) |

### Index repair

Insert and delete mutations shift instruction positions. All `set_child_dna` index references must be adjusted accordingly, or left as-is to create novel mappings (both strategies are valid — experiment with both).

### Selection

Tournament selection. Take N random individuals, keep the best, mutate to produce offspring. Simple, effective, well-understood.

### Population

- Population size: 100–500 (tune based on evaluation speed)
- Elitism: keep top 5% unchanged
- Mutation rate: 1–3 mutations per offspring genome
- No crossover initially (crossover on variable-length genomes is hard — add later if needed)

---

## Fitness Function

Evaluated per organism over a fixed number of simulation ticks inside the box.

### Phase 1 — Get off the ground

```
fitness = average_height_of_center_of_mass
```

Rewards anything that doesn't just sit on the floor.

### Phase 2 — Sustained flight

```
fitness = time_spent_above_threshold_height
```

Rewards staying aloft, not just jumping.

### Phase 3 — Controlled flight

```
fitness = distance_traveled_horizontally_while_above_threshold
```

Rewards directed movement, not just hovering.

Use curriculum: start with Phase 1, switch to Phase 2 once the population average exceeds a threshold, then Phase 3.

### Penalties

- Wall collision: small penalty (prevent wall-riding exploits)
- Excessive node count: small penalty (prevent runaway growth)
- Simulation instability (NaN, explosion): fitness = 0

---

## The Box

A bounded simulation volume.

```
Properties:
  size: vec3 (e.g., 10 x 10 x 10 units)
  gravity: vec3 (e.g., [0, -9.8, 0])
  air_resistance: float (simple drag coefficient)
```

- Floor at y=0, ceiling at y=max
- Walls on all four sides
- Organisms start at a fixed position (e.g., center of floor, or slightly elevated)
- Collisions are elastic or semi-elastic with damping

---

## Visualization

Six orthographic cameras, one per box face. For the web demo:

- Three.js scene with the box as a wireframe
- Nodes rendered as small spheres (color-coded by type)
- Segments rendered as lines (thickness by weight for neural connections)
- Six viewport panels or a rotating camera with preset views
- Playback controls: play, pause, speed, step

### Color scheme

| Node type | Color |
|-----------|-------|
| Undifferentiated | gray |
| Structural | white |
| Sensor | blue |
| Actuator | red |
| Neuron | yellow |

---

## Implementation Plan

### Milestone 1 — Growth engine (week 1–2)

- Implement DNA, Node, Segment, Port
- Implement the 10 instructions
- Implement the unified tick loop (growth only, no physics)
- Test: hand-write DNA sequences, verify correct structure output
- Visualize grown structures as static 3D graphs

### Milestone 2 — Physics (week 3–5)

- Integrate a physics engine (recommended: start 2D with Box2D, or 3D with a simple Verlet integrator)
- Nodes are particles with mass, segments are distance constraints
- Add gravity, drag, floor collision
- Unified tick: growth + physics in one loop
- Test: drop a grown structure, verify it falls and collides correctly

### Milestone 3 — Neural + actuation (week 5–6)

- Implement neuron accumulate/fire cycle
- Implement sensor and actuator nodes
- Test: hand-wire a simple oscillator (two neurons), attach to actuators, verify periodic force output

### Milestone 4 — Evolution (week 6–8)

- Implement population, mutation operators, tournament selection
- Implement fitness evaluation (Phase 1)
- Run first evolutionary experiments
- Tune mutation rates, population size, evaluation length

### Milestone 5 — Web demo (week 8–10)

- Landing page explaining the concept
- DNA input editor (text area with syntax highlighting)
- Three.js visualization of the box
- "Grow & Simulate" button: run growth + physics, display result
- "Evolve" mode: run N generations, show best organism

### Milestone 6 — Polish & release (week 10–12)

- Six-camera view layout
- Playback recording and sharing
- Seed DNA library with hand-crafted starting genomes
- README, documentation, license (MIT)
- GitHub release, demo video

---

## Seed DNA Library

### Stick

```
0: set_reference([0,0,1], [0,1,0])
1: create_port([1,0,0])
2: attach(0, 1.0)
3: stop
```

### Cross

```
0: set_reference([0,0,1], [0,1,0])
1: create_port([1,0,0])
2: create_port([-1,0,0])
3: create_port([0,1,0])
4: create_port([0,-1,0])
5: attach(0, 1.0)
6: attach(1, 1.0)
7: attach(2, 1.0)
8: attach(3, 1.0)
9: stop
```

### Flapper

```
 0: set_reference([0,0,1], [0,1,0])
 1: create_port([1,0,0])
 2: create_port([-1,0,0])
 3: attach(0, 2.0)
 4: set_child_dna(8)
 5: attach(1, 2.0)
 6: set_child_dna(11)
 7: differentiate(neuron)
 8: differentiate(actuator)
 9: stop
10: stop
11: differentiate(actuator)
12: stop
```

Central neuron node with two actuator wing tips. Evolution starts here.

---

## Tech Stack (Recommended)

| Component | Technology | Reason |
|-----------|-----------|--------|
| Core engine | Rust or C++ | Performance for physics + evolution |
| Prototype | Python + numpy | Faster iteration for validating the model |
| Physics | Custom Verlet or Box2D (2D) / Rapier (Rust 3D) | Simple, fast, deterministic |
| Web frontend | Three.js + vanilla JS | 3D visualization, no framework overhead |
| Backend API | Simple HTTP server | Receive DNA, return simulation results |
| Evolution | Runs server-side or locally | GPU not needed initially |

### Start with Python

Prototype everything in Python first. The unified tick loop, the instruction set, the physics (even a crude one), the evolution. Get the full loop running. Then port the hot path to Rust/C++ when speed becomes the bottleneck.

---

## Open Questions

- Should segments have mass, or only nodes?
- Should there be a maximum node count per organism, or just a fitness penalty?
- Should `replicate` copy the full node state or just create a blank node?
- Is 2D sufficient for the first compelling demo, or does the concept require 3D to be visually interesting?
- How long (in ticks) should a single fitness evaluation run?
- Should the air resistance model account for surface area (segments as wings) or just node drag?

---

## License

MIT — free to use, modify, and distribute.
