# PixelForge drawing symmetry

The mobile editor exposes two independent canvas-center symmetry axes in Document tools:

- Vertical axis (left/right): reflects each brush sample across the vertical center line.
- Horizontal axis (top/bottom): reflects each brush sample across the horizontal center line.
- Both axes can be enabled together, producing four corresponding brush paths.

Symmetry is applied by the native stroke engine, so each reflected path remains continuous and uses the same brush size, brush shape, active layer, and selection mask as the original path. It works with the pencil, eraser, and Sombreador stroke modes.
