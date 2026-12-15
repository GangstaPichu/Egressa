# Third-party notices

Liminal Engine is built on the following open-source libraries. None of
their licenses require source distribution or copyleft — all are
permissive — but their terms are reproduced here for anyone shipping or
redistributing a built copy of this engine.

## GLFW

Window/input handling. zlib/libpng License.
https://www.glfw.org/license.html

## GLM (OpenGL Mathematics)

Vector/matrix math. MIT License.
https://github.com/g-truc/glm/blob/master/manual.md#section0 (licensing)

## nlohmann/json

Level JSON parsing. MIT License.
https://github.com/nlohmann/json/blob/develop/LICENSE.MIT

## Vulkan-Loader (Khronos Group)

The Vulkan API loader linked against at build time. Apache License 2.0.
https://github.com/KhronosGroup/Vulkan-Loader/blob/main/LICENSE.txt

## miniaudio (David Reid)

Audio playback/mixing backend, vendored in full at
`third_party/miniaudio.h`. Dual-licensed — either applies at your option:

> This software is available as a choice of the following licenses. Choose
> whichever you prefer.
>
> ### ALTERNATIVE 1 — Public Domain (The Unlicense)
>
> This is free and unencumbered software released into the public domain.
>
> Anyone is free to copy, modify, publish, use, compile, sell, or
> distribute this software, either in source code form or as a compiled
> binary, for any purpose, commercial or non-commercial, and by any means.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
> OR IMPLIED. See `third_party/miniaudio.h`'s own header comment or
> <http://unlicense.org/> for the full text.
>
> ### ALTERNATIVE 2 — MIT No Attribution
>
> Copyright David Reid
>
> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the
> "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
> OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
> MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
> IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
> CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
> TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
> SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## stb_truetype (Sean Barrett / RAD Game Tools)

Bakes `assets/fonts/DejaVuSans.ttf` into the HUD/menu text font atlas at
startup (see `TextRenderer.h`), vendored in full at
`third_party/stb_truetype.h`. Dual-licensed — either applies at your option:

> This software is available under 2 licenses -- choose whichever you prefer.
>
> ### ALTERNATIVE A — MIT License
>
> Copyright (c) 2017 Sean Barrett
>
> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the
> "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to
> the following conditions: the above copyright notice and this permission
> notice shall be included in all copies or substantial portions of the
> Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
> OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
> MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
> IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
> CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
> TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
> SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
>
> ### ALTERNATIVE B — Public Domain (www.unlicense.org)
>
> This is free and unencumbered software released into the public domain.
> Anyone is free to copy, modify, publish, use, compile, sell, or
> distribute this software, either in source code form or as a compiled
> binary, for any purpose, commercial or non-commercial, and by any means.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
> OR IMPLIED. See `third_party/stb_truetype.h`'s own header comment or
> <http://unlicense.org/> for the full text.

## DejaVu Sans

The HUD/menu font itself, `assets/fonts/DejaVuSans.ttf`, baked into a real
glyph atlas via stb_truetype above (replacing the previous hand-authored
5x7 pixel font). `assets/fonts/DejaVuSans-Bold.ttf` (UI-appeal pass, item
TYPE) is the sibling Bold weight from the exact same DejaVu release —
verified byte-identical to the system-installed
`/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf` — used only by
BEditor's own section-header font atlas slot (`Fonts[1]`, see
`EditorRenderer.cpp`'s `headerFontPath()`); the game binaries' HUD text
still bakes only the Regular weight. Both weights are covered by the same
one license below. Derived from Bitstream Vera, under a permissive license
that explicitly allows bundling with and distributing as part of other
software:

> Copyright (c) 2003 by Bitstream, Inc. All Rights Reserved. Bitstream Vera
> is a trademark of Bitstream, Inc. DejaVu changes are in public domain.
>
> Permission is hereby granted, free of charge, to any person obtaining a
> copy of the fonts accompanying this license ("Fonts") and associated
> documentation files (the "Font Software"), to reproduce and distribute
> the Font Software, including without limitation the rights to use, copy,
> merge, publish, distribute, and/or sell copies of the Font Software, and
> to permit persons to whom the Font Software is furnished to do so,
> subject to the following conditions: the above copyright and trademark
> notices and this permission notice shall be included in all copies of
> one or more of the Font Software typefaces. The Font Software may be
> sold as part of a larger software package but no copy of one or more of
> the Font Software typefaces may be sold by itself.
>
> THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
> EXPRESS OR IMPLIED. See
> <https://dejavu-fonts.github.io/License.html> for the full text.

## GLSL shader compiler (glslc / glslangValidator)

Used only at build time to compile `shaders/*.vert`/`*.frag` to SPIR-V —
not linked into or shipped with the built executable, so no runtime
attribution obligation, but noted here for completeness. Part of the
Vulkan SDK / glslang project, Apache License 2.0 (Google/Khronos Group).
https://github.com/KhronosGroup/glslang/blob/main/LICENSE

## stb_image

- Source: https://github.com/nothings/stb (third_party/stb_image.h, v2.30)
- License: public domain / MIT (dual licensed, at your option)
- Used for: decoding custom texture PNGs (userDataDir()/textures/ — see
  src/TextureLibrary.h, Milestone 193)

## stb_image_write

- Source: https://github.com/nothings/stb (third_party/stb_image_write.h,
  header-only, same release family as stb_image.h above)
- License: public domain / MIT (dual licensed, at your option)
- Used for: writing a scratch heightmap PNG fixture in
  TerrainPatchTests.cpp only (Workstream A Stage 1's `importTerrainHeightmap()`
  test) — not used anywhere in the shipped engine/game binaries, only the
  test executable.

## AMD FidelityFX Super Resolution 1.0 (FSR1)

The spatial upscaler behind the Settings menu's UPSCALING option
(Milestone 208). AMD's own header-only reference implementation, vendored
UNMODIFIED under `shaders/fsr/` — `ffx_a.h` (the shared GPU intrinsics
prelude) and `ffx_fsr1.h` (EASU + RCAS). This project's own thin shaders
`shaders/fsr_easu.frag`/`fsr_rcas.frag` only provide the texture-gather
callbacks the headers require and call `FsrEasuF`/`FsrRcasF`; the actual
upscale/sharpen math is all AMD's. The full license text ships alongside
the headers at `shaders/fsr/LICENSE.txt`.

- Source: https://github.com/GPUOpen-Effects/FidelityFX-FSR (FSR 1.0)
- License: MIT
- Copyright (c) 2021 Advanced Micro Devices, Inc. All rights reserved.

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the
> "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish,
> distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to
> the following conditions: the above copyright notice and this
> permission notice shall be included in all copies or substantial
> portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
> OR IMPLIED. See `shaders/fsr/LICENSE.txt` for the full text.
