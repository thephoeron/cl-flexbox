# cl-flexbox

A planned portable, toolkit-independent flexbox layout engine for Common
Lisp: it takes a tree of boxes with flexbox styles and returns a position
and size for every box. It draws nothing and knows no toolkit; the host
(CAPI, McCLIM, a terminal library, a PDF writer, a game loop) supplies leaf
measurements and applies the computed frames. Conformance tests are planned
to come from browser-generated fixtures, translated from Taffy's.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach, assumptions and implementation plan.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## About this library

The pitch and survey were written by Claude (Anthropic). "the Phoeron"
Colin J.E. Lupton <thephoeron@protonmail.com> approved the idea and
maintains the project.

## License

MIT. See [LICENSE](LICENSE).
