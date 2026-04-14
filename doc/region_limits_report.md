# Technical Report: Terrain3D Region Limits and Scale Analysis

## 1. Is 1,024 regions a hard limit?
**Yes.** In the current architecture of Terrain3D, 1,024 is a hard limit. It is enforced across three layers:

*   **C++ Data Logic**: `Terrain3DData` uses a `REGION_MAP_SIZE = 32` (32x32 grid). Coordinate indexing uses bitmasking logic (`loc.x | loc.y & ~0x1F`) that strictly limits the grid to 32x32.
*   **Shader Uniforms**: The GPU shader uses fixed-size uniform arrays: `uniform int _region_map[1024]` and `uniform vec2 _region_locations[1024]`. Modern GPU hardware has strict limits on "Constant Buffer" sizes (often 16KB or 64KB), and 1,024 elements is already pushing the limits for cross-platform compatibility (especially for mobile/VR).
*   **GPU Texture Arrays**: Terrain data is stored in `Texture2DArray` objects. Most GPUs limit these to 2,048 or 4,096 layers. Since Terrain3D currently maps 1 region to 1 layer, you cannot exceed the GPU's layer limit.

## 2. Is it possible to increase the limit to 65,536 (256x256)?
**Not without a major architectural rewrite.**
*   **Uniforms**: 65,536 elements would require ~256KB of constant data, which exceeds the hardware limits of almost all GPUs. This data would have to be moved into a `Texture2D` and sampled, which is slower.
*   **Texture Storage**: No current GPU supports 65,536 layers in a `Texture2DArray`. To support this, Terrain3D would need to move to a **Virtual Texturing** or **Tiled Atlas** system, which is a massive change to the rendering pipeline.
*   **Memory**: Even if the GPU could handle the addresses, 65,536 regions would consume enormous amounts of system memory for the index maps alone.

## 3. Impact Analysis: 2048x2048 (32x32) vs. 256x256 (256x256)

### VRAM Usage (Critical for Oculus VR)
Terrain3D uses ~12 bytes per vertex (Height: 4, Control: 4, Color: 4).
*   **One 2048x2048 region**: ~48 MB VRAM.
*   **One 256x256 region**: ~0.75 MB VRAM.

For your **63,755 x 48,005** map:
*   Using **2048 size**: You need roughly **32 x 24 regions = 768 regions**.
*   **Total VRAM**: 768 regions * 48 MB = **36.8 GB VRAM**.

**Verdict for Oculus VR:** A Meta Quest 3 has only ~8GB of *total* shared memory (RAM + VRAM). Loading 36GB of terrain is impossible.

### Performance & Culling
*   **Larger Regions (2048)**:
    *   **Pros**: Fewer "draw calls" and less overhead in the region lookup logic.
    *   **Cons**: Poor culling. If any tiny corner of a 2km x 2km region is visible, the entire 48MB of data for that region must be in VRAM. This is "chunky" and inefficient for memory-constrained devices like VR.
*   **Smaller Regions (256)**:
    *   **Pros**: Excellent granularity. You only load exactly what is near the player.
    *   **Cons**: Higher CPU overhead to manage thousands of regions (if the limit were increased).

## Recommendations for the "Hong Kong Map" Project

1.  **Don't use 2048 size regions**: While it fits the 1,024 limit, the 36GB VRAM requirement will crash almost any PC and definitely won't work on Oculus VR.
2.  **Use 1024 size regions (Max)**: This is the largest supported size. At 32x32 regions, this gives you a 32km x 32km area. To cover 64km, you would need to implement a **Region Paging/Streaming system**.
3.  **Implement Streaming**: Instead of trying to increase the hard GPU limit, the better approach for a map of this scale is to keep the 32x32 (1024) limit in the shader, but **dynamically load and unload regions** from disk as the player moves.
    *   You would have 10,000 regions on disk.
    *   Only the 1,024 regions around the player are "Active" in the C++/Shader arrays.
4.  **Vertex Spacing**: Consider if you really need 1-unit spacing. If you increase vertex spacing to 2.0, your 32x32 grid of 1024-size regions becomes 65km x 65km, which fits your needs perfectly within the current limits.

**Final Conclusion**: It is **not feasible** to increase the limit to 65k regions. The best path forward is to use a larger **Vertex Spacing** (e.g., 2.0) or implement a **background loading/unloading system** for regions.
