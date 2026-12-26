# Botanical Point-Lines Studio

Interactive WebGL 3D botanical point-line sculptures featuring seven procedural arrangements — Stargazer Lily, Garden Rose, Red Spider Lily, Sunflower, Lavender, Hydrangea, and a six-species Mixed Bouquet.

**Live demo:** https://devansh-code-02.github.io/botanical-point-lines-studio/

## Highlights

- **Fast, smooth WebGL rendering**: Zero-GC typed-array geometry builders, precomputed petal width lookup tables, compact 28-byte vertex buffers (`pts`, `fil`, `conn`), soft circular point rendering, and an LRU GPU buffer cache for instant switching between visited scenes.
- **Adaptive quality**: Automatically picks `Eco`, `Standard`, or `Ultra` based on device memory, cores, screen size, and pointer type, with live FPS monitoring and density-compensated point sizing.
- **Cross-device controls**: Unified multi-pointer 1-finger orbit with inertia, 2-finger pinch-to-zoom, mouse hover parallax, wheel zoom, double-tap/double-click reset, safe-area inset support, and `100dvh` mobile sizing.
- **Clean interface**: Floating species title, compact toolbar (**Pause/Resume**, **Controls**, **Hide UI / Zen Mode**), responsive controls popover / mobile bottom sheet (`Detail`, `Motion`, `Point size`, `Gentle auto-orbit`, `Reset view`, `Save PNG`), and a scrollable frosted flower dock.
- **Zero dependencies**: Single self-contained `index.html` file with WebGL context-loss recovery, `prefers-reduced-motion` support, and inline SVG favicon.

## Keyboard Shortcuts

- `Left` / `Right` (or `Up` / `Down`) — Previous / next flower
- `1`–`7` — Jump directly to a species
- `Space` — Pause / resume animation
- `R` — Reset view
- `H` — Hide / show interface
- `S` — Save PNG snapshot
- `Esc` — Close controls panel or restore UI
