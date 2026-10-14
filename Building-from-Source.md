# Building from Source

## Prerequisites

Before compiling MinecraftDS, make sure you have installed the **BlocksDS development environment** described on the [Wiki home page](Home).

You will also need the following assets:

- A **256×256 texture atlas**, containing 16×16 textures.
- The `grit` tool to convert the texture atlas into C source files.
- A `icon.gif` file compatible with the Nintendo DSi icon format.

## Texture Atlas

Create a 256×256 texture atlas containing your 16×16 textures.

**Transparency is represented by the color `#FF00FF` (magenta).**

Use `grit` to convert the texture atlas into the following files (the command is in command.txt):

- `TextureAtlas.h`
- `TextureAtlas.c`

Place the generated files in the appropriate project directories:

- `TextureAtlas.h` → `include/`
- `TextureAtlas.c` → `source/`

Make sure the generated files match the format expected by the project's source code.

## DSi Icon

The project requires an `icon.gif` file compatible with the Nintendo DSi icon format.

If you do not have a compatible icon, you can disable the icon specification in the `Makefile` by commenting out the corresponding line.

## Compilation

Once the development environment and required assets are ready, compile the project using the commands provided by the BlocksDS toolchain and the project's `Makefile`.