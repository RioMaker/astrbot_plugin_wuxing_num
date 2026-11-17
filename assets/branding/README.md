# 五行数字卦 Logo

插件默认 Logo 位于仓库根目录 [logo.png](../../logo.png)，由高分辨率 [logo-transparent.png](../../logo-transparent.png) 使用 LANCZOS 缩放至 256×256，再进行 PNG 无损压缩；保留 Alpha 透明通道。原深墨底版本保存在 [logo-dark.png](../../logo-dark.png)。原始素材由内置 `image_gen` 生成，未使用 CLI/API 回退。

- 默认尺寸：256 × 256，RGBA PNG，背景透明，文件 60,152 字节（约 60 KB），较原默认文件减少 94.3%；透明原图与深墨底版均保留 1254 × 1254。
- 中心：金色「五」字，呼应五行与五个起卦数字。
- 外环：从顶部顺时针为水、木、火、土、金，以水波、叶片、火焰、山岩、金属刃面表现相生顺序。
- 风格：沿用现有卦图的深墨底与金色视觉，采用轮廓清楚的五色环形徽记。
- 使用：作为默认插件头像；README 以 128 × 128 显示；卦图在左上角以 128 × 128 透明叠加。
- 本文件记录生成来源与提示词；Logo 用于视觉标识，不参与起卦和判卦。

## 深墨底版生成提示词

```text
Use case: logo-brand.
Asset type: finished square plugin avatar / application logo for the Chinese AstrBot plugin 五行数字卦 (Five Element Number Divination).
Primary request: Design one original, elegant, highly recognizable logo. It must extend the plugin's existing dark ink, warm gold, five-element circular-flow visual identity. Deliver the finished icon alone, not a presentation sheet.
Scene/backdrop: full-bleed opaque very deep ink navy (#08151e), almost flat, subtly warmer in the center. A square canvas, no rounded-square frame, no photographed objects.
Subject and composition: A strong, custom drawn, warm champagne-gold Chinese character “五” at the exact center, legible and dignified, with crisp slightly tapered calligraphic geometry inspired by a contemporary Chinese seal. Around it, exactly five broad, beautifully shaped flowing arc segments form one balanced circular emblem. The five segments suggest a clockwise generative cycle; in clockwise order from the top: water in muted cyan-blue, wood in jade green, fire in vermilion, earth in warm ochre, metal in pale champagne gold. The start position is arbitrary but the cyclic order is important. Each flowing segment subtly integrates one simple abstract elemental gesture in its own silhouette: water wave, wood leaf, fire flame, earth ridge, metal faceted blade. These must feel like a unified original symbol with a common geometry, not five separate clip-art stickers. Metal is a metal facet, not lightning. Keep a quiet dark gap around the central character. The central character occupies approximately 30 percent of the canvas width and the entire circular emblem approximately 76 percent, with generous even outer margins.
Style/medium: meticulous graphic identity design, clean vector-like edges, strong filled shapes, refined restrained oriental fantasy influence. Favor simple substantial silhouettes and beautiful negative space. Only very subtle tonal variation within broad shapes. The mark must remain recognizable at 64 pixels.
Text (verbatim): “五” exactly once at the center. No other characters, numerals, labels, English, tagline or watermark.
Constraints: one icon only, straight-on, centered and optically balanced, square 1:1 image. All five elemental colors visible but controlled and sophisticated. Preserve the dark ink / gold design family. No bagua trigrams, no yin-yang symbol, no pentagram, no zodiac, no outer compass ticks, no tiny decorative runes, no mountains background, no photorealistic materials, no 3D mockup, no sparkle particles, no strong glow, no lens flare.
```

## 透明背景版本

[logo-transparent.png](../../logo-transparent.png) 为 1254 × 1254 的 RGBA PNG，由内置 `image_gen` 以原始 [logo-dark.png](../../logo-dark.png) 为编辑目标生成，并启用 `transparent_background: true`。保留中心「五」字与五行环，背景及图形间的负空间使用 Alpha 透明度；深色背景原版继续保留。

已验证 PNG 可解码、Alpha 范围为 0–255，外侧背景、环内空隙及「五」字镂空位置的采样 Alpha 为 0。目视核对中心文字、五个元素及顺序。

### 透明版最终编辑提示词

```text
Use case: background-extraction.
Asset type: transparent PNG variant of an existing plugin logo.
Input image 1 is the exact edit target, the finished 五行数字卦 logo.
Primary request: Remove ONLY the dark ink-navy background from the supplied logo and replace it with true alpha transparency. Preserve the central gold Chinese character “五” and the complete five-element ring exactly as designed.
Invariants: Keep the same character shape and legibility, the same circular composition, relative sizes, original square framing and margins, all original silhouettes, curves, sharp points, internal color facets, subtle textures, colors and shading. Clockwise from the top the ring remains blue water, green wood, red fire, ochre earth, pale gold metal. This is a clean cutout of the existing artwork, not a redesign or restyling.
Transparency requirements: All navy background areas outside the ring, between the five elements, between the ring and the central character, inside the negative-space opening of “五”, and within any open background cutouts must be genuinely transparent. Preserve colored darker facets that belong to the actual element artwork. Keep solid artwork opaque with clean antialiased edges; no dark navy fringe, no white fringe, no ghost shadow, no glow.
Do not add a new background color, checkerboard pattern, border, badge, outline, text, decoration or watermark. Output just the unchanged gold “五” and five colored elements on a genuinely transparent background.
```

## 卦图集成（v2.2.1）

渲染器初始化时从插件根目录加载默认 `logo.png`，等比例缩放至 128 × 128 范围并保留透明度；绘图时放在页眉左上角，英文标识向右对齐。两种内核共用此页眉，含解卦正文的长图也使用相同布局。Logo 文件缺失或无法解码时，回退到原文字页眉，仍可正常出图。

预览使用相同卦例 `13254`、根气木和问题「这次求职能成功吗？」；原版在修改渲染器前生成，整张图的像素差异仅位于左上角标识区域。图片由本地真实渲染器生成，未调用模型或发送群消息。

- [新版完整卦图](../../docs/example_chart.png)
- [含程序解卦正文的新版长图](../../docs/example_result.png)
- [修改前完整卦图](../../docs/previews/logo_before.png)
- [完整对比图：左原版，右新版](../../docs/previews/logo_comparison.png)
- [页眉放大对比：上原版，下新版](../../docs/previews/logo_header_comparison.png)
