# White-label palette → Material Design 2 mapping

Reference and rework plan for how the prototype colours its white-label (WL)
themes, and how the product actually does it. Written so the mapping can be
redone later without re-investigating.

**Companion visual:** an interactive version of the findings (swatches,
contrast, faithfulness) is published as an artifact —
`claude.ai/code/artifact/5a8e831c-34b4-419f-9689-e6e31f1ce086`. This file is the
canonical, self-contained record.

---

## Status

**Deferred to a future WL revision. No code changed.** The current
single-primary approach stays for now — it holds for the common case (a coloured
sidebar with white text), and a proper fix reaches into the WL preset system,
not just this prototype.

When we do rework it, the direction is: **drive each theme from its Material
role-stops and pick ink/contrast from actual contrast ratios** (contrast-aware),
rather than fabricating colours from the single `500`. That's recorded in
[§5](#5-proposed-model-for-the-rework). The reference data in
[§6](#6-reference-data) is here so that rework doesn't start from scratch.

Where the current approach is fine, and where it isn't:

- **Fine** — the dominant WL look, where the theme colour is a *fill* with white
  text on it (the coloured sidebar and top bar). White-on-`500` is legible and
  matches the product.
- **Not fine** — anywhere the theme colour becomes *ink on a white surface*
  (flyout active labels, the white-sidebar active states, the strong-select
  white pill), and the light-primary themes (Yellow, Amber, Lime, Light Green).
  See [§3](#3-findings-measured).

---

## 1. How the prototype themes today

Each theme carries **one colour only — the M2 `500`**. Everything else is
derived at runtime.

- Palette list: [`index.html:1180`](index.html) — 19 entries, each `{ name, value }`
  where `value` is the `500`. `Default` is `#00695c` (Teal 700, the TB brand green).
- Derivation: `applyTheme()` at [`index.html:1836`](index.html).
- Tokens live in `:root` at [`index.html:40`](index.html).

| Token | How it's built now | What it's meant to be |
|---|---|---|
| `--theme` | the `500`, verbatim | the primary fill — **correct** |
| `--theme-soft` | `rgba(500, .12)` | a light brand wash / selected tint |
| `--theme-ink` | dark themes: `500`; light themes: `500 × 0.55` (RGB) | brand-coloured text on a white surface |
| `--on-theme` + set | white, or `#263238`, chosen by a luminance cut at `0.6` | readable text/icons **on** the `500` fill |
| `--contrast-fg` / `--contrast-bg` | `500` / white (or inverted on light themes) | the "strong select" reversed pill |

So the M2 ramps are **not** inline — only the `500` is. The wash, the ink, and
the contrast decision are invented each time `applyTheme()` runs.

---

## 2. What the product does

Verified against ThingsBoard's open-source UI and Angular Material's source.

- **The 19 palettes are the stock Material Design 2 (2014) palettes.** Confirmed
  byte-identical against Angular Material's `_palette.scss`. The prototype's
  stored `500` values match the canonical `500`s exactly — no drift. The Pink
  ramp in the "Edit palette" screenshot matches the stock Pink ramp stop-for-stop.
- **Palettes are hand-authored, complete ramps — not generated.** The product
  embeds all 19 as full ramps (every stop `50–900` + `A100–A700`) in
  `ui-ngx/src/app/shared/models/material.models.ts` (`materialColorPalette`), and
  themes via Angular Material's M2 API (`mat.m2-define-palette`,
  `mat.m2-get-color-from-palette`) in `ui-ngx/src/theme.scss`. A whole-repo search
  found **no** palette-generation function (no `computeColors` / `generatePalette`
  / tint-shade maths). `tinycolor2` is a dependency but only serves widget/picker
  colours, not the theme ramp.
- **Customisation happens at the role-stop level.** The WL "Edit palette" dialog
  exposes named stops: `Primary background` = `500`, `Secondary background` =
  `600`, `HUE 1` = `300`, `HUE 2` = `800`, `HUE 3` = `A100`. An admin picks a
  preset and can override these. (The PE editor itself is closed-source; the role
  names come from the screenshot, the stop numbers from Angular Material's
  `define-palette` conventions.)
- **Arbitrary values are allowed, and contrast is *not* recomputed.** The PE docs
  say the primary palette lets you "pick a predefined option or customize."
  Issue [#957](https://github.com/thingsboard/thingsboard/issues/957) shows a
  custom *light* primary made buttons use it as foreground text — i.e. the chosen
  colour is dropped into fixed stops without a contrast-correct ramp being
  rebuilt. This is the product's own version of the bug in [§3](#3-findings-measured).

**Two ink mechanisms in M2** (this is the crux of a correct mapping):

1. **contrast map** — the readable colour for text/icons drawn *on* a coloured
   fill. Hardcoded per stop as black (`rgba(0,0,0,.87)`) or white. For the `500`
   stop: black on 7 palettes (Green, Light Green, Lime, Yellow, Amber, Orange,
   Grey), white on the other 12.
2. **`text` hue** — the brand colour used *as* text on a neutral/white surface.
   Defaults to `500`, but must be overridden to a dark stop (`700`–`900`) for
   light palettes or it's illegible. This is what `--theme-ink` should be, and
   what the prototype gets wrong.

---

## 3. Findings (measured)

Contrast is WCAG 2.1 on `#ffffff`; colour distance is CIEDE2000.

1. **The `--theme-soft` wash is accidentally correct — on white.**
   `rgba(500, .12)` composited on a white surface lands on the stock `50` stop at
   ΔE ≈ 0 (Pink/Teal/Yellow/Amber/Deep Purple = 0.0; Blue 0.7). It is *not* a
   reinvented colour — it is M2's own `50`. Caveat: it's translucent, so on the
   coloured sidebar it tints the *theme*, not white — which is the correct
   behaviour for a hover overlay there. No change needed.

2. **The `--theme-ink` is the real defect. It fails AA (4.5:1) on white for 10
   of 19 themes.** Dark primaries render raw `500` (3.1–4.4:1); light primaries
   get darkened by `× 0.55` into olive-brown mud (ΔE 25+ from any real stop). The
   correct ink is a dark stop chosen *per palette* by a contrast check — see the
   "Legible ink stop" column in [§6](#6-reference-data). Yellow, Amber and Orange
   can't reach AA-text on white at **any** stop (marked `900!`); they need a
   neutral ink or large-text-only treatment. A single formula can't know where
   the AA line falls for a given hue — a ramp plus a contrast check can.

3. **A from-primary formula reaches the light end, not the dark.** If you must
   generate from a bare hex, the best recipe is RGB channel-mixing (verified
   against six stock ramps): mix `500` → white for tints, `500` → `500²`
   (channel-wise square, *not* pure black) for shades.
   - `50` / `100` / `300` (washes, light tint): ΔE ≈ 0–1 — **near-exact.**
   - `700` / `800` (ink, dark emphasis): ΔE ≈ 5–19 — **approximate to unreliable.**
   - `A100`–`A700` (accents): **not reproducible** by any recipe.
   The reason is structural: stock M2 darks hue-shift and keep chroma (Amber's
   hue swings 46°→26° going dark); linear mixing only dims and greys.

4. **The on-`500` contrast pick already matches M2 on 18 of 19.** The luminance
   cut at `0.6` agrees with M2's hardcoded contrast map everywhere except
   **Green** (`#4caf50`): the prototype uses white, M2 uses black. Minor, but a
   `isDark()`-style check keyed to the real map would fix it.

---

## 4. The token → M2 role-stop mapping

The mapping is small — the prototype consumes five themed tokens, each landing on
a named role-stop the product already exposes.

| Token | Role-stop | Notes |
|---|---|---|
| `--theme` | `500` — Primary background | already correct |
| `--theme-soft` | `300` — HUE 1 (solid tint) *or* keep the `rgba(500,.12)` wash | wash ≈ stock `50` on white; keep translucent for on-theme hover overlays |
| `--theme-ink` / `--contrast-fg` | `800` — HUE 2, **falling back to the darkest role-stop that passes contrast** | `800` fixes deep/mid hues; warm-light palettes still need `900` or a neutral ink |
| `--on-theme` (+ muted/hover/active/border) | contrast bit of `500` | white/black per the M2 contrast map; `isDark(500)` is a good proxy (only Green differs) |

Nothing here requires a new colour. The `500` is stored already; `300`, `600`,
`800`, `A100` and the on-`500` bit are in [§6](#6-reference-data).

---

## 5. Proposed model for the rework

Recommended shape when the WL revision happens. It matches the product's own
customisation model (role-stops), so presets render exactly *and* customisation
is a drop-in.

**Data:** define each theme by its five M2 role-stops, defaulting to the stock
preset values. A bare `500` (fully custom, no stops) is the only case that needs
generation.

```js
// Illustrative — NOT applied. Replaces the single `value` string.
const theme = {
  name: "Pink",
  p500:  "#e91e63",  // Primary background
  p300:  "#f06292",  // HUE 1  — light tint
  p600:  "#d81b60",  // Secondary background
  p800:  "#ad1457",  // HUE 2  — dark emphasis / ink candidate
  pA100: "#ff80ab",  // HUE 3  — accent
  // onPrimary + inkStop can be precomputed (see §6) or derived at runtime
};
```

**Ink (contrast-aware — the lean):** don't hardcode "always HUE 2". Walk the dark
role-stops (`600 → 700 → 800 → 900`) and take the first that clears the target
ratio on white; if none do (Yellow/Amber/Orange), fall back to a neutral ink
(e.g. `#263238`). This is the piece the current `× 0.55` gets wrong.

```js
// Illustrative.
function pickInk(stops, onWhite = "#fff", target = 4.5) {
  for (const s of ["600", "700", "800", "900"]) {
    if (contrastRatio(stops[s], onWhite) >= target) return stops[s];
  }
  return "#263238"; // warm-light palettes can't pass — use neutral ink
}
```

**Contrast on the fill:** `--on-theme` = white/black from `isDark(500)` (or the
exact M2 contrast map — the only divergence is Green).

**Generator (last resort only):** for a fully custom hex with no role-stops, mix
`500` → white for the wash and `500` → `500²` for the ink (mcg "Constantin"
recipe: tints `mix(white, 500, 12/30/70%)` for `50/100/300`; shades
`mix(500², 500, 30/46%)` for `700/800`). Faithful for washes, approximate for
inks, wrong for accents — set expectations, and hand-tune the dark end if it
matters.

**What a "grander" revision buys, beyond this prototype:** the same role-stop +
contrast-aware logic is what the product needs to fix issue #957 (light custom
primary → unreadable text). Worth carrying the analysis upstream.

---

## 6. Reference data

The five role-stops per palette, the M2 on-`500` contrast, the current invented
ink and its ratio on white, and the darkest stop that yields legible brand text
on white. `900!` = fails AA even at `900` (needs a neutral ink or large-text
treatment). Full 14-stop ramps live in Angular Material `_palette.scss` and the
product's `material.models.ts` — no need to duplicate all 266 values here.

| Palette | 500 (Primary) | on-500 | 300 (HUE 1) | 600 (Secondary) | 800 (HUE 2) | A100 (HUE 3) | Current ink | AA on white | Legible ink stop |
|---|---|---|---|---|---|---|---|---|---|
| Red | `#f44336` | white | `#e57373` | `#e53935` | `#c62828` | `#ff8a80` | `#f44336` | **fails** 3.68 | 700 |
| Pink | `#e91e63` | white | `#f06292` | `#d81b60` | `#ad1457` | `#ff80ab` | `#e91e63` | **fails** 4.35 | 600 |
| Purple | `#9c27b0` | white | `#ba68c8` | `#8e24aa` | `#6a1b9a` | `#ea80fc` | `#9c27b0` | ok 6.30 | 500 |
| Deep Purple | `#673ab7` | white | `#9575cd` | `#5e35b1` | `#4527a0` | `#b388ff` | `#673ab7` | ok 7.33 | 500 |
| Indigo | `#3f51b5` | white | `#7986cb` | `#3949ab` | `#283593` | `#8c9eff` | `#3f51b5` | ok 6.87 | 500 |
| Blue | `#2196f3` | white | `#64b5f6` | `#1e88e5` | `#1565c0` | `#82b1ff` | `#2196f3` | **fails** 3.12 | 700 |
| Light Blue | `#03a9f4` | white | `#4fc3f7` | `#039be5` | `#0277bd` | `#80d8ff` | `#03a9f4` | **fails** 2.63 | 800 |
| Cyan | `#00bcd4` | white | `#4dd0e1` | `#00acc1` | `#00838f` | `#84ffff` | `#00bcd4` | **fails** 2.30 | 800 |
| Teal | `#009688` | white | `#4db6ac` | `#00897b` | `#00695c` | `#a7ffeb` | `#009688` | **fails** 3.67 | 700 |
| Green | `#4caf50` | **black** | `#81c784` | `#43a047` | `#2e7d32` | `#b9f6ca` | `#4caf50` | **fails** 2.78 | 800 |
| Light Green | `#8bc34a` | black | `#aed581` | `#7cb342` | `#558b2f` | `#ccff90` | `#4c6b29` | ok 6.10 | 900 |
| Lime | `#cddc39` | black | `#dce775` | `#c0ca33` | `#9e9d24` | `#f4ff81` | `#71791f` | ok 4.71 | 900 |
| Yellow | `#ffeb3b` | black | `#fff176` | `#fdd835` | `#f9a825` | `#ffff8d` | `#8c8120` | **fails** 3.98 | 900! |
| Amber | `#ffc107` | black | `#ffd54f` | `#ffb300` | `#ff8f00` | `#ffe57f` | `#8c6a04` | ok 5.03 | 900! |
| Orange | `#ff9800` | black | `#ffb74d` | `#fb8c00` | `#ef6c00` | `#ffd180` | `#8c5400` | ok 6.21 | 900! |
| Deep Orange | `#ff5722` | white | `#ff8a65` | `#f4511e` | `#d84315` | `#ff9e80` | `#ff5722` | **fails** 3.16 | 900 |
| Brown | `#795548` | white | `#a1887f` | `#6d4c41` | `#4e342e` | `#d7ccc8` | `#795548` | ok 6.55 | 500 |
| Grey | `#9e9e9e` | black | `#e0e0e0` | `#757575` | `#424242` | `#ffffff` | `#575757` | ok 7.23 | 600 |
| Blue Grey | `#607d8b` | white | `#90a4ae` | `#546e7a` | `#37474f` | `#cfd8dc` | `#607d8b` | **fails** 4.37 | 600 |

Notes:

- `Default` theme (`#00695c`) is Teal `700`; it is not in this table because it's
  a single fixed stop, not a full palette.
- Brown, Grey and Blue Grey have no canonical M2 accents; Angular Material
  synthesises `A100–A700` by reusing regular stops. Treat their `HUE 3` as a
  convention, not a spec value.
- The `500²` "baseDark" for the generator fallback is
  `floor(r·r/255), floor(g·g/255), floor(b·b/255)`.

---

## 7. Verification & sources

- **Ramps:** cross-verified byte-identical against two Angular Material sources
  (`v16.2.x` and current `main`), `src/material/core/m2/_palette.scss`;
  spot-checked on materialui.co.
- **Product usage:** `ui-ngx/src/app/shared/models/material.models.ts`
  (`materialColorPalette`), `ui-ngx/src/theme.scss` (`mat.m2-define-palette`),
  `ui-ngx/src/scss/constants.scss` (brand role colours), `ui-ngx/package.json`
  (`tinycolor2`, no generator dep). Negative code search (no
  `generatePalette`/`computeColors`/etc.) confirmed via authenticated
  `gh search code`.
- **Custom colours / no contrast recompute:** PE docs
  `thingsboard.io/docs/pe/user-guide/white-labeling/`; issue
  [#957](https://github.com/thingsboard/thingsboard/issues/957) (2018, closed —
  the "no recompute" behaviour could have changed since, but the CE theme still
  shows hand-authored ramps with no generation).
- **Generator recipe:** mcg / mbitson `ColorGeneratorCtrl.js` ("Constantin"
  mode), percentages verified line-for-line against source.
- **Caveat:** the PE white-label editor is closed-source; the role→stop mapping
  and the arbitrary-hex behaviour are inferred from the screenshot, the public CE
  theme, the docs, and #957 — strongly supported, not read from the editor code.

---

## Appendix — method

Colour distance is CIEDE2000 over sRGB→Lab. Contrast is WCAG 2.1 relative
luminance on `#ffffff`. "Current ink" reproduces `applyTheme()`: `500` for dark
primaries (luminance ≤ 0.6), `500 × 0.55` for light ones. The wash equivalence
composites `rgba(500,.12)` over white as `mix(white, 500, .12)`. The from-primary
faithfulness numbers come from testing five generators (mcg-Traditional,
mcg-Constantin, mix-white/black, HSL, OKLCH) against six stock ramps.
