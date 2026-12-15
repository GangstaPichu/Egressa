# Third-party notices

BEditor is built on the following open-source libraries. None of their
licenses require source distribution or copyleft — all are permissive —
but their terms are reproduced here for anyone shipping or redistributing
a built copy of this tool.

## GLFW

Window/input handling. zlib/libpng License.
https://www.glfw.org/license.html

## Vulkan-Loader (Khronos Group)

The Vulkan API loader linked against at build time. Apache License 2.0.
https://github.com/KhronosGroup/Vulkan-Loader/blob/main/LICENSE.txt

## Dear ImGui (Omar Cornut)

Immediate-mode UI toolkit (panels, buttons, sliders, property forms — see
the README's Status section for why this exists instead of a hand-rolled
widget system), vendored in full at `third_party/imgui/` (pinned to tag
`v1.91.9b-docking`, the docking branch; item ECW3, see `third_party/imgui/VENDORED.md`). MIT License — see `third_party/imgui/LICENSE.txt` for the
full text.

## tinyfiledialogs (Guillaume Vareille)

Native Save/Open/Select-folder dialogs (the Header bar's Export/Import
"Browse..." buttons — see the README's Status section), vendored in full
at `third_party/tinyfiledialogs/` (one C file). zlib License — see
`third_party/tinyfiledialogs/LICENSE.txt` for the full text.

## stb_truetype (Sean Barrett / RAD Game Tools)

Compiled in via Liminal Engine's shared `TextRenderer.cpp` (see
`cmake/CoreSources.cmake`) since BEditor's own UI-authoring canvas reuses
its `buildTextQuads()`/`buildSolidQuad()` layout math — but BEditor itself
never calls `loadFontAtlas()` (its canvas preview draws text through
Dear ImGui's own font instead), so this is present in the binary but never
exercised at runtime. Dual-licensed (MIT or public domain, at your
option) — see Liminal Engine's own `THIRD_PARTY_NOTICES.md` for the
full text, vendored at `../LiminalEngine/third_party/stb_truetype.h`.
