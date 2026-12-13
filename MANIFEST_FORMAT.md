# 材质资源包声明 / Material pack manifest

文档版本 3，适用于材质操控面板 0.1.21 及以上版本，示例使用 schema 2。任何资源包作者都可免费使用这种声明格式，无需署名或申请授权。

在资源包内创建 `assets/<作者命名空间>/summoner_materials/manifest.json`。例如 `assets/example/summoner_materials/manifest.json`。清单、目标、变体、遮罩都应来自同一个生效资源包。推荐使用 schema 2。schema 1 支持格式、矿石标记和离散绑定。区域、光学与连续几何使用 schema 2。

## 材质与遮罩

`materials[].texture` 填基础贴图的精灵 ID，省略 `textures/` 与 `.png`。`*_mask` 填包含 `textures/` 和扩展名的资源 ID。下面的清单可以单独使用。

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

矿石标记把有效发光通道归入矿物发光。木与石区域用于对应的光滑度，蜡质区域用于蜡质背光透光。每类可用 `true` 标记整张贴图，或指定一张遮罩；同类标志为 `false` 时可与遮罩并存，另两类遮罩键为 `stone_mask`、`wax_mask`。遮罩 PNG 与对应的 `_s.png` 同宽同高。权重为红通道乘 Alpha，两者都归一到 0–1。不透明白色为全量，黑色或全透明为零，灰色可表达过渡。光学种类可取 `glass`、`ice`、`gel`、`gem`、`liquid`，实际可调参数还取决于对象、通道及当前渲染支持。

第三方包可以给有半透明像素的原色贴图声明 `transmission: true`。`glass`、`ice`、`gel` 和 `liquid` 接入「透光表现」，`gem` 接入「宝石透光感」。降低透光表现会增大半透明像素的 Alpha。一个材质能否产生折射或磨砂效果，还取决于实际模型、渲染层、光影及对应选项。单写 `kind` 不会把原本不透明的模型变为半透明渲染。

## 表面方式

将以下字段加入同一份 schema 2 清单。在包内提供目标及四个引用文件。目标是玩家实际使用的模型资源，变体可复用为关闭时的资源。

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

这三个档位对应真实几何、法线和 POM。各变体须引用相应模型或贴图，视差还需要光影读取高度。一般离散绑定以距离最近的档位为准，必须包含该参数的默认值，档位范围是 0–2。

## 连续几何

下例为 3D 强度添加一条轴。目标文件本身是 100% 基准，两个端点分别是 0% 和 200%。将此字段加入清单，并在包里提供全部文件。一个目标仅能声明一次。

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

像素层次的参数名为 `pixel_detail`，使用同样的 zero、two 端点。目标支持含显式 `elements` 且不含 `loader` 的 JSON 模型，或由三角面、四边面组成的 OBJ。插值样本须与目标的模型结构、顶点顺序、UV 及材质数据匹配。可同时声明两条轴，需要网格插值时，再在此 geometry 对象内增加 `response`。下列 3×3 网格中，第一条轴按行排列，第二条按列排列。`(1,1)` 样本的坐标须与目标一致；固定一轴为 1 时，另一轴在 0、2 处的样本坐标须与其 `zero`、`two` 端点一致。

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

每轴 3–65 个严格递增的节点，须包含 0、1、2。总样本数等于两轴长度之积，最多 257，且样本数乘以基准坐标分量数不得超过 32,000,000。使用网格前，先在 controls 中完整声明两条轴。

## English

Document revision 3 covers Material Panel 0.1.21 and later, and uses schema 2. Any resource pack author may use this declaration format free of charge, without attribution or permission.

Place the manifest at `assets/<namespace>/summoner_materials/manifest.json`. Use schema 2 for masks, optics and continuous geometry. The first example is a complete manifest. Add the binding and geometry fields as needed. Assign the last example as the value of `geometry[].response` after declaring both controls. Supply every referenced file in the same pack.

Material texture IDs are sprite names. Masks and model references are full resource IDs including the file extension. Wood and stone control the smoothness of their regions. Wax controls backlighting. Ore selects the ore-emission control. For each region, use a whole-texture flag set to `true` or a mask. A `false` flag may accompany a mask. A mask has the dimensions of the specular map. Red multiplied by alpha gives its effective weight. Optical behavior also depends on the current renderer.

With `transmission: true` on a third-party base texture with translucent pixels, `glass`, `ice`, `gel` and `liquid` use Transmission. The `gem` kind uses Gem transmission. Lowering the value increases the alpha of partially transparent pixels. Refraction and frosting also depend on the model, render layer and active shader settings. A kind declaration alone does not change an opaque model's render layer.

For authored surface modes, provide the geometry, normal and parallax variants at 0, 1 and 2. For continuous geometry, the target is the default shape and each axis supplies the zero and double-strength endpoints. The optional bilinear grid lists samples in row-major order across the declared axes. JSON targets require explicit `elements` and no `loader`. OBJ targets use triangles or quads. Interpolation samples must match the target’s structure, vertex order, UVs and material data. The grid at (1,1) must match the target coordinates. With either axis at 1, the other axis’s 0 and 2 samples must match its declared endpoints. The sample count multiplied by the base coordinate count must not exceed 32,000,000. Parallax requires a height map and compatible shader settings.

## 验证与常见错误 / Validation and troubleshooting

- 精灵 ID `minecraft:block/oak_planks` 对应 `assets/minecraft/textures/block/oak_planks.png`。资源 ID 写作 `命名空间:路径`，使用小写英文字母、数字和 `_ . -`，路径还可用 `/`。不接受 `..`。
- 在材质格式页核对包名、格式和生效资源数。资源数均为零的包合并显示，沿用旧版本手动格式时该行显示沿用提示。进入世界后，可在「材质效果操控面板」点击参数旁的 `i`，再点「详情」查看高亮。包内声明已识别为 LabPBR 1.3 时自动启用；否则可手动指定并应用。清单的 `format` 可省略，非空时须写作 `labpbr/1.3`。界面的格式识别独立于清单校验，标签显示 LabPBR 1.3 时仍须验证控项。查看光影与控项的支持状态，再点击「应用修改」观察实际表面。
- 同一精灵只写一条 material 记录，同种区域不可同时使用 `true` 和遮罩。重复精灵、重复目标（含跨 `bindings` 和 `geometry`）、无效资源 ID 或非法档位会使整份清单失效。加载离散绑定时先检查 `off` 和所有变体：缺失或被其他包覆盖会使整份清单失效。随后检查目标：缺失会使整份清单失效，被其他包覆盖则只跳过该绑定；同包目标与默认变体字节不同时，整份清单失效。遮罩缺失、被覆盖或尺寸不符，只跳过该高光图的区域绑定。连续几何的目标、端点、`off` 或网格样本缺失或被覆盖，只跳过该几何目标。当前诊断页显示包与光影状态，不逐条展示这些解析警告。
- 未显式列出时，任意命名空间中名称以 `_ore` 结尾或以 `ancient_debris` 开头的精灵可自动归入矿物发光，只有需要改变默认分类时才需写入矿石标记。若在 materials 中显式列出某张矿石贴图，也请写 `"ore": true`。
- 在解析为 LabPBR 1.3 的包中，木质和石质光滑度调整 `_s.png` 的 R 通道。G ≥ 230 的金属像素优先使用金属调节。蜡质背光透光调整 B 通道中的次表面散射区间（65–255）。缺少对应的高光图就没有上述通道可调整，单独提供遮罩不会生成高光图。
- 请在实际方块或物品模型里引用示例目标。例如让方块状态引用 `example:block/relief`。只有游戏实际使用的模型才能在游戏中展示变体或插值结果。默认表面方式为 0，因此示例中的 `oak_planks.json` 应与 `planks_3d.json` 逐字节相同。
- 通用 JSON/OBJ 插值可用于第三方命名空间。模组不会为第三方模型自动生成共面修补、邻面剔除修正或玻璃接缝，请作者自行检查相邻模型的面、接缝和剔除。

### English

- The sprite ID `minecraft:block/oak_planks` resolves to `assets/minecraft/textures/block/oak_planks.png`. Write IDs as `namespace:path`, using lowercase ASCII letters, digits and `_ . -`. A path may also contain `/`. The parser rejects `..`.
- Check the pack, format and effective resource counts under Material formats, where packs with zero counts are grouped and an inherited manual format is shown in place of counts. In a world, use `i` beside a parameter under Material effects controls, then select Details to see the highlight. A recognized LabPBR 1.3 declaration enables parsing automatically. Otherwise, the format can be set manually and applied. The manifest’s `format` may be omitted. Its only accepted nonempty value is `labpbr/1.3`. Format detection can succeed independently of the rest of the manifest. Verify shader support, apply the change and inspect the rendered surface.
- Use one material record per sprite and avoid combining `true` with a mask for the same region. Duplicate sprites, repeated targets (including across `bindings` and `geometry`), invalid IDs or invalid steps invalidate the manifest. The loader first checks `off` and all discrete variants. A missing or overridden reference invalidates the manifest. It then checks the target: a missing target invalidates the manifest, an overridden target skips only that binding, and a same-pack target must match the default variant byte for byte. A missing, overridden or wrongly sized mask skips the region binding for that specular map. A missing or overridden continuous target, endpoint, `off` or grid sample skips only that geometry target. Compatibility diagnostics reports pack and shader status and does not list individual parser warnings.
- An unlisted sprite in any namespace is classified as ore if its final path component ends in `_ore` or starts with `ancient_debris`. If you explicitly include such a sprite in the materials array, set `"ore": true` to retain that classification.
- In LabPBR 1.3, wood and stone smoothness change R in `_s.png`. Metal pixels (G ≥ 230) use the metal control first. Wax backlighting changes the subsurface-scattering region in B (65–255). A mask alone cannot create a missing specular map.
- Reference the target model from a blockstate or item model. For instance, a blockstate can reference `example:block/relief`. The default surface mode is 0, so the example's `oak_planks.json` must be byte-identical to `planks_3d.json`.
- Third-party namespaces support standard JSON/OBJ interpolation. The mod does not generate coplanar repairs, neighbour-culling fixes or glass seams for third-party models; check faces, seams and culling between adjacent models yourself.
