# Evolvable Machines

*Embryology as engineering.*

A single genome grows a machine — its body, sensors, nervous system, and behavior — through a developmental process that mirrors how biological organisms build themselves. No design. No wiring. Just evolution.

---

## The Idea

A linear sequence of instructions (DNA) is shared by all nodes in a growing structure. Each node reads from a different position in the same DNA. As nodes execute instructions, they create new nodes and connections, differentiate into functional types, and wire themselves into a neural network — all inside a unified physics simulation.

Growth and behavior happen on the same clock. A wing sprouts while the creature is falling. A neuron starts firing the tick after it stops growing. The line between development and behavior does not exist.

---

## How It Works

### DNA

A read-only instruction tape shared by every node in the organism. Ten atomic instructions:

| Opcode | Instruction | Effect |
|--------|-------------|--------|
| 0 | `set_reference` | Set node orientation |
| 1 | `create_port` | Add an attachment point |
| 2 | `attach` | Grow a segment + new node from a port |
| 3 | `set_child_dna` | Set where the new node starts reading |
| 4 | `split` | Insert a node into an existing segment |
| 5 | `differentiate` | Become structural / sensor / actuator / neuron |
| 6 | `set_weight` | Set neural connection weight |
| 7 | `replicate` | Copy this node to a port |
| 8 | `nop` | Wait one tick (timing control) |
| 9 | `stop` | Stop reading DNA permanently |

### The Tick Loop

Every tick, for every node in creation order:

- If still growing: read the next instruction, execute it, advance the index
- If stopped as a **neuron**: accumulate weighted inputs → tanh → store output
- If stopped as an **actuator**: apply force scaled by neural input
- If stopped as a **sensor**: output a reading (gravity, velocity, contact)

Then physics steps forward. That's the entire engine.

### What Grows

The same DNA produces the skeleton, the sensors, the muscles, and the nervous system. Different body parts read from different positions in the same genome — differentiation emerges from index offsets, not from separate programs.

---

## Example: Flapper Seed

A minimal bilateral creature with a central neuron and two actuator wing tips:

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

Evolution starts here.

---

## Fitness & Evolution

Organisms are evaluated inside a bounded box over a fixed number of ticks. Fitness progresses through a curriculum:

1. **Get off the ground** — reward average height of center of mass
2. **Stay aloft** — reward time spent above a threshold height
3. **Fly somewhere** — reward horizontal distance while above threshold

Selection is tournament-based. Mutation operators work directly on the instruction sequence: point mutations, insertions, deletions, index shifts, parameter noise. No crossover initially.

---

## Visualization

Six orthographic cameras, one per face of the box. Nodes are color-coded by type:

| Type | Color |
|------|-------|
| Undifferentiated | gray |
| Structural | white |
| Sensor | blue |
| Actuator | red |
| Neuron | yellow |

The web demo accepts a DNA sequence, runs growth + simulation, and renders the result in Three.js.

---

## Status

Early development. See [DESIGN.md](DESIGN.md) for the full specification.

**Milestone 1** — Growth engine (DNA, Node, Segment, Port, unified tick loop)  
**Milestone 2** — Physics integration  
**Milestone 3** — Neural activation + actuation  
**Milestone 4** — Evolution loop  
**Milestone 5** — Web demo  
**Milestone 6** — Polish & release  

---

## Contributing

This is an open research project. Contributions welcome — physics, visualization, evolution strategies, seed DNA, or just running experiments and reporting what you find.

---

## License

MIT
