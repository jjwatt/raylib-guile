# AGENTS.md

Context and working guidelines for coding agents contributing to `raylib-guile`.

## Project Overview

`raylib-guile` provides GNU Guile 3.0 bindings for **raylib 6.0**. It is a fork of `petelliott/raylib-guile` maintained for raylib 6.0 with Nix flake packaging and macOS/Linux support.

Instead of hand-writing wrappers, `generate-bindings.scm` parses raylib's XML API description (`raylib_api.xml`) and generates:
1. `raylib-guile.c` — C extension using `<libguile.h>` and `<raylib.h>`, compiled into `libraylib-guile.so`.
2. `raylib.scm` — Guile `(raylib)` module that calls `(load-extension "libraylib-guile" "init_raylib_guile")` and defines enum constants, color constants, and `make-Matrix`.

## Repository Layout

- `generate-bindings.scm` — Guile script that parses `raylib_api.xml` and emits `raylib-guile.c` and `raylib.scm`. **Edit this file, never the generated outputs.**
- `raylib_api.xml` — Raylib 6.0 API XML. Listed in `.gitignore` (from upstream) but **intentionally force-tracked in git** so offline/sandboxed Nix builds work without network access.
- `VERSION` — Target raylib version (`6.0`). Read by `default.nix` for the derivation version and by `Makefile` if downloading `raylib_api.xml`.
- `Makefile` — Builds `raylib.scm`, `raylib-guile.c`, and `libraylib-guile.so`; installs into `GUILE_EXTENSIONDIR` and `GUILE_SITEDIR`.
- `default.nix` — Nix derivation for `raylib-guile` (also applies the Darwin `boehmgc` overlay when evaluated standalone).
- `flake.nix` / `flake.lock` — Multiplatform flake exporting `packages.default`, `packages.raylib-guile`, `devShells.default`, and `overlays.default`.
- `examples/` — Runnable Guile + raylib examples (`core/` and `shapes/`).

## Build & Verification Commands

### Nix (Primary)

```sh
# Build the package
nix build

# Enter the dev shell (guile, raylib, raylib-guile, pkg-config, gmp)
nix develop

# Non-GUI smoke test (verifies module + shared extension load & struct accessors)
nix develop --command guile -c '(use-modules (raylib)) (display (Vector2-x (make-Vector2 3.5 4.5))) (newline)'
```

### Local Iteration Inside `nix develop`

`flake.nix`'s `shellHook` prepends `$PWD` to `GUILE_LOAD_PATH` and `GUILE_EXTENSIONS_PATH`, so building locally in the working tree shadows the Nix store package:

```sh
make clean && make
guile examples/core/core-basic-window.scm
```

Note: Do not commit generated build artifacts (`raylib-guile.c`, `raylib.scm`, `libraylib-guile.so`, `result`).

## Architecture & Important Details

### Binding Generator (`generate-bindings.scm`)

- **Type resolution (`resolve-typedef`, `sanitize-type`, `deptr-type`)**:
  - Maps typedef aliases (`Quaternion` -> `Vector4`, `Texture2D`/`TextureCubemap` -> `Texture`, `RenderTexture2D` -> `RenderTexture`, `Camera` -> `Camera3D`, `ModelAnimPose` -> `Transform *`), including pointer-to-alias types (e.g., `Camera *` -> `Camera3D *`).
  - Strips `const ` and rewrites `unsigned ` to `u` (matching Guile's `scm_to_uint`/`scm_from_uchar`, etc.).
- **Foreign objects**:
  - Every raylib struct gets a foreign object type `rgtype_<Name>` with 1 slot (`data`).
  - Value allocations use `scm_gc_malloc_pointerless(sizeof(<Struct>), "raylib-guile ptr")`.
  - **Guile 10-arg gsubr limit**: `scm_c_define_gsubr` supports at most 10 required arguments. `Matrix` has 16 fields, so `construct-Matrix` takes 0 args and `make-Matrix` is emitted in Scheme via `custom-struct-constructors`. Any new struct with >10 fields will need the same treatment.
- **NULL and pointer safety (`scm->c` and `c->scm`)**:
  - `char *` / `uchar *`: `#f` -> `NULL` (non-NULL strings freed via `scm_dynwind_free`); C `NULL` -> `#f`.
  - Struct pointers: `#f` -> `NULL`; `SCM_POINTER_P` -> `scm_to_pointer`; otherwise asserts `rgtype_<Struct>` and extracts slot 0. Return values wrap non-NULL pointers in `scm_make_foreign_object_1` and return `#f` for `NULL`.
  - Other pointers (`*`): `#f` <-> `NULL`, otherwise `scm_to_pointer` / `scm_from_pointer`.
  - Always call `scm_dynwind_begin(0)` / `scm_dynwind_end()` around `scm->c` conversions (already done in `generate-function` and `rgacc_make_*`; be careful if adding string/pointer handling in struct setters).
- **Blacklists**:
  - `struct-blacklist`: Structs that exist as opaque foreign object types without generated field accessors (typically structs containing C arrays or raw pointers).
  - `fn-blacklist`: Functions omitted from generated bindings (variadic functions, callbacks, raw out-buffers).

### Platform-Specific Gotchas

1. **macOS (Darwin) Boehm GC `LARGE_CONFIG` (Critical)**:
   - On macOS, calling `InitWindow` loads numerous Cocoa/Metal frameworks, exceeding Boehm GC's default `MAX_ROOT_SETS` and aborting/segfaulting (`Too many root sets`).
   - Both `flake.nix` (`gcOverlay`, included in `overlays.default`) and `default.nix` override `boehmgc` on Darwin with `--enable-large-config` and `-DLARGE_CONFIG` and rebuild `guile_3_0` against it.
   - Downstream flakes (e.g., `jjwatt/play-guile`) **must** apply `raylib-guile.overlays.default` to `nixpkgs` so their `guile_3_0` gets the patched `boehmgc`.
   - First build on macOS compiles `boehmgc` and `guile_3_0` locally (~10 minutes).
2. **Linux (`x86_64-linux`) OpenGL via `nixGL`**:
   - On non-NixOS `x86_64-linux`, Nix-built OpenGL apps cannot find host GPU drivers without `nixGL`.
   - `flake.nix` wraps `guile` on `x86_64-linux`: if `/etc/NIXOS` exists, it runs `guile` directly; otherwise it invokes `nixGLMesa`.
   - Note: Because `writeShellScriptBin` replaces `pkgs.guile_3_0` in `buildInputs` on `x86_64-linux`, Guile's Nix setup hook does not run automatically there unless `GUILE_LOAD_PATH` / `GUILE_EXTENSIONS_PATH` explicitly include `${raylib-guile}/share/guile/site/3.0` and `${raylib-guile}/lib/guile/3.0/extensions` (or `pkgs.guile_3_0` is handled appropriately).
3. **Makefile & Linking**:
   - Use `$(CC)` (not hardcoded `gcc`) and `pkg-config --cflags/--libs` for both `guile-3.0` and `raylib` so linking succeeds on macOS arm64 and inside Nix stdenv.
   - Keep `rm -f` flag before filenames (`rm -f ...`, not `rm ... -f`) for BSD/macOS `rm` compatibility.

## Updating Raylib Versions

1. Check what version of `raylib` `nixpkgs` provides (`nix eval .#packages.aarch64-darwin.default.buildInputs --apply 'xs: map (x: x.name) xs'`).
2. Update `VERSION` and obtain a matching `raylib_api.xml` (commit with `git add -f raylib_api.xml` if needed since it is in `.gitignore`).
3. Check for new typedef aliases, structs with >10 fields, or unsupported signatures in `generate-bindings.scm`.
4. Rebuild with `nix build` and verify both module loading and a window-opening example.
