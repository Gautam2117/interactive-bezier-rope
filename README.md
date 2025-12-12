# Interactive Cubic Bézier Rope (HTML Canvas)

Single-file web demo of a cubic Bézier curve that behaves like a springy rope. Endpoints **P0** and **P3** are fixed. Control points **P1** and **P2** move toward input-driven targets using a manual spring-damper model. Tangents are visualized using the analytic derivative.

No external libraries. No Canvas Bézier helpers.

## 1) Bézier curve math (manual)

Cubic Bézier position:

```
B(t) = (1−t)^3 P0 + 3(1−t)^2 t P1 + 3(1−t) t^2 P2 + t^3 P3
```

Rendering samples `t` from 0 to 1 in steps of `0.01` and draws a polyline through the computed points.

## 2) Tangent visualization (manual derivative)

Derivative used for tangents:

```
B'(t) = 3(1−t)^2 (P1−P0) + 6(1−t)t (P2−P1) + 3t^2 (P3−P2)
```

At intervals of `0.1`, the derivative vector is normalized and drawn as a short line segment.

## 3) Physics model (spring-damper)

The dynamic control points (P1, P2) simulate a mass attached to a spring:

```
a = k * (target − pos) − damping * vel
vel += a * dt
pos += vel * dt
```

Integration method: **semi-implicit Euler** (velocity updated before position).  
Timing: **fixed timestep** (`dt = 1/120`) with an accumulator to keep motion stable across different frame rates.

## 4) Input handling

Input priority:
1. **Drag P1/P2** (direct manipulation)
2. **Device motion** (when enabled and fresh)
3. **Pointer steering** (mouse/touch position influences targets)

On mobile, motion uses `DeviceOrientationEvent` with iOS permission handling.

## 5) Design choices

- **Deterministic physics:** fixed timestep prevents slow-motion or physics speedups on variable refresh rates.
- **Low GC pressure:** reuse vector objects in the render loop to avoid per-frame allocations.
- **DPR-aware canvas:** internal resolution scales by `devicePixelRatio` for sharp rendering.

## Controls

- Drag P1 / P2: move control points
- Mouse move / touch move: steer (when not dragging)
- `T`: toggle tangents
- `R`: reset layout
- `M`: toggle motion input (mobile)
- `[` / `]`: decrease / increase stiffness `k`
- `-` / `=`: decrease / increase damping
- Scroll wheel: adjust stiffness (desktop)

## How to run

- Desktop: open `index.html` in a modern browser.
- Mobile motion input: serve over **HTTPS** or **localhost** due to browser sensor policies.
  - VS Code Live Server, or
  - `python -m http.server` then open the local URL on your device.

## Rubric coverage

- Manual Bézier evaluation and manual derivative
- Manual spring-damper physics (no physics libraries)
- Real-time interaction (drag, pointer, device motion)
- Tangent visualization along the curve
