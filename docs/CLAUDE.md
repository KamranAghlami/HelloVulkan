# Project guide

HelloVulkan renders a single hardcoded triangle with Vulkan + GLFW. It's a single-translation-unit
app following the structure of vulkan-tutorial.com.

## Build & run

Prerequisites:
- **Vulkan SDK** installed and discoverable by CMake's `find_package(Vulkan)`. The SDK's `glslc`
  must be found (`Vulkan_GLSLC_EXECUTABLE`) — it compiles the shaders at build time.
- **Network access on first configure**: spdlog, GLFW, and glm are fetched via CMake `FetchContent`.

```bash
cmake -S . -B build          # configure (Debug by default → validation layers ON)
cmake --build build          # build the app AND compile shaders to build/shaders/*.spv
./build/HelloVulkan          # run
```

Release build (defines `NDEBUG`, which disables validation layers):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The `build/` directory (any case) is gitignored. There is **no test suite**.

## Architecture

- All logic is in `src/main.cpp` as `HelloTriangleApplication`. `run()` drives
  `init_window → init_vulkan → main_loop → cleanup`. `init_vulkan()` is the readable index of the
  full setup order: instance → debug messenger → surface → physical/logical device → swapchain →
  image views → render pass → graphics pipeline → framebuffers → command pool/buffers → sync objects.
- **No vertex buffers**: the triangle's positions and colors are hardcoded in `src/shaders/shader.vert`
  and indexed by `gl_VertexIndex`; `vkCmdDraw(cmd, 3, 1, 0, 0)` just draws 3 vertices.
- The render loop (`draw`) uses `MAX_FRAMES_IN_FLIGHT` frames in flight with per-frame
  semaphores/fences. It recreates the swapchain on resize / `VK_ERROR_OUT_OF_DATE_KHR` /
  `VK_SUBOPTIMAL_KHR` (`recreate_swapchain`), triggered by the GLFW framebuffer-resize callback.

## Compile-time configuration (important, non-obvious)

- Tunables live in **`cmake/config.cmake`**: `WINDOW_WIDTH`, `WINDOW_HEIGHT`, `MAX_FRAMES_IN_FLIGHT`.
  They are injected via `configure_file` from `src/HelloVulkan_config.h.in` into the generated
  `build/HelloVulkan_config.h` (included as `"HelloVulkan_config.h"`). **To change window size or
  frames-in-flight, edit `cmake/config.cmake` and re-run CMake — not `main.cpp`.**
- That generated header also defines `SHADER_BINARY_DIRECTORY` as an **absolute** path to
  `build/shaders`, which `main.cpp` uses to load the `.spv` files at runtime. Because the path is
  baked at configure time, the build tree is not relocatable.

## Shaders

GLSL sources in `src/shaders/` are compiled to SPIR-V by a CMake custom command (`glslc`) into
`build/shaders/<name>.spv` via the `HelloVulkan_Shaders` target, which the executable depends on.
Editing a shader triggers recompilation on the next build.

## Platform & debug notes

- Validation layers (`VK_LAYER_KHRONOS_validation`) and the debug-utils messenger are enabled only in
  debug builds (`!NDEBUG`). `debug_callback` suppresses anything below WARNING.
- macOS is handled under `#if __APPLE__`: the portability-enumeration instance flag/extensions and the
  `VK_KHR_portability_subset` device extension.
- Logging is spdlog with `SPDLOG_ACTIVE_LEVEL=SPDLOG_LEVEL_TRACE`. Use the `SPDLOG_*` macros (not the
  plain `spdlog::` functions) so compile-time level filtering applies.

## Conventions

- Members are `m_`-prefixed; functions and locals are `snake_case`.
- Vulkan objects are built with explicit zero-initialized `Vk...CreateInfo{}` structs; failures throw
  `std::runtime_error` with UPPER_SNAKE_CASE codes (e.g. `VULKAN_CREATE_INSTANCE_FAILURE`).

## Project memory

Durable project notes live in `docs/memory/` (index at `docs/memory/MEMORY.md`), committed with the
code. Record non-obvious project facts there rather than in machine-local `~/.claude`.
