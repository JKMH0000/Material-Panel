# 材质操控面板 / Material Panel

[中文](#中文) · [English](#english)

---

## 中文

材质操控面板是一个客户端模组，可以在游戏里直接调节 PBR 材质包的效果，包括矿物发光、金属与表面质感、木头和石头的光滑度、法线凹凸、视差深度等。所有改动只作用于游戏内的显示，不会修改你的资源包文件和光影文件。

### 下载

到 [Releases](https://github.com/JKMH0000/Material-Panel/releases/latest) 下载最新版本，**只需要下载 `.jar` 文件**。页面底部的 Source code 是 GitHub 自动附带的源码包，玩家不需要下载。

本模组也发布在 [CurseForge](https://www.curseforge.com/minecraft/mc-mods/material-panel)。CurseForge 版不含 Photon 补丁，其余功能与 GitHub 版相同。两个版本只装其中一个。

### 运行环境

必需：

- Minecraft Java 版 1.21.1
- NeoForge（测试版本 21.1.250）
- Java 21
- 不支持 Fabric

要看到大部分效果，还需要：

- Iris + Sodium（测试版本 Iris 1.8.8、Sodium 0.6.13）
- 一款支持 LabPBR 的光影
- 一个 LabPBR 格式的 PBR 材质包

可选：

- Continuity（连接纹理，测试版本 3.0.0）

### 安装与打开

1. 把下载的 `material-panel-<版本号>.jar` 放进游戏目录的 `mods` 文件夹。更新时先删掉旧版本。
2. 进入游戏后按 **H** 打开面板，也可以在模组列表里点本模组的「配置」。按键可以在游戏的「控制」设置里修改。

### 第一次使用第三方材质包

大部分第三方 PBR 包没有在包内声明格式，面板会把它们显示为灰色、不可调节。请先打开「材质格式」页，为这个材质包手动指定「LabPBR 1.3」，再点「应用修改」。如果材质包的实际格式与指定的不一致，调节效果可能出现偏差。

### 已适配的光影（测试时使用的版本）

- iterationRP（ITRP）Alpha 0.8.31
- Photon v1.4
- Complementary Unbound r5.9.3
- BSL v10.1.8
- Solas V3.9

适配是按光影版本逐个核对的，其他版本未经测试，部分选项可能无效或显示为灰色。其他读取法线或高光贴图的光影，也可以调节对应贴图；带 ◇ 标记的选项，效果会随光影设置而变化。

折射、磨砂、金属反光强度、真实二倍发光等功能，只在核实过的对应光影中生效（例如金属反光强度和真实二倍发光，目前只支持 ITRP Alpha 0.8.31），在不支持的光影下会显示为灰色。

### 常用功能

- **应用修改**：调节后要点「应用修改」才会在世界中生效。按钮上会提示本次改动的加载方式：快速加载 / 部分重载 / 全局重载。
- **蓝点与撤销**：未应用的改动会以蓝点标出，最多可以撤销最近 12 步操作。
- **影响范围**：点击滑块旁的 ⓘ 按钮，可以查看受这一项影响的方块，高亮的部位就是实际改动的地方。
- **面板调整（右上角开关）**：关闭并应用后，本面板的所有调整暂停生效，资源包按原样显示，方便对比。
- **兼容性诊断**（「材质格式」页右上角）：查看当前的模组、资源包和光影状态。

### 光影源码补丁

诊断页里的「光影源码补丁」默认开启。它在加载光影时自动修正，不会修改光影文件本身，一般保持开启即可。

- ITRP Alpha 0.8.31：修复多块透明方块叠在一起时只显示最前面一层颜色的问题；让 200% 发光达到真实的两倍亮度；让「金属反光强度」滑块生效。
- Photon 1.4（仅 GitHub 版）：让「折射强度」滑块和「玻璃表面」选项生效。

使用其他光影时，这个开关没有影响。

### 第三方材质包的限制

第三方材质包的木质/石质光滑度，作用于木板、原木、石头这类单一材质的贴图。复合方块里专门绘制的混合贴图（如木桶侧面、工作台顶面），以及 3D 强度、表面方式，需要材质包作者按本模组的格式提供数据后才能调节。

**资源包作者**请参阅 [资源包声明格式](MANIFEST_FORMAT.md)。该格式可以免费使用，无需署名或申请授权。

### 性能提示

使用 Sodium 搭配高面数的材质包（例如开启了真实几何的方块）时，显存占用可能偏高，显存较小的显卡可能出现卡顿。遇到这种情况，可以降低渲染距离，或者在面板里把表面方式从真实几何改为法线。

### 反馈问题

遇到问题时，请打开「兼容性诊断」页，点右上角「复制诊断信息」，把复制的内容连同问题描述一起提交到 [Issues](https://github.com/JKMH0000/Material-Panel/issues)，或者发到 B 站视频评论区、私信。

### 致谢与许可

本模组中针对 Photon 的补丁部分基于 Photon Shaders（Copyright © 2021-2025 Benjamin Stott "SixthSurge"），依照 Photon Shaders License Agreement 使用，许可证全文见 jar 内的 `META-INF/licenses/Photon-LICENSE.txt`。

本模组不包含任何光影或材质包，请自行从作者处获取（ITRP 需在其作者的爱发电页面获取）。

本模组免费发布，禁止收费分发或未经允许二次上传。

---

## English

Material Panel is a client-side mod for adjusting the effects of PBR resource packs directly in game: ore emission, metal and surface feel, wood and stone smoothness, normal bumpiness, parallax depth and more. Changes only affect what is rendered in game. Your resource pack files and shader pack files are never modified.

### Download

Get the latest version from [Releases](https://github.com/JKMH0000/Material-Panel/releases/latest). **You only need the `.jar` file.** The Source code archives at the bottom are added automatically by GitHub and are not needed to play.

The mod is also on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/material-panel). The CurseForge build omits the Photon patch and is otherwise identical. Install only one of the two builds.

### Requirements

Required:

- Minecraft Java Edition 1.21.1
- NeoForge (tested with 21.1.250)
- Java 21
- Fabric is not supported

To see most effects, you also need:

- Iris + Sodium (tested with Iris 1.8.8 and Sodium 0.6.13)
- A shader pack that supports LabPBR
- A PBR resource pack in LabPBR format

Optional:

- Continuity (connected textures, tested with 3.0.0)

### Installing and opening

1. Put the downloaded `material-panel-<version>.jar` in the `mods` folder of your game directory. Remove the old version when updating.
2. In game, press **H** to open the panel, or click Config for this mod in the mod list. You can change the key in the game's Controls settings.

### Using a third-party resource pack for the first time

Most third-party PBR packs do not declare their format inside the pack, so the panel shows them greyed out and they cannot be adjusted. Open the Material formats page, set the pack's format to LabPBR 1.3 manually, then click Apply changes. If the pack's actual format differs from the one you set, the adjustments may not look right.

### Supported shader packs (versions used in testing)

- iterationRP (ITRP) Alpha 0.8.31
- Photon v1.4
- Complementary Unbound r5.9.3
- BSL v10.1.8
- Solas V3.9

Support was checked shader by shader and version by version. Other versions are untested; some options may not work or may be greyed out. Other shader packs that read normal or specular maps can still use the matching adjustments. Options marked with ◇ look different depending on your shader settings.

Refraction, frosting, metal reflection intensity, true 2x emission and similar features only work in the shader packs where they have been verified (for example, metal reflection intensity and true 2x emission currently only support ITRP Alpha 0.8.31). With other shader packs, these options are greyed out.

### Common features

- **Apply changes**: after adjusting, click Apply changes to see the result in the world. The button shows how this change will be loaded: fast load / partial reload / full reload.
- **Blue dots and undo**: unapplied changes are marked with a blue dot. You can undo up to the last 12 steps.
- **Affected areas**: click the ⓘ button next to a slider to see which blocks it affects. The highlighted parts are what actually changes.
- **Panel adjustments** (switch at the top right): turn it off and apply to pause all of the panel's adjustments, so the resource pack shows as it originally is. Useful for comparison.
- **Compatibility diagnostics** (top right of the Material formats page): shows the current state of your mods, resource packs and shader pack.

### Shader source patches

Shader source patches on the diagnostics page are on by default. They adjust the shader code automatically when the shader pack loads and never modify the shader files themselves. Keeping them on is recommended.

- ITRP Alpha 0.8.31: fixes stacked translucent blocks showing only the colour of the front layer; makes 200% emission truly twice as bright; makes the Metal reflection intensity slider work.
- Photon 1.4 (GitHub build only): makes the Refraction slider and the Glass finish option work.

With other shader packs, this switch has no effect.

### Limits with third-party resource packs

For third-party packs, wood/stone smoothness applies to single-material textures such as planks, logs and stone. Mixed textures drawn specifically for composite blocks (such as barrel sides or the crafting table top), as well as Geometry depth and surface methods, can only be adjusted after the pack author provides data in this mod's format.

**Resource pack authors**: see the [Resource Pack Declaration Format](MANIFEST_FORMAT.md). The format is free to use, with no attribution or permission required.

### Performance note

With Sodium and high-polygon resource packs (for example, blocks using real geometry), video memory usage can run high, and GPUs with little video memory may stutter. If this happens, lower your render distance, or switch the surface method from real geometry to normal maps in the panel.

### Reporting problems

If you run into a problem, open the Compatibility diagnostics page, click Copy diagnostics at the top right, and send the copied text with a description of the problem as an [issue](https://github.com/JKMH0000/Material-Panel/issues), in the Bilibili video comments, or by private message.

### Credits and license

The Photon-specific patch in this mod is based on Photon Shaders (Copyright © 2021-2025 Benjamin Stott "SixthSurge") and is used under the Photon Shaders License Agreement. The full license text is in `META-INF/licenses/Photon-LICENSE.txt` inside the jar.

This mod does not include any shader packs or resource packs. Please get them from their authors (ITRP is available from its author's Afdian page).

This mod is free. Selling it, or re-uploading it without permission, is not allowed.
