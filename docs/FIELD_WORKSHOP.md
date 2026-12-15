# CragForge field workshop

Use the [live demo](https://brajesh31-dev.github.io/cragforge-3d/) or a local Vite server to compare how the geometry changes with a deliberate single change. The application is a WebGL 2 workshop, not a terrain-editing suite or a mesh-export tool.

## Compare two geological forms

1. Start with **Rock field**, choose **Granite**, and leave **Quality** on **Preview**. Note the footprint, terrain and seed. In **Inspect → Final**, look at the large silhouette and the transition at ground level.
2. Switch only **Geology** to **Sandstone**, keeping the other settings fixed. Compare the bedding and larger outline instead of attributing every lighting difference to a geometry change. Use **Wireframe** to see the tessellation and **Triplanar weights** to inspect the material projections.
3. Select **Cliff**. Compare **Crown → Natural** and **Planar / buildable** as a geometry choice. Inspect the result from the side or top before changing the lighting. Adjust **Cliff height** in small steps and keep the seed fixed.
4. With **Showcase · progressive**, wait for refinement to settle before comparing metrics. A quick low-resolution mesh can appear first. If you change a setting during refinement, the newest design takes precedence.
5. If a custom footprint is needed, use **Draw new area** and then use mesh selection or **Edit boundary** to edit the boundary with the pointer. For a repeatable comparison, start from a built-in footprint and record the controls used.

## Read the diagnostics with the scene in view

| What you see | What it helps explain | What it doesn't prove |
| --- | --- | --- |
| Boundary edges | Whether the audited main mesh has open topological edges | That every transition or separate talus instance was audited as the same closed solid |
| Degenerate triangles and winding conflicts | Whether the audited surface contains collapsed faces or inconsistent winding | That a dense shape looks natural from every angle |
| Signed volume | Whether the audited surface encloses a meaningful consistently oriented volume | That the material setup or final rendering is correct |
| Cell size and triangle count | How extraction resolution contributes to geometry and cost | Final frame rate on a particular GPU |
| Build time and draw calls | Separate CPU build observations from draw workload | A guaranteed input delay or frame-rate target |

A failed refinement can leave the preview available for comparison. A new seed, preset, or footprint is a new input; don't compare timings as though the geometry were identical.

## Input, rendering, and output boundaries

The control panel uses native buttons, selects, and sliders. Test keyboard focus and value changes with those controls. Canvas footprint drawing and dragging boundary handles are pointer tasks; don't assume this demo supplies a keyboard alternative to editing the canvas. If a control is clipped or focus is unclear, record the browser, viewport, mode, and control name. Compare the still images on the [repository README](../README.md) if the local device does not support WebGL 2.

The app does not offer an OBJ, STL, or GLB download. Worker “transfer” refers to typed geometry buffers moving back to the renderer inside the app, not a file written to your device. Keep screenshots or configuration notes for a workshop comparison; do not assume they can reopen an editable design.

For field extraction, terrain details, build commands, and input constraints, see the [project README](../README.md).
