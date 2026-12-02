# Design notes

Why the compressor is built the way it is. These choices are settled; change them only with a measured reason.

## Three one-axis steps instead of one 3D pull

Pulling a color toward a target in 3D at once (for example moving `(L, a, b)` a fraction of the way toward the target with a weight that depends on the distance) can fold: two neighboring colors can cross. Splitting the move into three steps, each changing **one** coordinate with a strictly increasing curve and weighted only by coordinates that step leaves alone, makes every step a triangular, invertible map. The composition of invertible maps is invertible, so the whole map cannot fold. The order is luma, then hue (weight from saturation), then saturation (weight from the **new** hue): the last step reads the hue the previous step produced, never the old one, so it never reads a coordinate that has already moved under it.

## Saturation as ln(C / L)

Chroma alone changes with exposure: a darker version of the same color has lower chroma. Measuring saturation as `s = ln(C / L)` makes hue and `s` invariant under exposure (scaling linear RGB), so steps 2 and 3 see the same input along an exposure ramp and apply the same change. The luma step only moves `L` with a monotonic curve. The result: an exposure ramp comes out as an exposure ramp, with strictly increasing luminance and constant chromaticity. The logarithm also makes the saturation distance symmetric: half and double the target saturation are equally far.

## The attractor curve

`x' = x - strength * x * exp(-x^2 / 2)` has slope `1 - strength * (1 - x^2) * exp(-x^2 / 2)`, which is at least `1 - strength` (the minimum is at `x = 0`). With strength clamped to 0.99 the slope is always >= 0.01 > 0: the curve is strictly increasing and never posterizes. It is C-infinity, 0 at the target, and fades to the identity far away. The price of compressing near the target is stretching further out: the slope exceeds 1 beyond one range and peaks at `1 + 2 e^(-3/2) * strength = 1 + 0.446 * strength` at `x = sqrt(3)`. Any local attractor has this (the slope minus 1 integrates to 0); a wider tail would lower the peak but reach further. On the hue circle the periodic analogue `d - strength * sin(d) * exp((cos d - 1) / w^2)` has the same lower bound.

## The grey axis shear

With the published Oklab matrices, a neutral RGB does not land exactly on `a = b = 0`: it lands on `(a, b) = L * (NEUTRAL_A, NEUTRAL_B)`, about 1e-4 of L (Oklab's M1 is defined for a D65 white that differs in the last digits). Measuring `a` and `b` from that axis makes chroma exactly 0 on greys, so greys never move. The axis is the same in every working space to 1e-9, because every space is adapted to D65.

## Change added to the input

The output is `input + change`, with the change computed in Oklab and carried back through linear maps (the cube is taken as a difference of cubes, `p1^3 - p0^3 = dp (p1^2 + p1 p0 + p0^2)`). Where nothing moves the change is exactly 0, so the round trip error of the Oklab matrices never reaches untouched pixels, and bright pixels do not lose precision to cancellation.

## A channel at 0 is aimed outside the gamut

A hex with a channel at 0 lies on the edge of the display gamut. The forward Output Transform reaches that edge only to its float32 noise, 3e-7 to 2e-6 of white in linear light, and on a pure 2.4 power display that is 0.5 to 1.2 codes: measured in Resolve 21.1.2, four of nine test hex values came out with the zero channel at 1, the default `#003087` among them (version 0.6.0 measures the same). Before inverting, such a channel is therefore set to `-2e-5` times the largest channel instead of 0. The target then lies just outside the gamut, the forward transform lands below 0, and its final clamp returns exactly 0. The size is relative because an absolute offset destroys near-black targets, where it is as large as the color itself; 2e-5 is several times the largest error measured in Resolve, and small enough that the other channels keep their codes. With it, the zero channels of 19 test colors came out at most 0.17 of a code. A channel at code 1 (1.7e-6 of white) is not helped: it is a real value below the same noise, and came out at 2.

## The zone is hue and saturation only

Steps 2 and 3 read only hue and `s`, never lightness: that is what keeps chromaticity constant along an exposure ramp. So the zone that *Show Zone* displays is the product of the hue and saturation kernels, without the lightness kernel; *Zone Luma Range* belongs to the luma step alone. (Up to 0.6.0 the zone was written to the alpha channel with the lightness kernel included, which showed a zone narrower than the one the hue and saturation pulls act on, and Resolve used that alpha downstream.)

## Output in code values

The change is added twice: in linear light (`lin + change`), and then as `input codes + (encode(lin + change) - encode(lin))`. Where the change is 0 both encodes are the same number, so an untouched pixel comes back bit for bit, including values the transfer curve cannot round trip (ACEScc below its floor). Each step is written as its change (a product with its strength) and the rotation and scale of `(a, b)` as `factor - 1` terms, so nothing has to cancel. That is exact in IEEE arithmetic (the C++ build of `verify.py`), but not on a GPU: measured in Resolve on Metal, Mix 0 still differed from the disabled node in the last bit (up to 68/65535 in a channel next to display black on a gamma 2.4 display, 1/65535 elsewhere), while a pass-through DCTL did not. A GPU compiler may reorder float operations, so no arrangement of the arithmetic guarantees an exact 0. The guarantee for Mix 0 is therefore a branch on the UI values: with every strength at 0 the node returns its input.

## Where Oklab is not smooth

Oklab's cube root has an infinite slope at 0. A color with one LMS component at 0 (outside the spectral locus: reachable in DaVinci Wide Gamut and ARRI Wide Gamut 4, not inside Rec.709) sits on a surface where the map is still one to one but has an infinite slope, or a zero slope where the output crosses the surface. Fading the strength near that surface would need a weight that depends on the coordinates being moved, which is what the three-step structure forbids. It is documented as a limitation, and `verify.py` leaves those samples out of the Jacobian check by that criterion and reports how many.

## Mix scales the strengths

Mix multiplies the three strengths rather than blending output with input. Blending two invertible maps does not have to be invertible; scaling the strength keeps every slope >= `1 - strength * mix > 0`, so the guarantee holds at every Mix.

## Target as the delivered hex

Brand colors are specified as hex values, and a DCTL has no text field: the color picker is the only way to enter one by paste. In advertising the hex has to come out in the delivered master, not in the scene. Decoding the hex with the sRGB curve to a linear Rec.709 *scene* value (the first version) does not achieve that: in an ACES pipeline the node sits before the Output Transform, whose tone scale and gamut mapping change that value on the way to the display.

The target is therefore the scene value that the Output Transform renders to the hex: the hex is decoded with the display EOTF (BT.1886 gamma 2.4 or sRGB) and run through the **inverse** ACES 2.0 Output Transform (SDR 100 nits, Rec.709 limiting primaries, D65), giving ACES2065-1, then AP1 and XYZ (D65) like any pixel. Only the target goes through it; the pixels never do, so every guarantee of the compressor is unchanged. The *None* option decodes the hex in the working space itself, for timelines without color management where the node output is the master.

The official inverse is approximate where the gamut compressor's focus gain depends on J (above its analytical threshold, near the top of the gamut): rendering its result forward misses the hex by up to 0.07/255 (OpenColorIO's own inverse round trip). Version 0.6.0 removed that with one fixed-point step against the forward transform. It was dropped: 0.07/255 never changes an 8-bit code (measured over 47,000 hex values, the refined and the plain target give the same number of wrong 8-bit codes, all of them the BT.1886 zero-channel case, which the step does not fix), while the step tripled the cost of the target, and the target is computed per pixel because DCTL has no per-frame stage.

The tables (limiting-gamut cusps on a non-uniform hue grid, upper hull gamma, reach M) are built at init in the CTL with searches over thousands of transform evaluations. A DCTL has no init stage and would repeat that per pixel, so `tools/gen_aces2_tables.py` ports the CTL init code to numpy and its output is pasted verbatim as constant arrays (checked by `verify.py`, as for the matrices). One deliberate difference from the CTL: the upper hull gamma is interpolated with the normalised hue weight `(h - h_lo) / (h_hi - h_lo)`, as OpenColorIO 2.6 does; the CTL uses `h - h_lo`, and with it the forward transforms disagree by up to 0.1/255 near white-yellow. OpenColorIO is the ground truth of the certification in `verify.py`.

## Verification on the real code

`tools/verify.py` compiles the DCTL as C++ instead of checking a separate numpy model: a model copied by hand can drift from the code it checks. The float64 build (the same source with `float` defined as `double`) gives clean derivatives for the Jacobian determinant; the float32 build is what the GPU runs and is used for the identity and grey checks.
