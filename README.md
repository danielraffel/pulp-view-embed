# pulp-view-embed

A flat C ABI for putting a designed UI inside a plugin built with JUCE, iPlug2 or any other C++ host. Import a design from a tool such as Figma, point the embed at the result, and it renders as a child view of your plugin window. Controls bind to your host parameters by string key. Your code only includes `pulp_view_embed.h`.

The view is rendered by [Vellum](https://github.com/Generous-Corp/vellum), a UI framework built as the front end for [Pulp](https://github.com/Generous-Corp/pulp), an audio plugin framework.

Status: experiment. Not for production use.

Ready-made adapters: [pulp-embed-juce](https://github.com/danielraffel/pulp-embed-juce), [pulp-embed-iplug2](https://github.com/danielraffel/pulp-embed-iplug2), and a JUCE starter project, [pulp-embed-juce-template](https://github.com/danielraffel/pulp-embed-juce-template).

## Support

| Platform | Built and tested in CI | Not supported yet |
|---|---|---|
| macOS arm64 | Library build, `embed-smoke` and `embed-frame-gate` tests | |
| Windows x64 | Nothing. The job fails with "Vellum SDK ... not published" | Everything, until Vellum ships a Windows SDK |
| Linux x64 | Nothing. The job fails with "Vellum SDK ... not published" | Everything, until Vellum ships a Linux SDK |

Tests that create a window carry the `gui` label in the adapter repos and run in GitHub CI only. The C ABI itself has no platform-specific types. The parent window handle is `NSView*` on macOS, `HWND` on Windows and an X11 `Window` on Linux.

## Requirements

- Vellum SDK 0.2.6 and Pulp SDK v1.300.4, both for macOS arm64.
- CMake 3.24 or newer and a C++20 compiler.

## Quickstart

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="/path/to/vellum-sdk;/path/to/pulp-sdk"
cmake --build build
ctest --test-dir build -R 'embed-smoke|embed-frame-gate' --output-on-failure
```

Add `-DPULP_VIEW_EMBED_SHARED=ON` to build `libpulp_view_embed.dylib`, which exports only the `pulp_embed_*` symbols.

Using it from a host:

```c
PulpEmbedDesc desc = { /* size, scale, host callbacks */ };
PulpEmbedView* view = NULL;
pulp_embed_create_from_design_json(&desc, "ui-project/design/ir/sources/main.designir.json", &view);
pulp_embed_attach(view, parent);   // NSView*, HWND or X11 Window
pulp_embed_tick(view);             // from your editor timer
pulp_embed_destroy(view);
```

Import the design with Vellum's importer, then map the keys from `pulp_embed_param_key` to your parameters. The Vellum 0.2.6 SDK has no `vellum` binary yet. Until the launcher ships, run `python3 -s -E <vellum-sdk>/vellum_cli.py <command>` wherever this file says `vellum <command>`. python3 is required. The Figma importer drops audio widget bindings, so knobs are imported as plain shapes. Bind them by hand in code, as pulp-embed-juce-template does.

```bash
vellum create ui-project --directory ui-project --no-verify
vellum import --project ui-project --source-type figma-plugin scene.pulp.json --as main
```

The design is written to `ui-project/design/ir/sources/main.designir.json`. See [docs/abi-reference.md](docs/abi-reference.md) for the other create paths.

## How it works

The host owns the parent window. The embed creates a child view inside it and renders with Vellum, on the GPU when available and on the CPU otherwise. Only opaque handles, plain structs and result codes cross the boundary, so no C++ type from Vellum or Pulp reaches your translation units.

C++ hosts that build against the same Vellum SDK can mount a hand-built `vellum::view::View` through `include/pulp_view_embed_native.hpp`.

## More

- [docs/abi-reference.md](docs/abi-reference.md): create paths, parameter bridge, asset callback, offscreen frames, reload, preflight validation.
- [docs/overlay-and-resize.md](docs/overlay-and-resize.md): z-order and resizing inside a host window.
- [MIGRATION.md](MIGRATION.md): moving an adapter from Pulp's old UI to Vellum.
- [COMPAT.md](COMPAT.md), [DISTRIBUTING.md](DISTRIBUTING.md): version pins and packaging.

## License

MIT
