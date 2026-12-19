# C ABI reference

Everything here is declared in `include/pulp_view_embed.h`. The header reports its version as `PULP_VIEW_EMBED_ABI_VERSION` (currently 11) and a runtime library reports the same number from `pulp_embed_abi_version()`. Descriptor structs carry a `struct_size` so an older caller keeps working against a newer library.

All calls come from the host UI thread. Failures return a `PulpEmbedResult`, with details from `pulp_embed_last_error` and `pulp_embed_last_create_error`. `pulp_embed_destroy` accepts NULL.

## Creating a view

| Entry point | Input | Use it for |
|---|---|---|
| `pulp_embed_create_from_design_json`, `_str` | A DesignIR JSON file or string, as written by `vellum import` | Importing a design from Figma or a similar tool |
| `pulp_embed_create_from_ui_bundle` | A bundle directory (`ui.js` plus `assets/`) from Pulp's `pulp import-design --emit js` | Bundles you already have. Vellum's importer does not write them |
| `pulp_embed_create_offscreen` | Either of the above, without a parent window | Hosts that composite the frames themselves |

Import a design with Vellum's importer. The Vellum 0.2.6 SDK has no `vellum` binary yet. Until the launcher ships, run `python3 -s -E <vellum-sdk>/vellum_cli.py <command>` wherever this file says `vellum <command>`. python3 is required. The Figma importer drops audio widget bindings, so knobs are imported as plain shapes. Bind them by hand in code, as pulp-embed-juce-template does.

```bash
vellum create ui-project --directory ui-project --no-verify
vellum import --project ui-project --source-type figma-plugin scene.pulp.json --as main
```

The DesignIR is written to `ui-project/design/ir/sources/main.designir.json`. Re-run `vellum reimport --project ui-project --source scene.pulp.json` to pick up design changes.

A `ui.js` bundle from Pulp's importer writes absolute asset paths. For a bundle that moves between machines, rewrite them to the relative `assets/<file>` form:

```bash
perl -0pi -e "s{(['\"])(?:/[^'\"]*?/)?assets/([^'\"]+)\1}{\${1}assets/\${2}\${1}}g" bundle/ui.js
```

`fixtures/figma-vst-style/bundle/ui.js` uses the relative form.

## Attaching, sizing, drawing

- `pulp_embed_attach(view, parent)` mounts the view in a parent window (`NSView*`, `HWND` or X11 `Window`).
- `pulp_embed_native_handle` and `pulp_embed_notify_attached` cover the reverse case. The host takes the view's native handle, inserts it into its own hierarchy (JUCE `NSViewComponent`, iPlug2), then calls `pulp_embed_notify_attached`.
- `pulp_embed_resize`, `pulp_embed_tick`, `pulp_embed_repaint`, `pulp_embed_size_hints`, `pulp_embed_active_backend`.
- `pulp_embed_render_png` renders deterministically without a window. `pulp_embed_capture_png` reads the live back buffer.

## Parameters

Controls bind to host parameters by string key: the design's `param_key` when present, otherwise the control's widget id. Enumerate keys with `pulp_embed_param_count`, `_key`, `_widget_id`, `_value` and `_info`, then map each key to a host parameter once.

- UI to host: a drag calls `begin_gesture`, `set_param` and `end_gesture` with normalized values. A toggle does the same in one step.
- Host to UI: `pulp_embed_param_changed(view, key, value)` updates the control without echoing back to `set_param`.
- `pulp_embed_simulate_param_drag` drives a control through its widget handlers, for plumbing tests.

The host callbacks live in `PulpEmbedDesc.host`.

### Step counts and re-keying

A design cannot know how many steps a host parameter has. `pulp_embed_param_steps(view, key)` asks the host through `host_param_steps`. Zero means continuous or unknown. A positive value is a step count.

A control can be re-keyed at run time. `pulp_embed_param_key_generation(view)` changes on every re-key and every bridge rebuild, so compare it to a cached value before re-enumerating keys.

### Control geometry

`pulp_embed_param_hit_point(view, index, &x, &y)` returns the point where a pointer lands on a named control. Use it with `pulp_embed_dispatch_mouse_down`, `_drag` and `_up` to drive a control through the real hit-testing path. It returns `PULP_EMBED_ERR_UNSUPPORTED` when the control has no laid-out geometry. Read the point again after a resize.

## Serving assets from the host

Set `PulpEmbedDesc.host.resolve_resource` to serve images and fonts from memory instead of disk:

```c
const uint8_t* resolve_resource(void* host_ctx, const char* id, size_t* out_len);
```

It is called for each asset the design references before the disk fallback. Return borrowed bytes and their length, or NULL to load `id` from disk. The id is the path as written in the design: the path in `ui.js` for bundles, the manifest `local_path` for DesignIR. The bytes are copied during creation, so the host can free them as soon as the callback returns.

## Offscreen frames

An offscreen view has no window and no display link. `pulp_embed_render_frame_rgba` returns a CPU frame (RGBA8, premultiplied alpha, sRGB, top to bottom, `stride == w * 4`) sized `width*scale` by `height*scale`. Call it once with `out=NULL` to learn `w`, `h` and `stride`, then again with a buffer of at least `stride * h` bytes. It also works on a windowed view. GPU texture sharing is not implemented.

## Idle repaint gate

`pulp_embed_tick` repaints on every call by default. `pulp_embed_set_dirty_gate(view, 1)` makes it repaint only while the view animates or a layout is pending. Parameter pushes, mouse dispatch and reloads repaint on their own, and `pulp_embed_repaint` always paints. Before enabling the gate, make sure meters and scopes redraw from a frame-clock source, or they will stop updating on an idle editor. `tools/frame_gate_test.cpp` covers the predicate.

## Reloading a design

`pulp_embed_reload_bundle(view, bundle_dir)` reloads in place on the UI thread. Pass NULL to reload the current bundle or a new directory to swap bundles. The view handle, parent and host callbacks stay the same, and keys are rebuilt, so enumerate parameters again afterwards. A broken edit keeps the running UI. It applies to the bundle path only.

Setting `PULP_EMBED_HOT_RELOAD=1` in the host's environment makes the embed watch `ui.js` and reload on save. The JUCE and iPlug2 adapters also arm a debounced file watcher when that variable is set. It is off by default. In this mode the bundle loads `ui.js` directly, so use the importer's absolute asset paths rather than the relative form.

## Preflight validation

`pulp-embed-validate` checks a design at the seam a host consumes it. It runs without a window or GPU.

```bash
pulp-embed-validate <bundle-dir | design.ir.json> \
  [--design-w N --design-h N] [--scale F] \
  [--host-keys k1,k2,...] [--out render.png] [--golden ref.png]
```

It checks that the design parses and materializes, that bindable control keys are non-empty and unique, that referenced assets resolve, and that the deterministic render is not blank. `--golden` compares against a reference PNG byte for byte. `--host-keys` reports which controls bind to your parameters and which host keys have no control. Exit codes: 0 pass, 1 a check failed, 2 usage.

## Native views

`include/pulp_view_embed_native.hpp` is a C++ only entry point for mounting a hand-built `vellum::view::View` instead of an imported design. The host must be C++ and built against the same Vellum SDK. `pulp::embed::pulp_embed_create_from_view` takes a factory that returns `std::unique_ptr<vellum::view::View>`. Elements of a `DesignFrameView` that carry a `param_key` bind through the same parameter bridge as imported designs.

## Fixtures and tests

`fixtures/` holds the DesignIR and bundle fixtures used by the tests, and `examples/` holds the macOS smoke host and a Linux X11 smoke host. Tests that create a native window are labeled `gui` in the adapters. CI runs `embed-smoke` and `embed-frame-gate` on macOS arm64. Run `ctest --test-dir build --output-on-failure` after a build to run everything registered for your platform.
