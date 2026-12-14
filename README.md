# 星梦城堡 · 生日快乐 3D 主题乐园

**Midnight Castle · Birthday 3D Theme Park**

[中文说明](#chinese) | [English](#english)

> 本文档仅介绍 `index.html`，不涉及仓库中的其他文件。  
> This README covers `index.html` only and does not describe any other files in the repository.

---

<a id="chinese"></a>

## 中文说明

### 项目简介

`index.html` 是一个**单文件、可交互的 Three.js 3D 生日主题乐园**。页面以夜晚的城堡广场为中心，包含五层白色蛋糕塔、城堡群、山林、同心圆水池、红毯灯柱、舞台、摩天轮、旋转木马、过山车、星空塔、永久绽放的烟花、上升气球、聚光灯束与合成生日歌。

所有模型、几何体、材质、颜色、贴图、文字、粒子和音乐均由代码生成，不加载外部模型、图片、字体或音频文件。唯二的外部内容是：

- 通过 importmap 从 jsDelivr CDN 加载的 Three.js r170 模块；
- 无（不依赖其他第三方资源包）。

### 场景与视觉亮点

- **中央蛋糕塔**：五层白色奶油蛋糕，带金色灯带、蓝金腰线、尖拱窗、奶油珠边、金色菱形宝石、五支摇曳蜡烛与顶部立体五角星。
- **蛋糕塔魔法层**：三组倾斜星轨光环、金色宝石、沿蛋糕轮廓盘旋上升的螺旋星屑、柔和光晕，以及环绕蛋糕岛的 10 道发光喷泉。
- **圆形水池与广场**：同心圆三级地台、蓝色呼吸灯带、环形步道、白色池沿、桥面与中心岛。
- **红毯入口**：分段红毯从前景穿过入口牌楼、广场和红毯桥直达蛋糕；两侧布置白金石柱、暖光/冷光灯柱与入口拱门。
- **白色城堡群**：主殿、左右侧翼、七座高低错落的尖顶塔楼、暖黄尖拱窗、金边屋檐、发光塔顶与飘动旗帜。
- **主题乐园**：摩天轮、旋转木马、环绕乐园外围的过山车与列车、带急降回弹的星空塔、入口牌楼、连接各区的星光步道。
- **环境**：环形远山与雪顶、实例化针叶林、四座小屋、花灯树、十盏环形路灯、多组悬垂灯串和灯光舞台。
- **天空与灯光**：蓝紫渐变天空穹顶、闪烁星点、带环形山纹理的月亮与光晕、缓慢漂移的云层；弱环境光、月光主光、暖色点光、路灯点光和六束可开关的聚光灯光束。
- **烟花与气球**：持续随机生成的球形、星形、心形烟花；热气球、心形气球和星形气球缓慢上升漂浮。
- **后期处理**：`EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass`，默认辉光 `0.35`、曝光 `0.64`，整体为低亮度夜景。

### 可玩内容

底部导航不是单纯切换镜头，而是“特写观景 + 沉浸游玩”两段式体验：

1. 点击“摩天轮 / 旋转木马 / 过山车 / 星空塔”后，镜头先飞到设施的自动环绕特写。
2. 特写下方出现操作条，点击 **“开始游玩”** 进入第一人称乘坐/观演体验。
3. 摩天轮与星空塔的游玩视角正对中央广场：随着吊舱升降或塔座急降，可俯瞰蛋糕、城堡与整座乐园。
4. 游玩过程中可拖动、滑动或按方向键左右摇头、上下调整视角。
5. 点击 **“退出游玩”** 或按 `Esc` 返回设施特写；点击“全景”或“重置视角”回到乐园全景。
6. “舞台”只提供灯光秀观景：点击后镜头环绕舞台并自动触发灯光秀和烟花，不显示“开始游玩”按钮。
7. 点击底部“烟花秀”可同时加速全部游乐设施并连续燃放 12 组烟花。

其他场景互动：

- 点击天空空白处：向点击位置附近发射一枚随机烟花。
- 点击蛋糕：触发“许愿时刻”、烛光脉冲与多组烟花。
- 点击摩天轮、旋转木马、过山车、星空塔：触发对应加速/急降动效。
- 点击舞台：触发灯光秀与额外烟花。
- 点击入口牌楼招牌：触发整园烟花秀。
- 按 `Space`：触发烟花秀（输入框或按钮聚焦时不会抢占按键）。

### 界面与操作

右侧半透明深色玻璃面板包含全部画面与氛围控制：

| 控件 | 默认值 | 说明 |
| --- | --- | --- |
| 相机自动旋转 | 开启 | 默认缓慢环绕全景 |
| 旋转速度 | `0.36×` | 调节自动环绕速度 |
| 重置视角 | - | 退出特写/游玩并回到全景 |
| 辉光强度 | `0.35` | 调整 UnrealBloom 强度 |
| 曝光 | `0.64` | 调整整体夜间曝光 |
| 烟花频率 | `3.0×` | 默认拉满，持续多组绽放 |
| 气球数量 | `12 个` | 默认拉满 |
| 聚光灯光束 | 开启 | 控制六束斜射天空的光束与真实 SpotLight |
| 音乐 | 关闭 | 主动开启后播放 WebAudio 合成的《生日快乐》 |
| 祝福文字 | `生日快乐XXX` | 实时更新蛋糕上方的透明贴图文字 |

界面显隐与视角操作：

| 操作 | 效果 |
| --- | --- |
| 鼠标左键拖动 / 单指滑动 | 旋转视角（OrbitControls，带阻尼） |
| 滚轮 / 双指捏合 | 缩放 |
| 鼠标右键拖动 / 双指拖动 | 平移视角 |
| 左上角眼睛按钮 / `H` | 隐藏或恢复全部 UI，只保留恢复按钮 |
| 进入“游玩”模式 | 自动隐藏右侧面板与底部导航，仅保留退出操作条 |
| 游玩中拖动、滑动或方向键 | 左右摇头、上下调整视线 |
| `Esc` | 退出游玩回特写；特写中则回到全景 |
| `Space` | 燃放整园烟花秀 |

移动端（宽度不超过 `860px`）会自动隐藏右侧控制面板，改由右上角滑杆按钮唤出；底部导航可横向滚动。

### 音乐说明

- 旋律：公有领域歌曲《Happy Birthday to You》（旋律作者 Patty Hill、Mildred J. Hill，1893）。
- 编配：原创 WebAudio 离线合成，包含八音盒主旋律与柔和三角波弦乐铺底。
- 播放方式：预渲染为一个无缝循环 `AudioBuffer`，仅使用**一条音频会话和一个循环音源**。
- 音乐默认关闭，必须由用户主动打开开关；关闭时立即停止音源并关闭上下文，快速开关也不会叠加多条音轨。
- 页面不加载任何外部音频文件。

### 运行方式

无需构建、无需安装依赖。

**方式一：直接双击**

使用支持 ES Modules、importmap 和 WebGL 的现代浏览器（推荐最新版 Chrome 或 Edge）直接打开：

```text
index.html
```

首次打开需要联网，从 jsDelivr 加载 Three.js r170。若浏览器对 `file://` 模块有限制，请改用本地服务。

**方式二：本地静态服务**

在 `index.html` 所在目录运行：

```bash
python -m http.server 8124
```

然后打开：

```text
http://127.0.0.1:8124/index.html
```

也可以使用其他静态文件服务器，例如：

```bash
npx serve .
```

**方式三：GitHub Pages**

1. 将 `index.html` 与本 `README.md` 上传到 GitHub 仓库根目录。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. 选择 `main` 分支与 `/ (root)` 目录并保存。
5. 等待 Pages 构建完成后，通过仓库对应的 GitHub Pages 地址访问。

本项目没有相对脚本、样式或资源路径依赖，页面中的 Three.js 模块来自 CDN。

### 技术实现

- 单文件：HTML、CSS、JavaScript 全部内联在 `index.html` 中。
- 渲染：WebGLRenderer、ACES Filmic 色调映射、PCFSoft 阴影、像素比上限 `2`。
- 模块：Three.js `0.170.0`，通过 importmap 从 jsDelivr 加载。
- 控制器：`OrbitControls`，开启阻尼、平移、缩放与自动环绕。
- 后期：`EffectComposer`、`RenderPass`、`UnrealBloomPass`、`OutputPass`。
- 几何体：全部由代码创建，包括 Box、Cylinder、Cone、Sphere、Torus、Plane、Tube、Extrude 等。
- 着色器：天空渐变、动态水面波纹、聚光灯体积光束、星空闪烁。
- 程序化贴图：Canvas 动态生成月面、云层、粒子、窗花、入口牌匾与祝福文字透明贴图。
- 批处理：树木、池沿灯珠、花灯、部分窗户与栏杆使用 `InstancedMesh`。
- 阴影控制：仅月光主光投射静态阴影，避免多光源阴影造成性能浪费。
- 音频：WebAudio API 实时解码/播放代码合成循环，不依赖音频文件。
- 响应式：窗口缩放自动更新相机与后期通道；移动端自动收起面板。

### 浏览器与性能

- 建议使用支持 importmap、ES Modules、WebGL 2、WebAudio 的桌面或移动端现代浏览器。
- 目标帧率为 60fps；实际帧率取决于显卡、浏览器、屏幕分辨率与设备性能。
- 已使用像素比上限、静态阴影、实例化网格、粒子数量限制和单一音频缓冲来控制开销。
- 若设备性能较低，可降低窗口尺寸、关闭部分辉光或把烟花频率/气球数量调低。

### 常见问题

- **页面一直停在加载层**：请检查是否能访问 `cdn.jsdelivr.net`，以及网络/代理是否拦截了 ES Module 请求。
- **没有声音**：音乐默认关闭，请点击右侧面板的“音乐”开关；浏览器也要求音频由用户手势启动。
- **文字看不清**：祝福文字带深色半透明绶带底衬、描边和固定置顶渲染，可在右侧输入框实时修改，最多 18 个字符。
- **想纯粹看场景**：点击左上角眼睛按钮或按 `H` 隐藏全部 UI；游玩模式也会自动隐藏面板与底部导航。

### 许可与来源

`index.html` 中的场景、模型、材质、着色器、粒子、UI、相机逻辑与 WebAudio 编配均为原创实现，原代码采用 **MIT License**。

第三方依赖与素材说明：

- **three.js r170**：作者 three.js authors，MIT License，来源：<https://github.com/mrdoob/three.js>
- **OrbitControls、EffectComposer、RenderPass、UnrealBloomPass、OutputPass**：作者 three.js authors，MIT License，来源：<https://github.com/mrdoob/three.js/tree/dev/examples/jsm>
- **《Happy Birthday to You》旋律**：公有领域作品，旋律作者 Patty Hill、Mildred J. Hill（1893）；本项目未复制外部编曲代码或音频。

本页面不包含任何外部模型、贴图、字体或音频文件。

---

<a id="english"></a>

## English

### Overview

`index.html` is a **single-file, interactive Three.js 3D birthday theme park**. The scene is built around a moonlit castle plaza and includes a five-tier white cake tower, a white castle complex, mountains and forests, a circular pool, a red carpet with lantern pillars, a stage, a Ferris wheel, a carousel, a roller coaster, a drop tower, continuous fireworks, rising balloons, volumetric spotlight beams, and a synthesized birthday song.

Every model, geometry, material, color, texture, text glyph, particle, and sound is generated in code. No external models, images, font files, or audio files are loaded. The only external dependency is Three.js, imported from the jsDelivr CDN through an import map.

### Scene Highlights

- **Central cake tower**: five white frosted tiers with golden LED bands, blue/gold trims, pointed-arch windows, pearl piping, diamond studs, five flickering candles, and a 3D golden star.
- **Cake magic layer**: three tilted starlight orbits, floating gems, a helical stream of rising star particles, a soft aura, and ten glowing ring-pool fountains around the cake island.
- **Circular pool and plaza**: three concentric terraces, breathing blue light strips, a circular promenade, white pool rim, bridge, and central island.
- **Red-carpet entrance**: segmented carpet running from the foreground through a welcome arch, across the plaza and bridge, directly to the cake; white/gold and warm/cool lantern pillars line both sides.
- **White castle complex**: central keep, side wings, seven spires of varied heights, warm lancet windows, gilded eaves, glowing finials, and animated flags.
- **Theme-park attractions**: Ferris wheel, carousel, an elevated coaster track with a moving train, a drop tower with rapid fall and rebound, an entrance gate, and illuminated paths connecting the zones.
- **Environment**: layered mountains with snow caps, instanced conifer forests, four cottages, blossom trees, ring street lamps, hanging festoon strings, and a lit stage.
- **Sky and lighting**: blue-violet gradient sky dome, twinkling stars, a textured moon with halo, drifting clouds, low ambient light, a moonlit directional key light, warm point lights, street-lamp point lights, and six toggleable spotlight beams.
- **Fireworks and balloons**: continuous randomized spherical, star-shaped, and heart-shaped bursts; hot-air, heart, and star balloons rising and drifting.
- **Post-processing**: `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass`; defaults are bloom `0.35` and exposure `0.64` for a deep night look.

### Playable Experiences

The bottom navigation provides a two-step experience: **close-up showcase → playable ride**.

1. Click “Ferris Wheel / Carousel / Coaster / Star Tower” to fly to an automatically orbiting close-up of the attraction.
2. An action bar appears below the close-up. Click **“Start Ride”** to enter the first-person ride.
3. The Ferris wheel and Star Tower experiences face the central plaza, overlooking the cake, castle, and park as the gondola rises or the seat tower climbs and drops.
4. While riding, drag, swipe, or use the arrow keys to look left/right and slightly up/down.
5. Click **“Exit Ride”** or press `Esc` to return to the close-up. Select “Panorama” or “Reset View” to return to the full park view.
6. The stage is **view-only**: selecting it starts an orbiting stage showcase, light show, and fireworks, with no “Start Ride” action.
7. Click “Fireworks Finale” in the bottom dock to speed up every ride and launch a 12-burst show.

Additional scene interactions:

- Click an empty part of the sky to launch a random firework near that direction.
- Click the cake to trigger a wish moment, pulsing candlelight, and multiple bursts.
- Click a ride to trigger its boost/drop effect.
- Click the stage to trigger its light show and extra fireworks.
- Click the entrance sign to launch a full-park finale.
- Press `Space` to launch the fireworks finale when an input or button is not focused.

### UI and Controls

The translucent dark-glass panel on the right contains all visual and ambience controls:

| Control | Default | Purpose |
| --- | --- | --- |
| Auto Rotate Camera | On | Slowly orbit the full park |
| Rotation Speed | `0.36×` | Change automatic orbit speed |
| Reset View | - | Exit showcase/ride and return to panorama |
| Bloom Strength | `0.35` | Adjust `UnrealBloomPass` strength |
| Exposure | `0.64` | Adjust night exposure |
| Firework Frequency | `3.0×` | Maximum density by default |
| Balloon Count | `12` | Maximum count by default |
| Spotlight Beams | On | Toggle six sky beams and real SpotLights |
| Music | Off | Manually start the synthesized “Happy Birthday” loop |
| Greeting Text | `生日快乐XXX` | Live-updates the transparent text texture above the cake |

Visibility and camera controls:

| Input | Result |
| --- | --- |
| Left-mouse drag / one-finger swipe | Orbit the camera with damping |
| Mouse wheel / pinch | Zoom |
| Right-mouse drag / two-finger drag | Pan |
| Eye button at top-left / `H` | Hide or restore all UI, leaving only the restore button |
| Enter a ride | Right panel and bottom dock hide automatically; only the exit bar remains |
| Drag, swipe, or arrow keys while riding | Look left/right and up/down |
| `Esc` | Exit ride to close-up; from close-up, return to panorama |
| `Space` | Launch the park-wide fireworks finale |

On mobile (`<= 860px`), the right control panel is hidden by default and opened with the floating sliders button at the top-right. The bottom dock scrolls horizontally.

### Music

- Melody: the public-domain song “Happy Birthday to You” (melody by Patty Hill and Mildred J. Hill, 1893).
- Arrangement: original offline WebAudio synthesis with a music-box lead and soft triangle-wave string pad.
- Playback: pre-rendered into one seamless looping `AudioBuffer`, using **one audio session and one looping source**.
- Music is **off by default** and must be enabled by the user. Turning it off stops the source immediately and closes the context, preventing overlapping loops.
- No external audio files are used.

### How to Run

No build step or dependency installation is required.

**Option 1: Open directly**

Open `index.html` in a modern browser that supports ES Modules, import maps, and WebGL (latest Chrome or Edge recommended). An internet connection is required on first load to fetch Three.js r170 from jsDelivr. If your browser restricts modules on `file://`, use a local server instead.

**Option 2: Local static server**

Run in the directory containing `index.html`:

```bash
python -m http.server 8124
```

Then open:

```text
http://127.0.0.1:8124/index.html
```

Any other static server also works, for example:

```bash
npx serve .
```

**Option 3: GitHub Pages**

1. Upload `index.html` and this `README.md` to the repository root.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Open the GitHub Pages URL shown for the repository after deployment finishes.

There are no relative script, stylesheet, or asset paths to configure; Three.js modules are loaded from the CDN.

### Technical Notes

- Single file: HTML, CSS, and JavaScript are all inline in `index.html`.
- Renderer: WebGLRenderer, ACES Filmic tone mapping, PCF soft shadows, pixel ratio capped at `2`.
- Modules: Three.js `0.170.0` loaded through an import map from jsDelivr.
- Controls: `OrbitControls` with damping, panning, zooming, and auto-rotate.
- Post-processing: `EffectComposer`, `RenderPass`, `UnrealBloomPass`, `OutputPass`.
- Geometry: created entirely in code, using Box, Cylinder, Cone, Sphere, Torus, Plane, Tube, Extrude, and related primitives.
- Shaders: sky gradient, animated water ripples, volumetric spotlight cones, twinkling stars.
- Procedural textures: Canvas-generated moon, clouds, particles, windows, entrance sign, and transparent greeting text.
- Instancing: trees, pool-rim beads, blossom-tree lights, and selected repeated structures use `InstancedMesh`.
- Shadows: only the moon directional light casts static shadows to keep rendering cost under control.
- Audio: WebAudio API only; no audio file downloads.
- Responsive layout: camera and composer resize with the window; the panel auto-hides on mobile.

### Browser and Performance

- Use a modern desktop or mobile browser with import maps, ES Modules, WebGL 2, and WebAudio support.
- The target is 60fps; actual performance depends on GPU, browser, resolution, and device.
- Costs are controlled with a pixel-ratio cap, static shadow rendering, instanced meshes, particle limits, and a single looping audio buffer.
- On slower devices, reduce the window size or lower the bloom, firework frequency, or balloon count from the panel.

### Troubleshooting

- **The loading overlay does not disappear**: verify that `cdn.jsdelivr.net` is reachable and that the network/proxy does not block ES Module requests.
- **No sound**: music is off by default. Turn on the Music switch in the right panel; browsers also require audio to start from a user gesture.
- **Text contrast**: the greeting uses a dark translucent ribbon, stroke, and fixed top-layer billboard rendering. It can be edited live in the right panel (up to 18 characters).
- **Clean viewing mode**: click the eye button at top-left or press `H` to hide all UI. Ride mode also hides the panel and bottom dock automatically.

### License and Credits

The scene, models, materials, shaders, particles, UI, camera logic, and WebAudio arrangement in `index.html` are original implementations released under the **MIT License**.

Third-party notices:

- **three.js r170** — three.js authors, MIT License: <https://github.com/mrdoob/three.js>
- **OrbitControls, EffectComposer, RenderPass, UnrealBloomPass, OutputPass** — three.js authors, MIT License: <https://github.com/mrdoob/three.js/tree/dev/examples/jsm>
- **“Happy Birthday to You” melody** — public domain; melody by Patty Hill and Mildred J. Hill (1893). No external arrangement code or audio is copied.

This page contains no external model, texture, font, or audio files.
