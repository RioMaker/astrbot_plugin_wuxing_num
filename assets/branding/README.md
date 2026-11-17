# 五行数字卦 Logo

插件 Logo 位于仓库根目录 [logo.png](../../logo.png)，由内置 `image_gen` 生成，未使用 CLI/API 回退。

- 尺寸：1254 × 1254，RGB PNG，深墨色不透明背景。
- 中心：金色「五」字，呼应五行与五个起卦数字。
- 外环：从顶部顺时针为水、木、火、土、金，以水波、叶片、火焰、山岩、金属刃面表现相生顺序。
- 风格：沿用现有卦图的深墨底与金色视觉，采用轮廓清楚的五色环形徽记。
- 使用：作为插件头像；README 以 128 × 128 显示，原始图片完整保留。
- 本文件记录生成来源与提示词；Logo 不参与起卦、判卦或卦图渲染。

## 最终生成提示词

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

[logo-transparent.png](../../logo-transparent.png) 为 1254 × 1254 的 RGBA PNG，由内置 `image_gen` 以原始 [logo.png](../../logo.png) 为编辑目标生成，并启用 `transparent_background: true`。保留中心「五」字与五行环，背景及图形间的负空间使用 Alpha 透明度；深色背景原版继续保留。

已验证 PNG 可解码、Alpha 范围为 0–255，外侧背景、环内空隙及「五」字镂空位置的采样 Alpha 为 0。目视核对中心文字、五个元素及顺序；未修改插件运行逻辑。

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
