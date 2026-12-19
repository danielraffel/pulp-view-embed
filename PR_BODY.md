## Summary

- Port the embed implementation and tests from `pulp::view` to `::vellum::view`.
- Link Vellum UI targets and Pulp format/state only.
- Add platform support documentation, adapter migration notes, and CI SDK gates.

## Validation

- `pulp_view_embed` static library compiles with the supplied SDK prefixes.
- `embed-frame-gate` passes.
- Full executable links require a Pulp format/state SDK built with `PULP_FORMAT_LEGACY_VIEW=0`. See `NEEDS-LEAD.md`.
