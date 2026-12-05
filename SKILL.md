---
name: precision-web-typography
description: >
  Review, design, or implement Chinese-first web typography and responsive copy layouts.
  Use when a page mixes Chinese with Latin letters or numerals, contains short headlines or
  product names, or needs precise line wrapping, punctuation centering, localization polish, or
  semantic typography tokens inspired by established design systems.
  Do not use for general CSS cleanup unrelated to text layout, Japanese/Korean-specific typesetting,
  or Latin-only font pairing.
---

# Precision Web Typography

Use this skill to turn “看起来差一点” into measurable, reversible typography decisions for
Chinese-first web pages, UI copy, landing pages, and marketing components. The goal is not to
imitate a brand’s private font or source code; it is to preserve meaning while making mixed-script
text, line breaks, and visual alignment feel intentional at every supported width.

Source inspiration: 少数派文章《Apple 官网排版细节鉴赏》。The rules below generalize the
article’s observations into implementation guidance rather than copying its prose or Apple-specific
assets.

## Operating procedure

1. **Establish the text contract.** Identify locale(s), writing system, target browsers, available
   fonts, component widths, breakpoints, and whether copy is authored or user-generated. Note any
   product names, versions, dates, URLs, or other atomic phrases.
2. **Choose the least invasive mechanism.** Prefer font metrics and normal flow first; then use
   semantic inline spans for atomic phrases; use explicit responsive breaks only when the design
   intentionally art-directs a headline.
3. **Inspect rendered output, not only source.** Test the real font stack at every configured
   width. Check short and long copy, mixed Chinese/Latin/numerals, and headings ending in CJK
   punctuation.
4. **Record the trade-off.** If a rule changes copy, reserves width, or can overflow on a narrow
   screen, explain why and keep the behavior scoped to the component or locale that needs it.

## Borrow from established systems

Do not copy one vendor’s numbers wholesale. Combine the parts that solve different problems:

- **W3C Chinese Layout:** language and region rules come first—CJK punctuation, line-start and
  line-end behavior, mixed Han/Western spacing, and script-aware line breaking.
- **Material 3:** define semantic roles (`display`, `headline`, `title`, `body`, `label`) and
  give each role a controlled size range, line height, weight, and emphasis variant. Let the
  script’s visual height influence line height instead of assuming Latin metrics fit every locale.
  Use tabular numerals in tables, counters, clocks, and changing values.
- **Apple HIG:** prefer the platform’s system typeface, semantic text styles, dynamic text sizing,
  and optical hierarchy. Avoid thin weights at small sizes. Native point sizes are references for
  native apps, not Web pixel values.
- **Fluent 2:** separate raw/global tokens from semantic alias tokens. Keep the role name stable
  while allowing the actual font, size, and line height to change across Web, Windows, macOS, iOS,
  and Android.
- **Carbon:** distinguish productive UI typography from expressive/editorial typography. Keep
  compact body styles for short component copy and use a more open body style for long passages.
- **GOV.UK:** use a tested responsive type scale, relative units, a consistent vertical rhythm,
  and layouts that survive zoom. Body copy should remain easy to scan; do not justify it merely to
  fill both edges.
- **Ant Design:** treat the system font stack, base size, type scale, line height, weight, and
  color as one font system. Its 14px base and 4px size unit are useful starting points for dense
  product/admin UI, not universal defaults for articles or marketing pages.

### Synthesis rule

Build typography in five layers, in this order:

1. **Language layer:** locale, writing system, font coverage, punctuation, mixed-script spacing,
   and line-breaking rules.
2. **Semantic layer:** display, headline, title, body, label, code, numeric, and caption roles.
3. **Scale layer:** size, line height, weight, tracking, color, and responsive changes for each role.
4. **Component layer:** buttons, cards, navigation, data tables, hero headings, and prose may use
   aliases, but should not invent unrelated values.
5. **Optical layer:** only after the first four are correct, fix punctuation centering, icon/text
   alignment, glyph mass, and exceptional line breaks.

Do not let a component-level optical fix become a new global font rule.

## Default Web token contract

Use this as a starting contract for a Chinese-first Web product, then tune it against the real font
and browser matrix:

### Font delivery and licensing

Separate font selection from font delivery:

- **System-only fallback:** `system-ui`, `-apple-system`, `BlinkMacSystemFont`, `PingFang SC`,
  `Hiragino Sans GB`, and `Microsoft YaHei` are runtime names. They may remain in a local system
  stack, but do not copy, convert, or self-host the underlying proprietary font files.
- **Formal product default:** ship `Noto Sans SC` as the primary Web font under SIL Open Font
  License 1.1. Keep the license and copyright notice with the assets; do not sell the font by itself.
- **Alternative:** `Source Han Sans` is also OFL 1.1. Choose one primary CJK Web font and validate
  its metrics instead of stacking similar families without testing.
- A CSS family name is not a font license. Verify the exact file, version, source, and license
  before adding any `@font-face` asset.

The production example below assumes that `Noto Sans SC` is self-hosted with its OFL notice. If a
product does not ship a font file, use the system-only variant instead.

```css
:root {
  /* Formal product: self-host Noto Sans SC under OFL 1.1. */
  --font-sans-zh:
    "Noto Sans SC", system-ui, sans-serif;

  /* No bundled font: local platform fallback only. */
  --font-sans-zh-system:
    system-ui, -apple-system, BlinkMacSystemFont,
    "PingFang SC", "Hiragino Sans GB",
    "Microsoft YaHei", sans-serif;

  --type-body-size: 1rem;
  --type-body-leading: 1.65;
  --type-label-size: 0.875rem;
  --type-label-leading: 1.45;
  --type-title-size: clamp(1.25rem, 2vw, 1.75rem);
  --type-title-leading: 1.25;
  --type-display-size: clamp(2.5rem, 6vw, 4.5rem);
  --type-display-leading: 1.1;

  --type-weight-regular: 400;
  --type-weight-emphasis: 600;
  --type-tracking-body: 0;
  --type-numeric-variant: tabular-nums;
  --type-measure-body: 34em;
  --space-unit: 0.25rem;
}
```

Defaults by use case:

- **Productive UI:** 14–16px body, about 1.4–1.6 line height, few weights, tabular numerals for
  changing values, and compact spacing. Never use this density as the default for long reading.
- **Content reading:** 16–18px body, about 1.6–1.8 line height, a constrained measure around
  28–36em, and clear paragraph rhythm. Keep body text left-aligned in LTR locales.
- **Marketing/hero:** short copy only; use a responsive display size around 40–72px as a starting
  range, 1.05–1.2 line height, intentional line breaks, and optical centering where needed.
- **Data-dense UI:** use the smallest readable body style, reserve a separate numeric style,
  align numbers consistently, and expose the full value through wrapping, tooltip, or details
  rather than relying on unexplained ellipsis.

These are starting ranges, not conformance thresholds. If the selected CJK font has a larger
ideographic body or heavier strokes, increase the size or leading instead of forcing the font to
fit a pre-existing box.

## Stress-test matrix

Validate the token contract and each component against:

- widths: 320, 375, 768, 1024, 1440px, plus one intermediate width;
- text: short, typical, long, translated, mixed CJK/Latin/numerals, and terminal punctuation;
- font state: intended font loaded, fallback font, slow load, and missing glyphs;
- user settings: browser zoom and text enlargement up to 200%, dark mode, and high-contrast mode;
- content behavior: copy/paste, screen-reader order, focus state, selection, overflow, and table
  number alignment.

Record failures as `role + string + width + font state + browser/user setting`. Fix the smallest
scope that explains the failure.

## Rules to apply

### 1. Make CJK and Latin look optically compatible

- Use a deliberate font stack for the locale. A font-size value is not proof that Chinese and
  Latin glyphs have the same visual height; compare x-height, ideographic height, weight, and
  baseline in the actual mixed string.
- Prefer a font family whose CJK and Latin glyphs were designed to work together. If the stack
  falls back across families, tune only the affected run (`font-size`, `font-weight`, or optical
  size) after visual inspection; do not compensate with arbitrary transforms that distort layout
  or selection.
- Preserve real CJK punctuation. Do not replace full-width punctuation with ASCII only to make a
  slogan look narrower. If a large headline needs narrower punctuation, solve it through the
  font or a narrowly scoped presentation wrapper while keeping the underlying text meaningful.
- Treat a “custom web font” as optional infrastructure, not a requirement. When one is shipped,
  prefer the licensed `Noto Sans SC` default above; verify loading, fallback, licensing, performance,
  and offline behavior before choosing it.

### 2. Protect meaningful line-break units

- Prevent a **widow/orphan-like last fragment**: protect the final meaningful phrase together with
  its ending punctuation when a paragraph would otherwise leave one character or a tiny fragment
  on its own line.
- Protect words or short phrases only when the rendered layout demonstrates a bad break or when
  the phrase is semantically atomic. Do not wrap whole paragraphs in `nowrap`; that trades a small
  defect for overflow.
- Product names containing spaces (for example `iPhone 18 Pro Max`) should stay together when
  the product name itself must not split. Use a non-breaking space or a scoped `nowrap` span, and
  check that the whole name fits at the narrowest supported width. If it cannot fit, design an
  intentional alternative instead of allowing accidental overflow.
- Use explicit responsive breaks only for intentional art direction in short headings. Scope them
  to a breakpoint and keep punctuation with the intended run. Never use `<br>` as a general fix for
  body copy or unknown-length content.
- For a centered paragraph, test every actual container width. A protected phrase can change the
  next line, so a fix that works at one width may be unnecessary or harmful at another.

### 3. Center Chinese headings by visual mass

- Mainland Chinese comma, full stop, question mark, and exclamation mark glyphs often occupy a
  square advance box while their visible ink sits toward the lower-left. A centered heading that
  ends in such punctuation can therefore look optically left-shifted, especially beside a centered
  icon or rule.
- When the effect is visible, use one scoped correction: exclude the terminal punctuation from
  the centering width, add a measured inline offset, or apply a small component-level padding
  correction. Start around half an `em` only as a test value; measure the actual font and size.
- Keep punctuation present in the accessible text. If it is visually positioned independently,
  verify reading order, selection, copy/paste, and the small-screen case where an earlier comma or
  phrase may move to another line.
- Do not add a universal “shift all centered Chinese titles” rule. The correction depends on the
  font, punctuation, line count, and neighboring visual anchors.

### 4. Add controlled space between scripts

- In horizontal mixed text, allow a small gap between adjacent Han characters and Latin letters or
  Arabic numerals—up to roughly `0.25em` as a typographic ceiling, and normally none when the
  western run is at the line start or end. This follows the W3C Chinese Layout guidance.
- Prefer a browser text-spacing feature when the target browser matrix supports it. Otherwise,
  normalize authored copy with explicit spaces or a controlled rendering pass. Never run a blind
  regex over URLs, email addresses, code, IDs, user-generated text, or already-spaced content.
- Avoid double-spacing: the spacing mechanism must have one owner. Document whether it is supplied
  by the font/CSS layer or by the copy pipeline.
- Keep Latin product names and version strings internally unchanged; add only the boundary spacing
  required by the surrounding Chinese text.

### 5. Treat localization as part of layout quality

- Recheck dates, numbers, units, punctuation, product names, and region-specific wording in every
  locale. A string can be semantically acceptable yet create a bad line break or an unintended
  cultural/political reading.
- Do not silently rewrite sensitive or locale-specific copy to make it fit. Flag the issue and
  ask for the product or localization decision; once the copy is approved, tune the layout around
  that exact string.
- Keep typography rules locale-scoped (`:lang(...)`, locale data, or component variants) rather
  than assuming Simplified Chinese rules apply to Traditional Chinese or every Chinese region.

## Implementation patterns

Use small, semantic primitives instead of scattered one-off fixes:

```html
<p class="copy">
  这是中文与 <span class="product-name">iPhone&nbsp;18&nbsp;Pro&nbsp;Max</span> 混排的文案，
  <span class="nowrap">最后一个完整短语。</span>
</p>

<h2 class="hero-title">
  想升级，<br class="only-small">
  <span class="nowrap">时机正正好。</span>
</h2>
```

```css
.nowrap,
.product-name {
  white-space: nowrap;
}

.numeric {
  font-variant-numeric: tabular-nums;
}

.only-small {
  display: none;
}

@media (max-width: 40rem) {
  .only-small {
    display: inline;
  }
}

@supports (text-autospace: normal) {
  .copy {
    text-autospace: normal;
  }
}
```

Adapt the primitives to the project’s naming and component system. Do not put `nowrap` on a
paragraph, do not force every heading through the same break map, and do not rely on a fixed pixel
offset without checking the font and size.

## Review checklist

Before calling the typography finished, verify:

- [ ] The real CJK/Latin font stack has been rendered and compared, including fallback behavior.
- [ ] Typography uses semantic roles and shared tokens instead of component-specific magic values.
- [ ] The selected preset matches the context: productive UI, reading, marketing, or data-dense.
- [ ] Mixed Chinese, Latin, and numeric runs have intentional boundary spacing with no duplicates.
- [ ] The last meaningful phrase does not become a one-character or punctuation-only line.
- [ ] Product names and other atomic phrases do not split unexpectedly or overflow on narrow widths.
- [ ] Any explicit `<br>` is an intentional, breakpoint-scoped art-direction decision.
- [ ] Centered headings ending in punctuation were checked against their visual anchor, not just the
      mathematical text box.
- [ ] Copy/paste, screen-reader order, selection, and accessible names remain correct.
- [ ] Locale-specific dates, punctuation, terminology, and long/short variants were reviewed.
- [ ] Font delivery is explicit: system-only fallback or bundled `Noto Sans SC` with its OFL notice;
      no proprietary system font file is distributed.
- [ ] Text survives 200% enlargement without clipping, overlap, or loss of function, and contrast
      has been checked for normal and large text.
- [ ] The result was checked at every supported breakpoint and at least one intermediate width.

If a proposed fix fails one of these checks, report the concrete width, string, font, and browser
condition instead of adding another global exception.
