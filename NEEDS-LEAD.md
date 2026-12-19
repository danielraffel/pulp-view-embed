# Host finisher handoff

## Validation

The port was configured and built against Vellum 0.2.6 and Pulp 1.300.4.
The Pulp SDK archive matched SHA256SUMS at
`4f92b3f87dbb419e269274f7014ada2b63ffa84ab43ff8a57e1570432f6c90bc`.
The Vellum SDK archive matched SHA256SUMS at
`a31cd335d70a03c1235a648e79d64263a7e5cf0708ef2389df64bd03cac66aee`.

Commands run:

```sh
~/bin/leased-build -- cmake -S . -B build-vellum -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH='/Volumes/Atelier/Code/vellum-sdk-0.2.6-darwin-arm64/sdk;/Volumes/Atelier/Code/pulp-sdk-1.300.4-darwin-arm64/pulp-sdk'
~/bin/leased-build -- cmake --build build-vellum
PULP_EMBED_CI_NO_GPU=1 ctest --test-dir build-vellum --output-on-failure
```

All five tests passed. `embed-smoke`, `embed-validate-faithful`,
`embed-frame-gate`, `embed-param-key`, and `embed-hit-point` passed in 6.00
seconds. The smoke test runs without a GPU and does not launch a browser.

The smoke test accepts either an unsupported CPU back-buffer or a valid PNG
when the Vellum host provides CPU readback. Its cross-session CPU render checks
use bounds measured with the published Vellum SDK.

## Host browser check

No browser was launched in the lane. Run the following on a real host if the
host integration includes a browser-backed view:

```sh
PULP_EMBED_CI_NO_GPU=1 ~/bin/leased-build -- cmake --build build-vellum --target pulp-embed-smoke-mac && PULP_EMBED_CI_NO_GPU=1 ctest --test-dir build-vellum -R 'embed-smoke' --output-on-failure
```

## Required host gate

This checkout has no `tools/scripts/gates.sh`. The repository gate available in
this lane is the full ctest command above. Run the host pre-push checks required
by the repository before publication.

## Lane lessons applied

- Fail closed. CI verifies each release archive against its release SHA256SUMS.
- Use real response and release shapes. CI pins the published asset names and
  checks the matching manifest entries.
- Keep every PR reviewable. The change is limited to CI and the smoke test.
- Commit before report. `lane-result.json` records the final committed head.
- Every fix has a test. Reverting the CPU capture handling or the Vellum CPU
  tolerances makes `embed-smoke` fail again.
