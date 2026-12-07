# Four-Wheeled Robot Racetrack Simulation

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB)
![PyBullet](https://img.shields.io/badge/PyBullet-physics%20sim-blue)
![URDF](https://img.shields.io/badge/URDF-generated-orange)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00)

A PyBullet study of a four-wheeled robot driving around a closed racetrack. The project
generates the robot and track URDFs from scratch, renders camera views, and records the
robot following a parametric centreline.

> Built for an autonomous-systems assignment. The notebooks are the deliverable; they
> run end-to-end in Google Colab.

---

## What it covers

- **Procedural URDF generation** for the chassis, four wheels, track segments, poles,
  flags, and finish line.
- **Parametric racetrack** built from a Fourier-style centreline:
  `x(t) = 1.8 cos(2πt) + 0.3 sin(4πt)`, `y(t) = 1.1 sin(2πt) + 0.25 sin(6πt)`.
- **Track construction** from 180 segments with a configurable half-width.
- **PyBullet rendering** helpers for top, isometric, and chase views.
- **Motion snapshots and video export** with `imageio`.
- A first-iteration notebook (`try1_KOLI_task1.ipynb`) kept for comparison.

## Notebooks

| Notebook | Purpose |
|----------|---------|
| `simulation.ipynb` | Final four-wheeled robot, racetrack generation, rendering, and drive test |
| `try1_KOLI_task1.ipynb` | First attempt: two-wheeled robot and earlier track model |

## How it works

1. Connect to PyBullet in `DIRECT` mode (headless, works on Colab).
2. Load a ground plane and set gravity to `-9.807 m/s²`.
3. Build URDF strings for the robot and track, then write them to `urdfs/`.
4. Spawn 180 track segments around the centreline, plus start/finish markers.
5. Step the simulation, capture frames, and save snapshots or a GIF/MP4.
6. Inspect joint states and robot pose with small dataclass helpers.

## Run it

```bash
pip install pybullet imageio numpy pillow matplotlib
jupyter notebook simulation.ipynb
```

In Colab, mount Drive first and update the `%cd` cell to your project directory. The
notebook writes generated URDFs to `urdfs/` and renders to `urdfs/teleport_snapshots/`.

## Repository layout

```
.
├── simulation.ipynb        # final simulation
├── try1_KOLI_task1.ipynb   # first iteration
└── KOLI.docx_3_.pdf        # assignment report
```

## Notes

- The notebooks use absolute Colab/Drive paths; adjust the `%cd` and output directories.
- `p.connect(p.DIRECT)` keeps rendering headless. Use `p.GUI` locally to watch the run.
- Generated URDFs and videos are not committed.

## Author

**Rohini Koli** — robotics, computer vision, and AI engineering.

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
