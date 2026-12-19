## Summary

- Port the embed implementation and tests from `pulp::view` to `::vellum::view`.
- Link Vellum UI targets and Pulp format/state only.
- Pin CI to the Pulp 1.300.4 and Vellum 0.2.6 release SDK assets with SHA256SUMS checks.
- Keep Windows and Linux jobs explicit about the missing Vellum SDK assets.

## Validation

Configured with both published SDK prefixes:

```sh
~/bin/leased-build -- cmake -S . -B build-vellum -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH='/Volumes/Atelier/Code/vellum-sdk-0.2.6-darwin-arm64/sdk;/Volumes/Atelier/Code/pulp-sdk-1.300.4-darwin-arm64/pulp-sdk'
```

The build passed. Full ctest passed with 5/5 tests, including `embed-smoke` and
`embed-frame-gate`, in 6.00 seconds with `PULP_EMBED_CI_NO_GPU=1`.

The smoke test accepts the CPU readback behavior supplied by Vellum 0.2.6 and
uses measured CPU render tolerances for comparisons across separate sessions.
