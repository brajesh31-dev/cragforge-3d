# CragForge 3D architecture

CragForge separates the authored footprint, scalar field, mesh extraction, and renderer. This distinction matters during editing: an immediate coarse preview favors responsiveness, while the worker can refine the same design without writing frames or constructing WebGL resources.

~~~mermaid
flowchart LR
  P[Footprint terrain geology and seed] --> S[Semantic plan]
  S --> C[Local preview compilation]
  S --> W[Worker refinement request]
  W --> I[Terrain-aware implicit field]
  I --> M[Shared-edge extraction and topology audit]
  M --> T[Transferable typed arrays]
  T --> R[Hydrate and render current result]
  C --> R
~~~

## Where changes belong

| Layer | Source | Boundary |
| --- | --- | --- |
| Formation and authored controls | [Editor](../index.html) and [planner](../src/landscaping-planner.js) | Converts the visible settings and boundary into the semantic plan. |
| Terrain and shape | [Terrain](../src/landscaping-terrain.js) and [field](../src/landscaping-field.js) | Keep the field, terrain relations, and topology tests independent of the rendering surface. |
| Compile geometry | [Compiler](../src/landscaping-compiler.js) | Generates the fused bodies and talus from a seeded plan; tests let geometry can be inspected independently of WebGL. |
| Worker and transfer | [Worker](../src/landscaping-worker.js), [refinement coordinator](../src/refinement-worker.js), [transfer helpers](../src/landscaping-transfer.js) | Passes data and typed arrays, not materials, renderer state, or callbacks. |
| Presentation | [Editor](../index.html) and [materials](../src/landscaping-materials.js) | Rebuilds display geometry, applies material and debug views, and renders the current mesh. |

The coarse preview remains available while a progressive refinement runs. Superseded requests may be cancelled; their eventual replies must not replace a newer edit. A transfer failure should not remove the already available preview. Compare the real worker against the synchronous compilation with the same seed, footprint, terrain mode, and quality. Faster main-thread availability does not imply faster computation or a guaranteed frame rate.

When changing a preset, compare topology and signed volume first, then material transitions in the browser. When changing packaging, check the actual generated worker and asset requests at the Pages subpath. For an intentional visual comparison, use the [field workshop](FIELD_WORKSHOP.md) and change one variable at a time.
