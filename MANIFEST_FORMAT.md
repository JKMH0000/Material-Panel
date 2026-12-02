# Material Panel — Resource Pack Manifest Format

Document revision 3 · Material Panel 0.1.21 · schema 2

Any resource pack author may use this declaration format free of charge, without attribution or permission.

## Where the manifest goes

Place the manifest at `assets/<namespace>/summoner_materials/manifest.json`, for example `assets/example/summoner_materials/manifest.json`. Use schema 2 for masks, optics and continuous geometry. Schema 1 supports only the format, ore flags and discrete bindings. Supply every referenced file in the same pack.

## 1. Materials and masks

The following manifest is complete and can be used on its own.

```json
{
  "schema": 2,
  "format": "labpbr/1.3",
  "materials": [
    {"texture": "minecraft:block/diamond_ore", "ore": true},
    {"texture": "minecraft:block/oak_planks", "wood": true},
    {"texture": "minecraft:block/stone", "stone": true},
    {"texture": "minecraft:block/honeycomb_block", "wax": true},
    {"texture": "minecraft:block/barrel_side", "wood_mask": "example:textures/masks/barrel_wood.png"},
    {"texture": "minecraft:block/glass", "optics": {"kind": "glass", "transmission": true}}
  ]
}
```

Material texture IDs are sprite names. Masks and model references are full resource IDs including the file extension. Wood and stone control the smoothness of their regions. Wax controls backlighting. Ore selects the ore-emission control. For each region, use a whole-texture flag set to `true` or a mask (`wood_mask`, `stone_mask`, `wax_mask`). A `false` flag may accompany a mask. A mask has the dimensions of the specular map. Red multiplied by alpha gives its effective weight. Optical kinds are `glass`, `ice`, `gel`, `gem` and `liquid`. Optical behavior also depends on the current renderer.

With `transmission: true` on a third-party base texture with translucent pixels, `glass`, `ice`, `gel` and `liquid` use Transmission. The `gem` kind uses Gem transmission. Lowering the value increases the alpha of partially transparent pixels. Refraction and frosting also depend on the model, render layer and active shader settings. A kind declaration alone does not change an opaque model's render layer.

## 2. Surface method (discrete binding)

Add these fields to the same schema 2 manifest. Supply the target and all four referenced files in the pack.

```json
{
  "bindings": [{
    "target": "minecraft:models/block/oak_planks.json",
    "feature": "geometry",
    "parameter": "surface_method",
    "off": "example:models/block/planks_flat.json",
    "variants": [
      {"at": 0, "resource": "example:models/block/planks_3d.json"},
      {"at": 1, "resource": "example:models/block/planks_normal.json"},
      {"at": 2, "resource": "example:models/block/planks_pom.json"}
    ]
  }]
}
```

For authored surface modes, provide the geometry, normal and parallax variants at 0, 1 and 2. A discrete binding uses the nearest step, must include the parameter's default value, and accepts steps from 0 to 2. Parallax requires a height map and compatible shader settings.

## 3. Continuous geometry (3D strength)

This example adds one axis for 3D strength. The target is the default shape (100%). The `zero` and `two` endpoints are 0% and 200%. Add the field to the manifest and supply every file in the pack. Each target may be declared only once.

```json
{
  "geometry": [{
    "target": "example:models/block/relief.json",
    "off": "example:models/block/flat.json",
    "controls": [{
      "parameter": "geometry_depth",
      "zero": "example:models/block/depth0.json",
      "two": "example:models/block/depth2.json"
    }]
  }]
}
```

The pixel-detail parameter is `pixel_detail` and uses the same `zero` and `two` endpoints. JSON targets require explicit `elements` and no `loader`. OBJ targets use triangles or quads. Interpolation samples must match the target's structure, vertex order, UVs and material data.

## 4. Two-axis grid (optional)

To interpolate across two declared axes, assign the following object as the value of `geometry[].response`, after declaring both controls.

```json
{
  "type": "bilinear_grid",
  "axes": [
    {"parameter": "geometry_depth", "knots": [0, 1, 2]},
    {"parameter": "pixel_detail", "knots": [0, 1, 2]}
  ],
  "samples": [
    "example:models/grid/d0p0.json", "example:models/grid/d0p1.json", "example:models/grid/d0p2.json",
    "example:models/grid/d1p0.json", "example:models/grid/d1p1.json", "example:models/grid/d1p2.json",
    "example:models/grid/d2p0.json", "example:models/grid/d2p1.json", "example:models/grid/d2p2.json"
  ]
}
```

The samples are listed in row-major order across the declared axes. The grid at (1,1) must match the target coordinates. With either axis at 1, the other axis's 0 and 2 samples must match its declared endpoints. Each axis has 3–65 strictly increasing knots and must include 0, 1 and 2. The total sample count is the product of the axis lengths, at most 257. The sample count multiplied by the base coordinate count must not exceed 32,000,000.

## Validation and troubleshooting

- The sprite ID `minecraft:block/oak_planks` resolves to `assets/minecraft/textures/block/oak_planks.png`. Write IDs as `namespace:path`, using lowercase ASCII letters, digits and `_ . -`. A path may also contain `/`. The parser rejects `..`.
- Check the pack, format and effective resource counts under Material formats, where packs with zero counts are grouped and an inherited manual format is shown in place of counts. In a world, use `i` beside a parameter under Material effects controls, then select Details to see the highlight. A recognized LabPBR 1.3 declaration enables parsing automatically. Otherwise, the format can be set manually and applied. The manifest's `format` may be omitted. Its only accepted nonempty value is `labpbr/1.3`. Format detection can succeed independently of the rest of the manifest. Verify shader support, apply the change and inspect the rendered surface.
- Use one material record per sprite and avoid combining `true` with a mask for the same region. Duplicate sprites, repeated targets (including across `bindings` and `geometry`), invalid IDs or invalid steps invalidate the manifest. The loader first checks `off` and all discrete variants. A missing or overridden reference invalidates the manifest. It then checks the target: a missing target invalidates the manifest, an overridden target skips only that binding, and a same-pack target must match the default variant byte for byte. A missing, overridden or wrongly sized mask skips the region binding for that specular map. A missing or overridden continuous target, endpoint, `off` or grid sample skips only that geometry target. Compatibility diagnostics reports pack and shader status and does not list individual parser warnings.
- An unlisted sprite in any namespace is classified as ore if its final path component ends in `_ore` or starts with `ancient_debris`. If you explicitly include such a sprite in the materials array, set `"ore": true` to retain that classification.
- In LabPBR 1.3, wood and stone smoothness change R in `_s.png`. Metal pixels (G ≥ 230) use the metal control first. Wax backlighting changes the subsurface-scattering region in B (65–255). A mask alone cannot create a missing specular map.
- Reference the target model from a blockstate or item model. For instance, a blockstate can reference `example:block/relief`. The default surface mode is 0, so the example's `oak_planks.json` must be byte-identical to `planks_3d.json`.
- Third-party namespaces support standard JSON/OBJ interpolation. The mod does not generate coplanar repairs, neighbour-culling fixes or glass seams for third-party models; check faces, seams and culling between adjacent models yourself.
