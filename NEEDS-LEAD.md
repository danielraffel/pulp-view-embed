# Host finisher handoff

## Commit

`dd20532e94f5fd507e29ff40dca608a9118138ff`

## Status

The Vellum source port is committed locally. The library target compiles with the
Vellum 0.2.6 SDK and the supplied Pulp SDK headers. The supplied Pulp binary
SDK is legacy-view. It cannot link this Vellum port because it lacks the
`PULP_FORMAT_LEGACY_VIEW=0` format-core ABI and the Vellum editor bridge objects.

Exact failing command

```sh
~/bin/leased-build -- cmake --build build-vellum -j 6
```

The failing link symbols are

```text
pulp::format::Processor::reserved_legacy_view_create_view_()
pulp::vellum::ViewEditorFactory::create(...)
pulp::vellum::ViewEditorFactory::ViewEditorFactory(...)
pulp::vellum::ViewEditorFactory::~ViewEditorFactory()
pulp::vellum::make_settings_view(...)
pulp_format_core_was_built_with_PULP_FORMAT_LEGACY_VIEW_0
```

The ctest command was

```sh
ctest --test-dir build-vellum -R 'embed-frame-gate|embed-smoke' --output-on-failure
```

`embed-frame-gate` passed. `embed-smoke` was not run because its executable was
not produced after the link failure.

## Host browser check

No browser was launched in the lane. Run this on a real host after installing a
Vellum-backed Pulp format/state SDK

```sh
cmake --build build --target pulp-embed-smoke-mac && ctest --test-dir build -R embed-smoke --output-on-failure
```

## Required host gate

```sh
tools/scripts/gates.sh origin/main
```

Use a Pulp SDK whose `Pulp::format` was built with
`PULP_FORMAT_LEGACY_VIEW=0`, then configure with both SDK prefixes

```sh
~/bin/leased-build -- cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH='/path/to/vellum-sdk;/path/to/pulp-sdk'
~/bin/leased-build -- cmake --build build
ctest --test-dir build -R 'embed-smoke|embed-frame-gate' --output-on-failure
```

## Lane lessons applied

- Fail closed. The legacy SDK link failure is recorded as a blocker.
- Keep every PR reviewable. The diff is limited to source, build, CI, and migration docs.
- Commit before report. `lane-result.json` records the committed head.
- Every fix has a test. The Vellum namespace change is exercised by the direct
  library compile and the Vellum frame-gate test. The revert check is the
  baseline namespace grep, which fails to find Vellum headers if the port is
  removed.
