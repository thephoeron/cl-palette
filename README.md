# cl-palette

A planned portable colour quantization and dithering library for Common
Lisp. It reduces a truecolour image to a small palette (median cut, octree,
Wu's method, k-means refinement, or a fixed palette) and maps every pixel to
it, with error-diffusion or ordered dithering, for GIF, PNG8, terminal and
other limited-colour output. It works on plain arrays, in pure ANSI Common
Lisp with no FFI, so any image library can use it; small optional adapters
connect it to opticl, imago and skippy.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach and assumptions.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> approved the
idea and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
