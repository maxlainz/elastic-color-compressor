# Elastic Color Compressor

An elastic color compressor for DaVinci Resolve, written as a single DCTL file.

![A lattice of colors bending toward the target as the strength rises](docs/img/warp.gif)

*A lattice of colors bending toward the target `#8E44AD` (ring) as the strength rises: the pull fades with distance, greys stay put, and the lattice bends but never folds. Computed by the DCTL; see [In pictures](#in-pictures).*

Pick a target color (a brand color, a product, a sky) and colors near it are pulled toward it in hue, saturation and lightness, like a color compressor, but with smooth elastic curves instead of a key. There are no masks or qualifiers: neighboring colors move together, so a gradient stays a gradient (no inversions, no steps, no banding), and an exposure ramp stays an exposure ramp. Work happens in Oklab.

The target is entered in a color picker as the **hex value the color must have in the delivered master**, so a brand hex can be pasted directly. In an ACES 2.0 pipeline the node computes, with the inverse ACES 2.0 Output Transform, the scene color that the Output Transform renders to that hex, and pulls colors toward it.

## Install

DCTL effects require **DaVinci Resolve Studio**. The color picker needs Resolve 19.1 or later.

1. Download `ElasticColorCompressor.dctl` from the [latest GitHub Release](https://github.com/maxlainz/elastic-color-compressor/releases/latest).
2. Copy it into Resolve's LUT folder (or a subfolder of it). In Resolve, *Project Settings > Color Management > Lookup Table > Open LUT Folder* opens it. Default locations:

   | OS | Path |
   |---|---|
   | macOS | `/Library/Application Support/Blackmagic Design/DaVinci Resolve/LUT` |
   | Windows | `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\LUT` |
   | Linux | `/opt/resolve/LUT` |

3. In Resolve, press *Update Lists* in the same Project Settings page, or restart Resolve. When you replace the file with a newer version, restart Resolve: a running Resolve keeps the version it has already compiled (seen in 21.1.2).
4. Use the **ResolveFX DCTL** plugin. On the Color page, add a node and open *OpenFX > ResolveFX Color > DCTL*, then pick `ElasticColorCompressor` in the plugin's DCTL list.

## Supported pipelines

The node supports exactly two pipelines, the two in which the target comes out as the hex in the delivered master. Set *Working Space* and *Target Output* as a pair:

| Pipeline | Working Space | Target Output | Delivered master |
|---|---|---|---|
| **ACES 2.0** (ACES color management, grading between IDT and Output Transform) | ACEScct (default; preferred) or ACEScc | ACES 2.0 SDR Rec.709 (default) | Rec.709, ACES 2.0 SDR 100-nit Output Transform, BT.1886 (gamma 2.4) display: OCIO display `Rec.1886 Rec.709 - Display`, view `ACES 2.0 - SDR 100 nits (Rec.709)` |
| | | ACES 2.0 SDR sRGB | sRGB (web), same Output Transform on the sRGB display: OCIO display `sRGB - Display`, same view |
| **No color management**, node output is the master | Rec.709 Gamma 2.4 | None - node code values | Rec.709 gamma 2.4, the node's code values as they are |
| | sRGB | None - node code values | sRGB, the node's code values as they are |

Any other combination is not supported: an ACES 2.0 option with a Rec.709 or sRGB working space, or *None* with ACEScct or ACEScc, gives a target that is not the hex. Other pipelines (DaVinci Wide Gamut / DaVinci Intermediate with Resolve's own tone mapping, ARRI LogC4 with an ARRI LUT, HDR outputs) are not supported either: their output transform is not the ACES 2.0 SDR one, so no setting gives the hex. Version 0.7.0 offered DaVinci Intermediate and ARRI LogC4 working spaces; they were removed in 0.8.0 for that reason.

The node cannot detect the space it receives; a wrong *Working Space* moves the wrong colors.

With the two ACES 2.0 options, the target is the scene color that the ACES 2.0 Output Transform renders to the hex, computed with the inverse Output Transform; it is converted to the working space like any pixel. With *None*, the hex is decoded with the working space's own transfer function and primaries.

## Quick start

1. **Set the target.** Click the *Target Color* swatch and paste the hex value (on macOS the hex field of the color dialog is in its RGB sliders panel). Set *Working Space* and *Target Output* to your pipeline (see [Supported pipelines](#supported-pipelines)).
2. **See the zone.** Turn on *Show Zone*: the picture becomes grey, white where hue and saturation are pulled and black where they are not (through an Output Transform the white shows as a light grey). Adjust *Zone Hue Range* and *Zone Sat Range* until the white covers the colors you want to pull, then turn it off. The zone does not depend on lightness: the shadow and the highlight of an object are pulled alike.
3. **Pull.** Raise *Hue Compress* first, then *Sat Compress*. *Luma Compress* is off by default: it pulls lightness toward the target's lightness and is the strongest move; *Zone Luma Range* sets how far in lightness it reaches and does nothing else.
4. **Blend.** Use *Mix* to back the whole effect off.

Always test with a continuous hue ramp and an exposure ramp as well as real footage: there must be no steps.

## Parameters

The controls are *Working Space*, **Target** (color and output), **Compress** (how hard each axis is pulled), **Zone** (which colors are pulled), then *Mix*, *Show Zone* and *Show Target*. Resolve lists a DCTL's controls by type, not in this order: sliders first, then checkboxes, then combo boxes, then the color.

| Control | Default | Range | What it does |
|---|---|---|---|
| Working Space | ACEScct | ACEScct, ACEScc, Rec.709 Gamma 2.4, sRGB | Input and output space. Only changes the conversion to and from Oklab. See [Supported pipelines](#supported-pipelines). |
| **Target Color** | #003087 | color picker | The color others are pulled toward, as the hex it must have in the delivered master. |
| **Target Output** | ACES 2.0 SDR Rec.709 | ACES 2.0 SDR Rec.709, ACES 2.0 SDR sRGB, None - node code values | What the hex is: display code values of the ACES 2.0 SDR 100-nit Output Transform (Rec.709 BT.1886 or sRGB display), or code values in the working space. See [Supported pipelines](#supported-pipelines). |
| **Hue Compress** | 0.5 | 0-0.99 | How strongly hue is pulled toward the target hue. |
| **Sat Compress** | 0.3 | 0-0.99 | How strongly saturation is pulled toward the target's saturation. |
| **Luma Compress** | 0 | 0-0.99 | How strongly Oklab lightness is pulled toward the target's lightness. |
| **Zone Hue Range deg** | 25 | 3-120 | Width of the zone around the target hue. Wider = more hues pulled, gentler per hue. |
| **Zone Sat Range** | 0.7 | 0.1-3 | Width of the zone around the target saturation, in natural-log units of chroma / lightness (0.7 = roughly half to double). |
| **Zone Luma Range** | 0.25 | 0.02-1 | How far in lightness (Oklab L) around the target *Luma Compress* reaches. It shapes the luma pull only: hue and saturation are pulled at every lightness. |
| Mix | 1.0 | 0-1 | Scales all three strengths. Mix 0 returns the input. |
| Show Zone | off | checkbox | Replaces the picture with the **zone** as a grey image: white at the target's hue and saturation, black where hue and saturation are not pulled. For setting the hue and saturation ranges only. |
| Show Target | off | checkbox | Fills the whole frame with the target color, in the working space. Through the Output Transform it shows the color the target renders to: use it to check the delivered hex (see below). |

Compress 0.99 is the maximum: at 1.0 the curve would flatten to a step and posterize.

## Certifying the brand color

With *Target Output* on an ACES 2.0 option, a pixel of exactly the target color renders to the hex: the target is the scene value that the ACES 2.0 SDR 100-nit Output Transform turns into the hex (`tools/verify.py` checks this against OpenColorIO 2.6 over an 8-bit grid of the cube and typical brand colors: within 0.08/255, so the 8-bit code is the hex, except the two regions listed in [Limitations](#limitations)). The compressor only pulls colors *toward* the target; it does not snap anything onto it. For the hex to come out in the master:

1. **The node must be the last grade before the Output Transform.** Any node after it (a look, a grade, a film emulation) moves the color again.
2. **Resolve's output must be the same transform:** ACES 2.0, SDR 100 nits, Rec.709 limiting primaries, with the Rec.709 BT.1886 (gamma 2.4) display for *ACES 2.0 SDR Rec.709* or the sRGB display for *ACES 2.0 SDR sRGB*. HDR outputs are not implemented: with an HDR output the target is still the scene color defined by the SDR transform, which renders to a different value in HDR.
3. **Check the result in Resolve.** Turn on *Show Target*: the frame becomes the target color, through the rest of the pipeline. Render it in the delivery format and read the code values of the file (or Resolve's color picker / a scope on the output). They should be the hex. That render is the final check; the numerical tests do not replace it. Turn *Show Target* off again. (Checked in DaVinci Resolve Studio 21.1.2 on macOS with 16-bit renders of 19 colors: the sRGB display returns every hex; the Rec.709 BT.1886 display returns every hex except the two with a channel at code 1, see [Limitations](#limitations).)

## Compared with Resolve's Color Compressor

DaVinci Resolve Studio ships a ResolveFX *Color Compressor* with similar controls (Target Color, Compress Hue / Saturation / Luminance). According to the Resolve manual (*Resolve FX Color* chapter), it moves the hue, saturation and luminance of every pixel toward the target by a fixed fraction: 0.5 is halfway, 1.0 makes every color identical to the target. It is a contrast reduction of each channel around the target as pivot, applied to the whole frame, and the manual recommends isolating the object with a qualifier or window first. That design has consequences this DCTL avoids:

| | Resolve Color Compressor | Elastic Color Compressor |
|---|---|---|
| Which colors move | All of them by the same fraction; a qualifier or window limits it | Only colors near the target, fading smoothly with distance: no key needed |
| Edges | The qualifier's edge: inside moves, outside does not, so a gradient across it gets a step | No key, no edge (see the comparison animation in [In pictures](#in-pictures)) |
| Hue | A fixed fraction toward the target cannot be continuous all around the hue circle: it must break at the hue opposite the target | Periodic attractor: smooth all around the circle, verified monotonic |
| Greys | Saturation moves toward the target's, so greys inside the selection take on color | Greys never move |
| Target | Picked in the timeline's color space | The hex as delivered: exact through the ACES 2.0 SDR Output Transform |
| Strength 1.0 | Every color becomes the target: texture is lost | Capped at 0.99: colors bunch toward the target but keep their order and texture |

The fraction-toward-the-target behavior and the qualifier recommendation are from the manual; the hue and grey consequences follow from that behavior, not from measurements of Resolve's plugin.

## How it works

### In pictures

Every effect shown here (and in the animation at the top) is computed by the DCTL itself, run in its sRGB working space with *Target Output* `None - node code values`, so code values are shown directly as sRGB, with the target `#8E44AD`. Regenerate with `python3 tools/make_figures.py`.

![The same lattice under this DCTL and under a hard qualifier with a hue shift](docs/img/vs-key.gif)

The same lattice side by side with a plain model of a hard key plus a hue shift. The key moves only what is inside it, so the lattice tears at its edge: in a picture, a gradient through that edge gets a step. It is the limiting case: a real qualifier has softness, which turns the tear into a steep but continuous bend.

![Pipeline: working space to Oklab, three one-axis steps, back](docs/img/pipeline.svg)

### Step by step

```
working space -> linear RGB -> XYZ (D65) -> Oklab (L, a, b) -> (L, h, s) with s = ln(C / L)
  1. luma        L -> L'   weight from hue and saturation
  2. hue         h -> h'   weight from saturation
  3. saturation  s -> s'   weight from the new hue h'
-> change in Oklab -> linear RGB (input + change) -> working space
```

Each axis uses the same attractor curve, with x the distance to the target in units of its range:

```
x' = x - strength * x * exp(-x^2 / 2)
```

It pulls hardest near the target and fades to the identity far from it. On the hue circle the periodic version `sin(d) * exp((cos d - 1) / w^2)` is used, so there is no seam at 180 degrees.

Saturation is measured as `s = ln(C / L)` (chroma relative to lightness) rather than chroma: hue and `s` do not change with exposure, so the color change is the same at every exposure and an exposure ramp comes out as an exposure ramp.

The result is applied as a **change** added to the input (not rebuilt from scratch): where nothing moves the change is exactly 0, and greys (chroma 0) never move.

## Design guarantees

These are the invariants the code is written and verified against (`tools/verify.py`):

- **No inversions, no folds.** Each step changes one coordinate with a curve whose slope is at least `1 - strength > 0`, weighted only by coordinates that step does not change. Each step is invertible, so the whole map is: neighboring colors never swap order. Verified as a positive Jacobian determinant over random settings across the full UI ranges, in every working space (away from the Oklab singular surfaces listed in [Limitations](#limitations)).
- **Exposure ramps stay exposure ramps.** Along `k * rgb` the output luminance strictly increases and the output chromaticity stays constant.
- **Greys never move**, whatever the target or strength.
- **The target is a fixed point**: a pixel of exactly the target color is not changed, for every *Target Output*.
- **Mix 0 and strengths 0 return the input**, bit for bit (with every strength at 0 the node returns its input unchanged). With the node active, colors far from the target carry only float32 rounding: `verify.py` measures exactly 0 on the C++ build, and a GPU may round the last bit (invisible; below one 16-bit code except next to display black on a gamma 2.4 display).
- **No hard masks.** Every weight is a smooth (C-infinity) field of the Oklab coordinates. The only branches are on UI parameters, the published transfer-function segments, and the `C > 0` guard of `atan2`.
- **The alpha channel passes through.**

## Limitations

- **The elastic curve also stretches.** What is compressed near the target is paid for further out: between about 1 and 3 ranges from the target, differences grow, by up to 45% at full strength (the slope peaks at `1 + 0.446 * strength`, 1.7 ranges away). With *Hue Compress* 0.99 and *Zone Hue Range* 25, hues about 43 degrees from the target are spread 44% wider. Keep the strength moderate when a color you care about (skin next to an orange target) sits just outside the zone.
- **Hue and saturation are pulled at every lightness.** A dark and a bright color of the same chromaticity move alike; that is what keeps exposure ramps intact. *Zone Luma Range* does not narrow it. Use a window to separate two objects that differ only in lightness.
- **Colors outside the spectral locus.** Oklab takes a cube root of three cone-like signals (LMS). A color for which one of them is zero or negative, which only happens outside the spectral locus (negative RGB values, such as clipped blue LEDs or lasers from a wide-gamut camera after the IDT), sits on a surface where the cube root has an infinite slope. The map is still one to one there, but not smooth: with a strong pull, a tiny difference across that surface comes out much larger, and where the *output* crosses it differences are flattened. Apply gamut compression before the node if such colors are inside the zone. Colors inside Rec.709 or sRGB never reach these surfaces.
- Per pixel: the node does not know what the target object is, only its color. Anything with a similar color is pulled too; narrow the ranges or use a window.
- The working space is chosen by hand; the node cannot detect the space of its input.
- Only ACES 2.0 SDR and unmanaged Rec.709 / sRGB pipelines are supported (see [Supported pipelines](#supported-pipelines)).
- The target is entered as display code values 0-1 of the chosen output: a color outside the Rec.709 / sRGB display gamut cannot be entered with the ACES 2.0 options.
- HDR output transforms are not implemented: the ACES 2.0 options define the target with the SDR 100-nit transform, whatever output is used.
- **A channel at code 1 on the Rec.709 BT.1886 display is below the noise floor of the Output Transform.** BT.1886 is a pure 2.4 power with an infinite slope at 0: code 1 is 1.7e-6 of white in linear light, and the Output Transform in Resolve differs from this inverse by up to about 5e-6 near the edge of the gamut. Measured in DaVinci Resolve 21.1.2, `#01F000` and `#01D05B` were delivered with red at 2 (2.4 and 1.8 before rounding). A channel at 0 is handled: the target is aimed slightly outside the display gamut on that channel (2e-5 of the largest channel), so that the Output Transform's own clamp returns 0 (without this `#003087` rendered to `#013087` and `#FFD100` to `#FFD101`; with it, 19 of 19 test colors keep their zero channels, at most 0.17 of a code before rounding). Channels below 12/255 on that display are certified in linear light (within 3e-5 of white). The sRGB display has a linear toe and is not affected: all 19 test colors, the two above included, were delivered exactly. Check such a color with *Show Target* before delivery.
- Colors within 3 codes of white, white excluded, miss the hex by up to 0.32/255 (the 8-bit code is still the hex): the tonescale is nearly flat at the top, and the inverse Output Transform, OpenColorIO's as well as this one, does not reach them.
- The official inverse Output Transform is approximate near the top of the gamut (up to 0.07/255, as in OpenColorIO). In a 10-bit master on the sRGB display, about 5 hex values in 10,000 land one 10-bit code away from the nearest code.
- ACEScc is not invertible below linear 0: the official encoding sends every linear value <= 0 to the floor -0.3584. A move that pushes a channel negative is flattened at the floor. ACEScct has a linear segment below 0 and does not have this problem: prefer ACEScct in ACES pipelines.
- Rec.709 Gamma 2.4 is a pure mirrored power: encoding has infinite slope at 0, so tiny linear values around black give visible codes. sRGB has a linear toe and does not suffer from it.
- Below Oklab L 0.01 (deep below black) saturation is measured against a lightness floor of 0.01.
- Far from the target the move fades smoothly but is not exactly zero until the kernels underflow; with the defaults a color of the opposite hue moves less than 1e-5 code values.
- Always verify by eye: no numerical test replaces looking at real footage and ramps on a monitor.

## Development

```
python3 tools/verify.py            # must end in ALL OK (requires numpy, opencolorio 2.6 and a C++17 compiler)
python3 tools/gen_matrices.py      # prints the matrix blocks pasted into the DCTL (only if a primary, white or CAT changes)
python3 tools/gen_aces2_tables.py  # prints the ACES 2.0 constants and tables pasted into the DCTL
python3 tools/make_figures.py      # regenerates the README figures in docs/img/ (also requires Pillow)
```

- `tools/verify.py` compiles the DCTL itself as C++ through a small prelude that maps the DCTL built-ins to `<cmath>`, once in float32 and once in float64, and runs every check on that code: UI spec, matrices, ACES 2.0 tables, transfer curves, identity, greys, target fixed point, exposure ramps, Jacobian determinant, Show Zone, and the ACES 2.0 certification of the target against OpenColorIO. There is no hand-written model to keep in sync. It runs in CI in a few seconds.
- `tools/gen_aces2_tables.py` is a port of the init code of the ACES 2.0 CTL (parameters, reach, cusp and upper hull gamma tables) for the SDR 100-nit Rec.709-limited transform. Its output is pasted into the DCTL; `verify.py` detects any mismatch.
- `tools/gen_matrices.py` derives each space's `RGB -> XYZ(D65)` matrix (primaries normalized per SMPTE RP 177 + Bradford) and the Oklab matrices. Its output is pasted into the DCTL; `verify.py` detects any mismatch.
- Gotchas of DCTL UI parameters: labels in `DEFINE_UI_PARAMS` must not contain parentheses or commas. `Resolve.ValidateDCTL` only parses the UI parameters, so a broken kernel can pass it (and it reports a wrong argument count for this file, which compiles and runs); real compilation happens when the node loads in Resolve.

See [docs/design-notes.md](docs/design-notes.md) for the reasoning behind the design choices.

## Contributing

Issues and pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-3.0-or-later. Copyright (C) 2026 Max Lainz. See [LICENSE](LICENSE).
