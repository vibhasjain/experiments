# omma

WebGPU splash hero cloned from [omma.build/community/i4ija2ahsaip](https://omma.build/community/i4ija2ahsaip).

Open `index.html` in Chrome or Edge on macOS (WebGPU enabled by default in Chrome 113+).

## What it does

- 100 instanced 3D tubes (noodles) flowing on procedural Catmull-Rom flight paths
- Boids-style separation + mouse repulsion, all in TSL compute shaders
- 3D `OMMA` text built from Space Grotesk TTF via `TextGeometry`
- Camera parallax tied to cursor NDC

## Tech

- Three.js 0.183.2 WebGPU build (jsdelivr)
- TSL (Three Shading Language) for compute pipelines
- lil-gui (hidden by default — press `P`)
- stats-gl (hidden by default — press `P`)

All deps load from public CDNs. No build step.

## Hidden controls

- `P` — toggle lil-gui debug panel + orbit controls + stats
