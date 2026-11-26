# Open Duck Mini V2 — Build, Simulation and Policies

Documentation and development log for building an **Open Duck Mini V2** robot from scratch.

This repository records the complete project process: bill of materials, 3D printing, mechanical assembly, electronics, simulation, reinforcement-learning policies, tests, and lessons learned.

> This is an independent project repository.  
> The original Open Duck Mini design and software are maintained by the Open Duck community.

## Project Goals

- Build the Open Duck Mini V2 robot from scratch.
- 3D print and assemble the mechanical structure.
- Document the electronics, wiring, and power system.
- Run the robot in simulation using MuJoCo.
- Execute, evaluate, and eventually train reinforcement-learning policies.
- Maintain a clear engineering record of decisions, failures, tests, and improvements.

## Current Status

| Area | Status | Notes |
|---|---|---|
| BOM | In progress | Components, suppliers, prices, and compatibility under review |
| 3D Printing | Pending | Parts and printing settings being validated |
| Mechanical Assembly | Pending | Will be documented step by step |
| Electronics | In progress | Power, servos, sensors, and Raspberry Pi architecture defined |
| Simulation | Working | Open Duck Playground running on Ubuntu/WSL using CPU |
| Pre-trained Policy | Working | MuJoCo policy inference tested |
| Policy Training | Planned | Full training will require more computing power or cloud GPU |
| Physical Robot | Pending | Waiting for printed parts and components |

## Repository Structure
## Repository Structure

```text
.
├── bom/                # Bill of materials and supplier references
├── printing/           # STL inventory, print settings, and print log
├── assembly/           # Mechanical assembly instructions and photos
├── electronics/        # Wiring, power system, pinouts, and diagrams
├── simulation/         # MuJoCo setup, commands, and simulation notes
├── policies/           # Policy cards, ONNX files metadata, and results
├── experiments/        # Test records and experiment logs
├── docs/               # Decisions, project log, and references
├── media/              # Images, videos, screenshots, and renders
└── scripts/            # Useful setup or analysis scripts
```
