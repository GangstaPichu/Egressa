# Backrooms engine and editor: release builds

Version 2.18.86. Linux x86-64 builds of the game host and the editor, with the data they load at start-up.

## Run

    ./engine/Backrooms          # the game host
    ./editor/BEditor            # the editor

Both need a Vulkan capable graphics driver (or a software one such as lavapipe) and the usual system libraries.

## What is in this folder

- `engine/` and `editor/`: the programs, their compiled shaders (`shaders/`, SPIR-V), fonts and bundled example data.
- `SHA256SUMS.txt`: a checksum for every file (`sha256sum -c SHA256SUMS.txt`).

## Feedback

Please report problems and ideas as issues in this repository. Say which program and version you ran and what you did.

These are release builds: symbols, debug information and source paths are removed, and the shaders are compiled (SPIR-V). The source code
is not published here. Because the shader sources are not shipped, features that compile a shader from GLSL while running (the material
graph's forward compile) are not available in these builds.
