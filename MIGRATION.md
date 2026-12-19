# Adapter migration

The embed C ABI is unchanged. The C++ native-view factory now returns
`std::unique_ptr<vellum::view::View>` from
`include/pulp_view_embed_native.hpp`.

## JUCE

Build the adapter with the published Vellum SDK and the Pulp SDK that provides
format and state. Add both prefixes to `CMAKE_PREFIX_PATH`. Include the Vellum
view headers for native editor classes. Do not link `Pulp::view`, `Pulp::canvas`,
or `Pulp::render`.

Replace native factories returning `std::unique_ptr<pulp::view::View>` with
`std::unique_ptr<vellum::view::View>`, and include `<vellum/view/...>` instead
of `<pulp/view/...>`. Import designs with `vellum import` instead of
`pulp import-design`. The Vellum 0.2.6 SDK has no `vellum` binary yet. Until the launcher ships, run `python3 -s -E <vellum-sdk>/vellum_cli.py <command>` wherever this file says `vellum <command>`. python3 is required. The Figma importer drops audio widget bindings, so knobs are imported as plain shapes. Bind them by hand in code, as pulp-embed-juce-template does. The parent handle passed to the C ABI remains the
platform handle supplied by JUCE.

## iPlug2

Use the same two SDK prefixes and the same native factory return type. Keep the
platform parent handle behind the existing C ABI. No adapter-specific UI target
is required.

The macOS arm64 workflow is the only published SDK combination currently
covered by CI. Windows x64 and Linux x64 stop with an explicit unpublished-SDK
message.
