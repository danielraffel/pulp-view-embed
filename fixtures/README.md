# Fixtures

DesignIR fixtures consumed by the embed smoke tests.

## `synthetic/`
A tiny hand-authored `design.ir.json`, one frame, one rounded rectangle, one
text node, no assets. Isolates the embed lifecycle (parse → materialize → attach
→ render) from importer/asset variability. Used by M1.1–M1.3.

## `figma-vst-style/`
The real "VST Style" plugin frame (1000×600) from the test Figma file
`KCKIyZoWXjde6qVNCm4qPa`, node `3:42`. Used by M1.4 (real-design render) and
M1.8 (parameter bridge).

Parameter-bridge note: this design carries **no** `pulpParamKey` binding
metadata and **no** meter widgets, it's a visual export of 15 knobs. The embed
therefore derives one parameter per bindable control, keyed by the control's
widget id (e.g. `Knob_Small47`). M1.8 enumerates those 15 params and exercises
the bidirectional flow against them. When a design DOES carry `pulpParamKey`
metadata (or meter bindings), those keys take over as the param identity and
meters route through the AudioBridge, but that path is unexercised by this
fixture.

Regenerate. The Vellum 0.2.6 SDK has no `vellum` binary yet. Until the launcher ships, run `python3 -s -E <vellum-sdk>/vellum_cli.py <command>` wherever this file says `vellum <command>`. python3 is required.

```bash
# 1. Export the frame to a figma-plugin-export-v1 envelope (needs a Figma PAT
#    with file_content:read in $FIGMA_TOKEN or ~/.config/pulp/figma-token).
python3 <pulp>/tools/import-design/figma_rest_export.py \
  --url 'https://www.figma.com/design/KCKIyZoWXjde6qVNCm4qPa/Untitled?node-id=3-42' \
  --out figma-vst-style/scene.pulp.json

# 2. Convert the envelope to DesignIR JSON with Vellum's importer.
vellum create ui-project --directory ui-project --no-verify
vellum import --project ui-project --source-type figma-plugin \
  figma-vst-style/scene.pulp.json --as main
cp ui-project/design/ir/sources/main.designir.json figma-vst-style/design.ir.json
```

The checked-in `design.ir.json` files were written by Pulp's earlier importer. The reader accepts both that layout and the canonical one Vellum writes.

Notes:
- `node-id=3-42` in the URL is Figma node `3:42`; the frame is named "VST Style".
- `scene.pulp.json` + `assets/` are the raw export; `design.ir.json` is the
  embed SDK's actual input.
