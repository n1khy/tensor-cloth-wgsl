![Tensor Cloth WGSL](assets/banner.jpg)

# Tensor Cloth WGSL

Real-time Extended Position-Based Dynamics (XPBD) cloth simulation engine in TypeScript and WebGPU compute shaders (WGSL), with a headless CPU reference solver for testing and non-WebGPU environments.

## Features

- **Core simulation (`ClothSimulation`)**: Sub-stepped XPBD distance constraints, gravity, wind, damping, sphere and ground-plane collisions, plus WebGPU compute dispatch and CPU fallback.
- **Mesh & constraint extraction (`ClothMeshGenerator`, `ColoredClothMesh`, `constraints`)**: Grid topology generation, dihedral hinge extraction, shear quads, and GPU buffer packing.
- **Graph coloring (`partitioner`)**: Edge interference adjacency builder, Welsh–Powell coloring for race-free parallel dispatches, histograms, indirect dispatch buffers, and execution plans.
- **Solvers & aerodynamics (`solvers`, `aerodynamics`)**: Chebyshev relaxation accelerator, spectral radius estimator, position blending, solver telemetry, wind field evaluation, and face aerodynamics.
- **Collision helpers (`collision`)**: Sphere, box, and capsule resolvers, spatial hash grid, and self-repulsion.
- **Metrics (`metrics`)**: Simulation energy tracking.
- **WGSL compute kernels (`shaders`)**: `xpbdPredictShader`, `xpbdDistanceShader`, `xpbdBendingShader`, `xpbdCollisionShader`, `xpbdColoredDistanceWGSL`, `normalUpdateWGSL`, plus isometric bending and aerodynamics shaders.
- **Three.js adapter (`ThreeIntegration`)**: Builds `BufferGeometry`-compatible position, normal, UV, and index buffers from `ClothSimulation`.

## Install

```bash
npm install tensor-cloth-wgsl
```

## Quick Start

```ts
import {
  ClothMeshGenerator,
  ClothSimulation,
  ThreeIntegration,
} from 'tensor-cloth-wgsl';

const topology = ClothMeshGenerator.generateGrid({
  width: 2.0,
  height: 2.0,
  segmentsX: 32,
  segmentsY: 32,
  pinnedCorners: ['top-left', 'top-right'],
  structuralCompliance: 1e-5,
  bendingCompliance: 1e-3,
});

const sim = new ClothSimulation(topology, {
  substeps: 12,
  gravity: [0.0, -9.81, 0.0],
  wind: [5.0, 0.0, 10.0],
  sphereCollider: {
    center: [0.0, 0.5, 0.0],
    radius: 0.55,
    friction: 0.3,
  },
  groundCollider: {
    height: -1.0,
    friction: 0.5,
  },
});

if (typeof navigator !== 'undefined' && navigator.gpu) {
  const adapter = await navigator.gpu.requestAdapter();
  if (adapter) {
    const device = await adapter.requestDevice();
    await sim.initGPU(device);
  }
}

// Step on GPU (when initialized) or CPU fallback
sim.step(1 / 60);

// Optional Three.js geometry adapter (reads CPU state arrays)
const geoDef = ThreeIntegration.createGeometryDefinition(sim);
// geoDef.positions, geoDef.normals, geoDef.uvs, geoDef.indices, geoDef.updateGeometry(geometry)
```

## Development

```bash
npm test          # Run Vitest unit & integration suite
npm run typecheck # Type-check with TypeScript (tsc --noEmit)
npm run build     # Build ESM bundle and .d.ts declarations into dist/
```

## Project Layout

```text
tensor-cloth-wgsl/
├── assets/          # Repository banner
├── examples/        # Standalone HTML example
├── scripts/         # CPU micro-benchmark script (scripts/benchmark.ts)
├── src/
│   ├── aerodynamics/
│   ├── collision/
│   ├── constraints/
│   ├── core/        # ClothSimulation, ThreeIntegration
│   ├── generator/   # WgslGenerator
│   ├── geometry/    # ClothMeshGenerator, ColoredClothMesh
│   ├── metrics/     # EnergyTracker
│   ├── partitioner/ # Graph coloring & indirect dispatch builders
│   ├── shaders/     # WGSL compute shader strings
│   ├── solvers/     # Chebyshev accelerator & telemetry
│   ├── types/
│   ├── utils/
│   └── index.ts
├── tests/           # Vitest suite
├── LICENSE
├── NOTICE
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## License

Licensed under the [Apache-2.0 License](LICENSE).

---

### Why this exists (Research Notes)

Old spring-based cloth simulations explode the moment you crank up stiffness — pull one corner too hard and the fabric turns into jagged math soup. Extended Position-Based Dynamics (XPBD) flips the problem around: instead of fighting runaway forces, it nudges particles straight back to where the cloth length actually allows them to be. These notes explain the Lagrange multiplier update and bending constraints behind stable real-time cloth.

→ [Read the Cloth Simulation write-up on Lunar Paradox Labs](https://labs.lunarparadox.com/tensor-cloth-wgsl)  
More write-ups: [labs.lunarparadox.com](https://labs.lunarparadox.com/) · Free browser tools: [products.lunarparadox.com](https://products.lunarparadox.com/)
