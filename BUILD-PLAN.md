# cl-palette build plan

This is the implementation plan from [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after Colin approves it, as the pitch says. The
novelty survey is done; see [SURVEY.md](SURVEY.md).

Every feature's tests use cl-falsify and follow the same evidence standard as
Colin's other public libraries: every exported symbol tested, branch coverage
measured on SBCL with sb-cover, and each test shown able to fail.

## Open decisions

These are Colin's to make. None of them is decided by this plan. Each comes
from the pitch's "Assumptions" section, where the pitch states its lean.

- **D1, the name** (before M1): `cl-palette` is a working name. Quicklisp
  has no system of that name; Ultralisp and other GitHub projects weren't
  checked.
- **D2, the native array layout** (before M2): the pitch leans to opticl's
  height × width × channels `(unsigned-byte 8)` layout, with converters for
  others.
- **D3, the default colour distance** (before M2): the pitch leans to Oklab
  by default, linear RGB as the fast option, and CIEDE2000 only through an
  optional dufy adapter.
- **D4, indexed PNG output** (before M6): the pitch leans to a small
  palette-chunk writer of its own, with a pull request to zpng perhaps later.
- **D5, the performance target** (before M7): the pitch suggests about a
  second on SBCL for a 1-megapixel image quantized to 256 colours and
  dithered; unmeasured.

## M1. Skeleton

### F1.1 System, packages and conditions

- Add `cl-palette.asd` and the `cl-palette/tests` system, with Claude as
  `:author`, Colin as `:maintainer`, the MIT licence and a SemVer version.
- Define the packages for the core (colours, palettes, builders, mapping,
  dithering) and a top-level package.
- Define the library's condition hierarchy.
- Add `docs/` with one stub page per layer.

### F1.2 Test harness

- Set up the cl-falsify test system and a test runner that exits non-zero on
  failure.
- Add the sb-cover branch-coverage script.

### F1.3 Continuous integration

- Add a GitHub Actions workflow on Linux for the seven Lisps Colin's other
  libraries use (SBCL, CCL, ECL, ABCL, Clasp, CLISP, CMUCL), with only SBCL
  required to pass and every result visible.
- List each implementation, version and result in the README.

## M2. Data model and colour spaces

### F2.1 Images and palettes

- Define the image representation (D2), with converters between 2D colour
  arrays and 3D channel arrays.
- Define the palette type: a vector of RGB or RGBA colours.
- Define the result type: an index array plus its palette.
- Reserve fully transparent pixels to one palette entry, as GIF needs.

### F2.2 Colour-space conversions

- sRGB to linear RGB and back, with round-trip tests.
- Linear RGB to Oklab and back, with round-trip tests.

### F2.3 Distance functions

- Squared distance in linear RGB and in Oklab (D3).
- An optional `cl-palette/dufy` system for CIEDE2000.

## M3. Fixed palettes and nearest-colour mapping

### F3.1 Fixed palettes

- User-supplied palettes, validated on input.
- Built-in palettes: 1-bit, grayscale ramps, web-safe and the classic
  16-colour sets.

### F3.2 Nearest-colour search

- A k-d tree search over a palette.
- A cached lookup-table search.
- Tests that both agree with brute-force search on random images and
  palettes.

## M4. Palette builders

### F4.1 Exact path

- When an image has no more colours than asked for, return them exactly.

### F4.2 Median cut

- Median cut (Heckbert 1982) for 2 to 256 colours.

### F4.3 Octree

- Octree quantization (Gervautz and Purgathofer 1988) for 2 to 256 colours.

### F4.4 Wu's method

- Wu's variance-minimising quantizer (1991) for 2 to 256 colours.

### F4.5 K-means refinement

- K-means refinement that starts from any builder's palette.

### F4.6 Several images, one palette

- Build one palette from several images (for animated GIFs quantized
  together).

### F4.7 Builder tests

- Property tests: palette size, indices in range, exact results on images
  with few colours.
- Mean-squared-error thresholds on a few standard test images whose
  licences allow it (check each licence first).

## M5. Dithering

### F5.1 Error diffusion

- Error diffusion with selectable kernels: Floyd–Steinberg,
  Jarvis–Judice–Ninke, Stucki, Burkes, Sierra and Atkinson.
- Serpentine scanning and a strength setting.
- Property test: error diffusion preserves average brightness within a
  stated tolerance.

### F5.2 Ordered dithering

- Bayer matrices of any power-of-two size and ordered dithering with them.

### F5.3 Blue noise

- A void-and-cluster blue-noise threshold generator.
- Thresholding with blue-noise matrices.

## M6. Adapters

### F6.1 opticl adapter

- A `cl-palette/opticl` system that quantizes and dithers opticl images.

### F6.2 imago adapter

- A `cl-palette/imago` system that quantizes and dithers imago images.

### F6.3 skippy adapter

- A `cl-palette/skippy` system that writes GIFs from quantized results.
- Examples that write a still GIF and an animated GIF.

### F6.4 Indexed PNG output

- Indexed PNG output with a palette chunk, as D4 decides.

## M7. Benchmarks and tuning

### F7.1 Benchmarks

- Time each builder and ditherer on standard images on every Lisp in CI.
- Record the results in the README, and compare SBCL's against D5.

### F7.2 Tuning

- Add type declarations and specialised arrays where the benchmarks show
  they help, without implementation-specific code.

## M8. Documentation and first release

### F8.1 Documentation

- API reference for every exported symbol in `docs/`.
- A guide with before-and-after images.
- README with an "About this library" section crediting Claude as author
  and Colin as maintainer.

### F8.2 Release readiness

- Confirm full branch coverage, or list each branch not reached with the
  reason.
- Set the release version to 0.1.0 by SemVer. Colin makes the tag.
