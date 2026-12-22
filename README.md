# raylib-guile

GNU Guile 3.0 bindings for [raylib](https://github.com/raysan5/raylib) 6.0.

This repository is a fork of [petelliott/raylib-guile](https://github.com/petelliott/raylib-guile), updated for **raylib 6.0** with Nix flake packaging, improved pointer/`NULL` safety, and macOS/Linux support.

## What's Changed in This Fork

- **raylib 6.0 support**: Updated `VERSION` and checked-in `raylib_api.xml` for raylib 6.0, plus typedef alias resolution for pointer types and `ModelAnimPose` in `generate-bindings.scm`.
- **Safer C/Guile conversions**:
  - `NULL` C strings and pointers return `#f` in Scheme instead of crashing with `SIGSEGV`.
  - `#f` in Scheme maps to `NULL` for string and pointer parameters.
  - Struct pointer parameters accept typed foreign objects, raw Guile pointers (`SCM_POINTER_P`), or `#f`.
- **Nix flake & overlay (`flake.nix`, `default.nix`)**:
  - Multiplatform package (`packages.default` / `packages.raylib-guile`), dev shell (`devShells.default`), and overlay (`overlays.default`).
  - **macOS Boehm GC fix**: Rebuilds `boehmgc` with `--enable-large-config` / `-DLARGE_CONFIG` and overrides `guile_3_0` so loading Cocoa/Metal frameworks during `InitWindow` doesn't hit Boehm GC's default `MAX_ROOT_SETS` abort/segfault.
  - **Linux OpenGL support**: On non-NixOS `x86_64-linux`, the dev shell wraps `guile` with `nixGLMesa` (while invoking `guile` directly on NixOS).
- **Portable Makefile**: Uses `$(CC)` and `pkg-config` for both `cflags` and `libs` (fixing linking on macOS arm64 and Nix toolchains), supports `PREFIX`/`DESTDIR`/`GUILE_EXTENSIONDIR`/`GUILE_SITEDIR`, and uses `#!/usr/bin/env guile`.

## Quick Start (Nix)

### Development shell

Enter the dev shell with Guile 3.0, raylib 6.0, and `raylib-guile` ready to use:

```sh
nix develop
```

Then run an example:

```sh
guile examples/core/core-basic-window.scm
guile examples/shapes/shapes_basic_shapes.scm
```

> **Note (macOS):** On macOS, the first `nix develop` or `nix build` compiles `boehmgc` (with `LARGE_CONFIG`) and `guile_3_0` from source. Subsequent runs use the Nix store cache.

### Build the package

```sh
nix build
```

This installs:
- `result/lib/guile/3.0/extensions/libraylib-guile.so`
- `result/share/guile/site/3.0/raylib.scm`

### Using `raylib-guile` in Another Flake

Apply `raylib-guile.overlays.default` to `nixpkgs`. This provides `pkgs.raylib-guile` and, on macOS, also applies the `boehmgc` `LARGE_CONFIG` override to `pkgs.guile_3_0` so raylib windows do not crash at runtime.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
    nixgl.url = "github:nix-community/nixGL";
    raylib-guile.url = "github:jjwatt/raylib-guile";
  };

  outputs = { self, nixpkgs, flake-utils, nixgl, raylib-guile }:
    flake-utils.lib.eachSystem [ "aarch64-darwin" "x86_64-linux" "aarch64-linux" ] (system:
      let
        overlays = [ raylib-guile.overlays.default ]
          ++ (if system == "x86_64-linux" then [ nixgl.overlay ] else [ ]);
        pkgs = import nixpkgs { inherit system overlays; };

        guile-wrapped =
          if system == "x86_64-linux" then
            pkgs.writeShellScriptBin "guile" ''
              if [ -e /etc/NIXOS ]; then
                exec ${pkgs.guile_3_0}/bin/guile "$@"
              else
                exec ${pkgs.nixgl.nixGLMesa}/bin/nixGLMesa ${pkgs.guile_3_0}/bin/guile "$@"
              fi
            ''
          else
            pkgs.guile_3_0;
      in
      {
        devShells.default = pkgs.mkShell {
          buildInputs = [
            pkgs.gmp
            guile-wrapped
            pkgs.raylib
            pkgs.raylib-guile
          ];
          shellHook = ''
            export GUILE_LOAD_PATH="$PWD:${pkgs.raylib-guile}/share/guile/site/3.0:$GUILE_LOAD_PATH"
            export GUILE_EXTENSIONS_PATH="$PWD:${pkgs.raylib-guile}/lib/guile/3.0/extensions:$GUILE_EXTENSIONS_PATH"
          '';
        };
      }
    );
}
```

For a working consumer repository using this setup, see [jjwatt/play-guile](https://github.com/jjwatt/play-guile).

## Building Without Nix (`make`)

### Prerequisites

- GNU Guile 3.0 or later
- raylib 6.0 built as a shared library (matching `raylib_api.xml`)
- `pkg-config` and a C compiler (`gcc` or `clang`)

> **macOS without Nix:** Make sure your Guile's `bdw-gc` (`boehmgc`) is built with `--enable-large-config` (`-DLARGE_CONFIG`); otherwise initializing a raylib window on macOS can abort with Boehm GC's `Too many root sets` error.

### Build and install

```sh
make
sudo make install
```

You can override installation paths with `PREFIX`, `DESTDIR`, `GUILE_EXTENSIONDIR`, and `GUILE_SITEDIR`:

```sh
make install PREFIX=/custom/prefix
```

To run locally without installing, point Guile at the current directory:

```sh
GUILE_LOAD_PATH="$PWD" GUILE_EXTENSIONS_PATH="$PWD" guile examples/core/core-basic-window.scm
```

### Updating the raylib API version

`raylib-guile` generates `raylib-guile.c` and `raylib.scm` from `raylib_api.xml` using `generate-bindings.scm`. The XML for raylib 6.0 is checked into this repository so offline/Nix builds work reliably.

To target a different raylib version:
1. Update `VERSION` to the desired git ref (branch, tag, or commit) in `raysan5/raylib`.
2. Remove `raylib_api.xml` and run `make raylib_api.xml` (requires `wget`), or generate `raylib_api.xml` directly using raylib's parser.
3. Run `make` to regenerate `raylib-guile.c`, `raylib.scm`, and `libraylib-guile.so`.

## Generated API

Import the bindings with:

```scheme
(use-modules (raylib))
```

### Functions, Enums, and Colors

- Supported raylib functions are exported directly under their C names (e.g., `InitWindow`, `BeginDrawing`, `DrawCircle`, `CloseWindow`).
- Enum values are exported as integer constants (e.g., `KEY_RIGHT`, `CAMERA_PERSPECTIVE`, `FLAG_MSAA_4X_HINT`, `BLEND_ALPHA`).
- Standard raylib palette colors are exported as `Color` foreign objects (`RAYWHITE`, `BLACK`, `DARKBLUE`, `SKYBLUE`, etc.).

### Structs

Both by-value and pointer struct parameters accept the same Guile foreign object. For every non-blacklisted struct, the following procedures are generated:

```scheme
(make-<Struct> field1 field2 ...)
(<Struct>-<field> obj)
(<Struct>-set-<field>! obj value)
```

For example:

```scheme
(define pos (make-Vector2 100.0 200.0))
(Vector2-x pos)           ; => 100.0
(Vector2-set-x! pos 150.0)
```

`make-Matrix` is defined in Scheme (16 arguments) because Guile's `scm_c_define_gsubr` supports at most 10 required arguments.

### Pointers and `NULL`

- Passing `#f` for a string (`char *`) or pointer parameter passes `NULL` to C.
- C functions returning a `NULL` string or pointer return `#f` in Scheme.
- Struct pointer parameters accept either a typed foreign object, a raw Guile pointer (`SCM_POINTER_P`), or `#f`.

### Limitations

Some structs with complex internal pointers/arrays (`Image`, `Mesh`, `Shader`, `Model`, `ModelAnimation`, `Wave`, `AudioStream`, `Music`, `Font`, `Material`, `BoneInfo`, `VrDeviceInfo`, `VrStereoConfig`, `FilePathList`, `AutomationEvent`, `AutomationEventList`) are available as opaque foreign objects without generated field accessors. Functions using variadic arguments, callbacks, or raw out-buffers are currently blacklisted in `generate-bindings.scm`.

## Examples

The `examples/` directory contains Scheme translations of raylib examples:

- `examples/core/core-basic-window.scm`
- `examples/core/core-input-keys.scm`
- `examples/core/core-3d-camera-first-person.scm`
- `examples/shapes/shapes_basic_shapes.scm`

## License

Licensed under the [zlib license](LICENSE), matching raylib and the upstream `petelliott/raylib-guile` project.
