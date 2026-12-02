<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarperZ9/build-color/main/docs/art/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/HarperZ9/build-color/main/docs/art/hero-light.svg" alt="build-color: Python color-science workbench: convert, adapt, appear, map, measure. Parallel rays pass through a lens drawn in fine lines, gather at a bright core and spread out past it." width="100%">
</picture>


# build-color

Color math for Python, with a command line and an optional desktop workbench.
Convert between sRGB, Oklab, CIELAB, JzAzBz, ICtCp and the wide-gamut RGB
spaces. Tone map HDR values with twelve operators, encode and decode PQ and HLG,
and compute CIECAM02 and CAM16 appearance. Grade differences with seven Delta E
metrics, adapt white points with nine methods, and write ICC display profiles
and `.cube` or CLF LUT files. The core needs only NumPy.

[![PyPI: 1.0.2](https://img.shields.io/badge/pypi-1.0.2-e6e1d6?style=flat-square&labelColor=1a1712)](https://pypi.org/project/build-color/)
[![CI](https://github.com/HarperZ9/build-color/actions/workflows/ci.yml/badge.svg)](https://github.com/HarperZ9/build-color/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/build-color/blob/main/LICENSE)
![python 3.10+](https://img.shields.io/badge/python-3.10%2B-e6e1d6?style=flat-square&labelColor=1a1712)

## Tools Are Philosophy

Color science bridges physical electromagnetic radiance (`380nm` to `780nm`), display transfer electronics, and human cone-opponent perception. When color transforms live inside opaque black-box plugins, subtle gamut clips, white-point mismatches, and non-invertible curves silently corrupt downstream images. `build-color` serves perceptual honesty and physical light/pigment metrology: every space conversion, chromatic adaptation matrix, appearance model, and HDR transfer curve is exposed as an explicit, readable NumPy function with measured machine-epsilon round-trip bounds, making checking cheaper than lying.

`build-color` is the Python color-science workbench within **[Zain Dana Harper](https://harperz9.github.io)'s** five-flagship [Sovereign Epistemics Stack](https://harperz9.github.io/):

- **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang):** Self-hosted Stage-2 zero-C compiler (`GAPS=0`), `0`-ULP deterministic math (`N105`), `N106` 5-backend Unified Shader IR, and `N107` Art-into-Code (`28.80 dB` PSNR).
- **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe):** Consolidated native spectral optics and perceptual color engine (`packages/colour/` and `colourmix`), `40/40` BLD shaders, and `600/600` 5-backend GPU shaders.
- **[RAW DX12 v7.1.0](https://github.com/HarperZ9/raw):** DirectX 12 physically based renderer (`583/583` runtime checks, `96/96` moving-camera DX12 pass).
- **[The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel):** Verification harnesses (`31` consolidated packages, `115/115` Three-Plate Oracle recall, `Data Forge` `283.7k` rows/s Merkle-sealed).
- **[The Commons / CMMNS v3.12.0](https://github.com/HarperZ9/cmmns):** Public proof corpus (`465,147` multimodal records) and RFC 6962 `cib-verify`.

## Quick start

```bash
pip install build-color
build-color info ff6030
build-color convert ff6030 --to oklab
build-color difference ff0000 00ff00 --metric all
build-color harmony ff6030 --scheme triadic
build-color adapt 0.4596,0.2985,0.0614 --from D65 --to D50
build-color spectrum --temp 6500
build-color icc --gamma 2.2 --output display.icc
```

`convert ff6030 --to oklab` prints `(0.6904, 0.1627, 0.1214)`. The `icc`
command writes a 2088-byte ICC v4.4 matrix and curve profile.

From Python:

```python
import numpy as np
from build_color.spaces import srgb_to_oklab
from build_color.tonemap import aces_filmic
from build_color.appearance import ciecam02_forward, ViewingConditions

srgb_to_oklab(np.array([0.8, 0.2, 0.1]))  # [0.557, 0.164, 0.102]
aces_filmic(np.array([0.18, 1.0, 4.0]))  # [0.267, 0.804, 0.973]

# CIECAM02 takes XYZ and the white on a 0 to 100 scale.
vc = ViewingConditions(white_point=np.array([95.05, 100.0, 108.88]), L_A=318.31, Y_b=20.0)
c = ciecam02_forward(np.array([19.01, 20.00, 21.78]), vc)
print(round(c.J, 2), round(c.C, 2), round(c.h, 1))  # 41.73 0.1 219.0
```

The desktop workbench is an optional extra:

```bash
pip install "build-color[gui]"
build-color gui
```

Verified scope and 1.0.2 implementation notes:

- The `difference` CLI subcommand prints five metrics (`CIE76`, `CIE94`, `CIEDE2000`, `CMC`, `HyAB`); JzAzBz and Oklab Delta E are exposed directly in `build_color.difference`.
- In release `1.0.2`, `build-color info` reports `775 nm` dominant wavelength for `#ff6030` (near `600 nm` analytical locus); use `build_color.spectral` directly for spectral locus queries.
- `build_color.icc` generates parametric ICC v4.4 matrix/TRC profiles from primaries, white point, and gamma; pair it with [calibrate-pro](https://github.com/HarperZ9/calibrate-pro) for physical i1Display3 USB measurement and DDC/CI hardware control.
- The workbench's Image Analyzer requires `Pillow` (`pip install Pillow`).
- Eleven of the twelve tone-mapping operators are strictly monotone non-decreasing across the tested domain; the Uchimura (Gran Turismo) curve exhibits a slight dip at its toe-to-shoulder handoff by formula definition.

## How it compares

- **[colour-science](https://www.colour-science.org/)** is the broad reference Python library covering spectral datasets, plotting, and historical color models. `build-color` provides a zero-bloat NumPy-only core focused on real-time rendering tone mappers (`ACES`, `AgX`, `Hable`, `PBR Neutral`), HDR transfer curves, ICC v4.4 / `.cube` / CLF authoring, an 8-command CLI, and an interactive desktop workbench.
- **[ColorAide](https://facelessuser.github.io/coloraide/)** is pure Python without NumPy, organized around CSS Color 4 objects. `build-color` vectorizes directly over NumPy arrays and includes PQ/HLG HDR transfer curves plus CIECAM02 and CAM16 appearance models.
- **[colorspacious](https://github.com/njsmith/colorspacious)** focuses specifically on CIECAM02, CAM02-UCS, and CVD matrices.
- **[OpenColorIO](https://opencolorio.org/)** executes studio configuration graphs across VFX hosts on CPU and GPU. `build-color` authors `.cube` (1D/3D) and ACES CLF LUTs that OpenColorIO, DaVinci Resolve, and game engines ingest directly.
- `colour-science` is BSD-3-Clause; `ColorAide` and `build-color` are MIT.

![Eight stages of taking one color out of sRGB and back: sRGB in, linearize, to XYZ, perceptual, adapt, appearance, invert, and measure. A hex triple is decoded to eight bits a channel, the sRGB transfer curve is undone, and a single three by three matrix carrying the primaries as columns lands the color in XYZ. From there it reaches the perceptual spaces, Oklab and CIELAB and JzAzBz and ICtCp among twenty-six named conversions in all. Chromatic adaptation moves the white point using any of nine matrices across seven illuminants, and the appearance models, CIECAM02 and CAM16, add viewing conditions: a white point, an adapting luminance, a background and a surround. Then the steps that carry an inverse run backwards, CIECAM02 and Oklab among them, and the result is measured against where it started. Round tripping sRGB to Oklab and back over a twenty-six cubed grid never moves a channel more than four times ten to the minus fourteen, and adapting D65 to D50 and back returns within three units in the last place for all nine matrices. Three outcomes: the round trip holds, the color is out of gamut, or the input was never a color.](docs/art/round-trip.svg)

## Features

### Color Spaces (15+)
sRGB, Linear RGB, XYZ, xyY, CIELAB, LCH, Oklab, Oklch, JzAzBz, JzCzhz, ICtCp, HSV, Display P3, BT.2020, Adobe RGB, ACEScg

### Tone Mapping (12 operators)
ACES (Narkowicz + Hill), AgX (neutral/punchy/golden), Reinhard (simple + extended), Hable/Uncharted 2, Lottes, Uchimura/Gran Turismo, PBR Neutral (Khronos glTF), BT.2390 EETF, BT.2446 Method A, custom knee function

### HDR Processing
PQ (ST.2084) encode/decode, HLG (BT.2100) encode/decode, BT.2390 EETF tone mapping, BT.2446 HDR-to-SDR

![Eight stages of taking scene light to a panel: scene light, encode, decode, check, tone map, gamut, display, and difference. Scene light is linear and unbounded, well above one. It is encoded with PQ, which covers ten thousand candela per square metre in a signal from zero to one, or with HLG over its own zero to one domain. Decoding returns the light that went in: PQ round trips to within three parts in ten to the thirteen relative across its full range, and HLG to within seven times ten to the minus sixteen absolute inside its domain. Tone mapping applies one of twelve operators, each a single call. Gamut mapping then clips, compresses, or reduces chroma in Oklab, and the result is re-encoded for the panel. Seven difference metrics grade what changed. Eleven of the twelve operators are monotone non-decreasing over the range tested, so a brighter sample never comes out darker than a dimmer one. The Gran Turismo curve is the exception and falls at the handoff between its toe and its shoulder. Three outcomes: displayable, compressed, or answered in absolute units.](docs/art/hdr-lane.svg)

### Color Appearance Models
CIECAM02 forward/inverse (machine-epsilon roundtrip), CAM16, CAM16-UCS uniform color space, hue quadrature

### Color Difference (7 metrics)
CIE76, CIE94 (graphics/textiles), CIEDE2000, CMC(l:c), JzAzBz Delta E, Oklab Delta E, HyAB

### Chromatic Adaptation (9 methods)
Bradford, CAT16, CAT02, Sharp, Von Kries, CMCCAT2000, Fairchild, Bianco-Schettini, XYZ Scaling

### Additional
- **Spectral utilities:** Planck blackbody, CIE 1931 CMFs (`380nm` to `780nm`), daylight illuminants, SPD-to-XYZ integration
- **ICC profiles:** Generate ICC v4.4 matrix/TRC display profiles from primaries, white point and gamma
- **CVD simulation:** Protanopia, deuteranopia, tritanopia (full-severity matrices from Machado et al. 2009, blended linearly for partial severity) and achromatopsia
- **LUT files:** Read and write `.cube` (1D and 3D) and ACES CLF, bake any transform into a 3D LUT, apply a LUT with trilinear interpolation
- **Image analysis:** Histograms, gamut coverage, dominant colors (k-means in Oklab), WCAG contrast checks, palette pairs confusable under CVD
- **Color naming:** Nearest of the 148 CSS named colors, measured in Oklab
- **Gamut mapping:** Clip, soft compression, Oklab chroma reduction
- **Color harmony:** Complementary, triadic, tetradic, analogous, split complementary, monochromatic, computed in Oklch

## GUI

A PyQt6 workbench with six pages:

- **Dashboard:** Library overview and shortcuts
- **Image Analyzer:** Load an image, see its metadata, gamut coverage and dominant colors (needs Pillow)
- **Color Inspector:** Enter a color, see it in every space with CVD previews and difference metrics
- **LUT Workshop:** Bake a tone mapping operator into a LUT, preview it, export it
- **Palette Studio:** Build harmony palettes, preview them under CVD, export CSS or JSON
- **Settings:** Preferences and keyboard shortcuts

```bash
pip install "build-color[gui]"
build-color gui
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `build-color` | Launch the GUI if it is installed, otherwise print help |
| `build-color info <color>` | Show color in all spaces + metadata |
| `build-color convert <color> --to <space>` | Convert between color spaces |
| `build-color difference <c1> <c2>` | Compute color difference |
| `build-color harmony <color> --scheme <type>` | Generate palette |
| `build-color adapt <xyz> --from D65 --to D50` | Chromatic adaptation |
| `build-color spectrum --temp <K>` | Blackbody spectral data |
| `build-color icc --gamma 2.2` | Create ICC profile |
| `build-color gui` | Launch GUI workbench |

## Installation & Developer Walkthrough

```bash
pip install build-color              # Core: NumPy only
pip install "build-color[gui]"       # Adds the PyQt6 workbench
```

From a source checkout, install the package with test dependencies and run the full verification and artwork invariant suite:

```bash
git clone https://github.com/HarperZ9/build-color.git
cd build-color
python -m pip install -e ".[all]" pytest
python tools/check_repo_art.py
python -m pytest -q
```

See [USAGE.md](USAGE.md) for the complete command and API reference and worked examples with expected output.

## Python API

```python
import numpy as np
from build_color.spaces import srgb_to_oklab, oklab_to_srgb
from build_color.tonemap import aces_filmic, pq_eotf
from build_color.difference import delta_e_2000
from build_color.adaptation import adapt, ILLUMINANTS
from build_color.appearance import ciecam02_forward, ViewingConditions

# Color space conversion
oklab = srgb_to_oklab(np.array([0.8, 0.2, 0.1]))

# Tone mapping
hdr = np.array([0.0, 0.18, 1.0, 4.0, 10.0])
sdr = aces_filmic(hdr)

# Color difference
lab1 = np.array([50.0, 25.0, -10.0])
lab2 = np.array([60.0, 20.0, -5.0])
de = delta_e_2000(lab1, lab2)

# Chromatic adaptation (adapt XYZ from D65 to D50)
d65 = ILLUMINANTS["D65"]
d50 = ILLUMINANTS["D50"]
xyz = np.array([0.4596, 0.2985, 0.0614])
adapted = adapt(xyz, d65, d50, method="cat16")

# CIECAM02 (published reference values assume XYZ on a 0 to 100 scale)
vc = ViewingConditions(white_point=d65 * 100)
appearance = ciecam02_forward(xyz * 100, vc)
print(f"J={appearance.J:.1f}, C={appearance.C:.1f}, h={appearance.h:.0f}")
```

## Architecture

```
build_color/
  spaces.py       15+ color space conversions
  tonemap.py      12 tone mapping operators + PQ/HLG
  appearance.py   CIECAM02, CAM16, CAM16-UCS
  difference.py   7 color difference metrics
  adaptation.py   9 chromatic adaptation methods
  spectral.py     Planck, CIE CMFs, daylight
  lut_io.py       .cube and CLF read/write, LUT baking
  image_analysis.py  Histograms, gamut coverage, dominant colors, WCAG
  naming.py       CSS color names
  icc.py          ICC v4 profile generation
  blindness.py    CVD simulation (4 types)
  gamut.py        Gamut mapping
  harmony.py      6 color harmony schemes
  cli.py          Command-line interface (8 subcommands)
  gui/            PyQt6 interactive workbench
```

![A table of twelve rows: what the workbench holds, how many of it there are, and which module the number is read from. Twenty-six named conversions in spaces.py move a color between two spaces: sRGB, linear RGB, XYZ, xyY, CIELAB, LCH, Oklab, Oklch, JzAzBz, JzCzhz, ICtCp and HSV. Five RGB gamuts carry matrix pairs instead, sRGB and Display P3 and BT.2020 and Adobe RGB and ACEScg. Twelve tone mapping operators sit in tonemap.OPERATORS, of which three answer in absolute units and can exceed one: BT.2390, the knee, and extended Reinhard. Nine chromatic adaptation matrices adapt D65 to D50 and back within three units in the last place. Seven illuminants, seven difference metrics, four colour vision deficiency types and six harmony schemes. CIECAM02 forward then inverse over seven hundred and twenty-nine sRGB colors stays under three times ten to the minus fifteen, and sRGB to Oklab and back over a twenty-six cubed grid stays under four times ten to the minus fourteen. The CIE 1931 colour matching functions carry eighty-one samples from three hundred and eighty to seven hundred and eighty nanometres. One hundred and forty-eight CSS colors back the naming lookup.](docs/art/numbers-table.svg)

## Ecosystem Integration & BuildLang v2.1.0 Migration Bridge

`build-color` serves as both the standalone Python color-science library powering [calibrate-pro](https://github.com/HarperZ9/calibrate-pro) and the direct Python specification bridge into **[BuildLang v2.1.0](https://github.com/HarperZ9/buildlang)** and **[The Playground / Superframe v2.1.0](https://github.com/HarperZ9/superframe)**:

- **Consolidated Native Color Engine (`Superframe`):** All core perceptual conversions, gamut compressors, Kubelka-Munk pigment mixing (`colourmix`), and `380nm-780nm` spectral optics pipelines are consolidated for zero-C native execution in `HarperZ9/superframe/packages/colour/`.
- **`0`-ULP Math, Unified Shaders & Art-into-Code (`BuildLang v2.1.0`):** Hot color and optical pipelines connect directly to `BuildLang v2.1.0`'s `N105` 7-domain `0`-ULP standard library (`15/15` exact kernels, `155.6x` faster than Python), `N106` 5-backend Unified Host-GPU Shader IR (`SPIR-V`, `WGSL`, `HLSL`, `GLSL`, `MSL`, `600/600` verified shaders in `Superframe`), and `N107` Art-into-Code perceptual synthesis (`28.80 dB` PSNR, `27.42x` compression in Oklab/BT.2020).
- **Transpiling Workflows with `BuildSDK` & `buildc port`:** Developers prototyping LUT bakes, HDR tone-mapping curves, or spectral integrations in `build_color` can port Python modules into deterministic zero-C native binaries or GPU shaders using `BuildSDK` and the `buildc port` 12-language transpiler, or pair `build_color` ICC/LUT outputs with `calibrate-pro`'s sensorless DDC/CI and i1Display3 USB metrology receipts.

## License

Build Color is open source under the OSI-approved MIT License.
Copyright (c) 2022-2026 Zain Dana Harper. See [LICENSE](LICENSE).

Built by **[Zain Dana Harper](https://harperz9.github.io)** in Seattle as part of the [Sovereign Epistemics Stack](https://harperz9.github.io/): [BuildLang v2.1.0](https://github.com/HarperZ9/buildlang) | [Superframe v2.1.0](https://github.com/HarperZ9/superframe) | [RAW DX12 v7.1.0](https://github.com/HarperZ9/raw) | [The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel) | [CMMNS v3.12.0](https://github.com/HarperZ9/cmmns).
