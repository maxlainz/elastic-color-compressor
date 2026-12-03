# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The version of the DCTL is the version of the release; it is also stated in the header line `// Elastic Color Compressor X.Y.Z` of `dctl/ElasticColorCompressor.dctl`.

## [Unreleased]

## [0.8.0] - 2026-12-03

Only the pipelines in which the target is delivered as the hex remain: ACES 2.0 (ACEScct or ACEScc with an ACES 2.0 *Target Output*) and no color management (Rec.709 Gamma 2.4 or sRGB with *None*).

### Removed
- **Working spaces DaVinci Intermediate and ARRI LogC4.** Their pipelines end in an output transform other than ACES 2.0 SDR (Resolve's tone mapping, an ARRI LUT), so neither *Target Output* gave the hex there: the ACES 2.0 options assume a different output, and *None* reads the hex as log code values. **Saved grades:** *Working Space* is stored as a position in the list, so a grade saved with DaVinci Intermediate now opens as Rec.709 Gamma 2.4, one with ARRI LogC4 as sRGB, and one with Rec.709 Gamma 2.4 or sRGB points past the end of the list (what Resolve then selects was not checked). Set *Working Space* again on every saved grade that used anything but ACEScct or ACEScc.

### Documentation
- README: *Working spaces* replaced by *Supported pipelines*, a table of the two valid *Working Space* / *Target Output* pairs; every other combination is stated as unsupported. The *Target Output* tooltip names the pairs.

## [0.7.0] - 2026-12-02

Measured in DaVinci Resolve Studio 21.1.2 (macOS) with 16-bit renders: a hex with a channel at 0 now comes out with that channel at 0 on the Rec.709 BT.1886 display (0.6.0 delivered the default `#003087` as `#013087`), and Mix 0 is identical to the disabled node.

### Added
- *Show Zone*: replaces the picture with the hue and saturation zone as a grey image (white at the target), to set *Zone Hue Range* and *Zone Sat Range*.

### Changed
- **A hex with a channel at 0 keeps that channel at 0** on the Rec.709 BT.1886 display. The target is aimed 2e-5 of the largest channel outside the display gamut on that channel, so the Output Transform's clamp returns exactly 0. Measured in Resolve 21.1.2, version 0.6.0 delivers `#003087` as `#013087`, `#FFD100` as `#FFD101` and `#00A651` as `#01A651`; with this change 19 of 19 test colors keep their zero channels.
- **Untouched pixels come back bit for bit**: every step is computed as its change (a product with its strength) and the change is added to the input code values, so, in IEEE arithmetic, Mix 0, strengths 0 and far-away colors no longer carry the float32 round trip of the transfer curve (up to 2e-6), and ACEScc values below the floor pass through. On a GPU the last bit may still be rounded, so with every strength at 0 (Mix 0, or the three Compress at 0) the node returns its input as is.
- The target is the plain inverse ACES 2.0 Output Transform, without the refinement step against the forward transform: computing the target costs a third of what it did. The forward transform misses the hex by up to 0.07/255 instead of 0.016/255, which never changes an 8-bit code. The target moves by that amount relative to 0.6.0.
- `tools/verify.py`: the Jacobian check leaves out, by an explicit criterion, samples whose input or output has an Oklab LMS component at 0 (it used to re-measure them with a smaller step); certification tolerance 0.08/255.

### Removed
- **Output Zone Alpha**, replaced by *Show Zone*. The alpha channel now always passes through. Resolve used the plugin's alpha downstream, which changed the graded picture, and the alpha included the lightness kernel, so it showed a zone narrower than the one hue and saturation are pulled in. Saved grades lose that checkbox.

### Documentation
- Limitations: the stretch outside the zone (up to 45%), hue and saturation pulled at every lightness, colors outside the spectral locus (Oklab cube root), and channels at code 1 on the Rec.709 BT.1886 display, which are below the noise floor of the Output Transform and were delivered at 2 in Resolve. Resolve lists the controls by type, not in the order of the file.

## [0.6.0] - 2026-11-24

The target color now comes out as the exact hex in the delivered master. Checked in DaVinci Resolve Studio 21.1 (macOS): with *Show Target*, a render through the ACES 2.0 SDR Rec.709 Output Transform returns the hex exactly.

### Added
- Show Target: fills the frame with the target color in the working space, to check the delivered hex through the Output Transform.
- *Target Output* control, after *Target Color*: ACES 2.0 SDR Rec.709 (default), ACES 2.0 SDR sRGB, None - node code values. With the ACES 2.0 options the target is the scene color that the ACES 2.0 SDR 100-nit Output Transform (Rec.709 limiting primaries, D65) renders to the hex, computed with the inverse Output Transform plus one refinement step against the forward transform, so the hex comes out in the delivered master. *None* takes the hex as code values in the working space.
- `tools/gen_aces2_tables.py`: port of the ACES 2.0 CTL init code (parameters, reach, cusp and upper hull gamma tables) whose output is embedded in the DCTL.
- `tools/verify.py`: certification of the target against OpenColorIO 2.6 (hex -> target -> ACES 2.0 view = hex within 0.02/255 over an 8-bit grid and typical brand colors), the existing checks for every Target Output, and Target Output None against the plain decode. CI installs `opencolorio==2.6.0`.

### Changed
- Panel order: the Compress controls now come before the Zone ranges (Target, then how hard, then which colors). Saved 0.5.0 grades may need their Compress and Zone values set again.
- **The Target Color is no longer decoded as sRGB scene-linear.** Saved grades keep their hex but get the default *Target Output* (ACES 2.0 SDR Rec.709), which moves the target. The old behavior is reproduced exactly by the sRGB working space with *None*.

## [0.5.0] - 2026-11-24

Initial release.

### Added
- `ElasticColorCompressor.dctl`: elastic color compressor in Oklab for DaVinci Resolve. Pulls the hue, saturation and lightness of colors near a target color toward it in three invertible steps; no masks, no inversions, exposure ramps preserved.
- Target Color as an sRGB color picker, so a hex value can be pasted.
- Working spaces: ACEScct, ACEScc, DaVinci Intermediate, ARRI LogC4, Rec.709 Gamma 2.4 and sRGB. Input and output are in the same space.
- Controls, in panel order: Target Color; Zone Hue / Sat / Luma Range (which colors are pulled); Hue / Sat / Luma Compress (how hard); Mix; Output Zone Alpha.
- Zone weight output on the alpha channel (Output Zone Alpha, off by default), multiplied by the input alpha.
- `tools/verify.py`: compiles the DCTL as C++ and checks it numerically (UI spec, matrices, transfer curves, identity, greys, target fixed point, exposure ramps, Jacobian determinant, alpha), run in CI.
- `tools/gen_matrices.py`: derives the RGB to XYZ(D65) matrices of each working space and the Oklab matrices.

[Unreleased]: https://github.com/maxlainz/elastic-color-compressor/compare/v0.8.0...HEAD
[0.8.0]: https://github.com/maxlainz/elastic-color-compressor/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/maxlainz/elastic-color-compressor/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/maxlainz/elastic-color-compressor/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/maxlainz/elastic-color-compressor/releases/tag/v0.5.0
