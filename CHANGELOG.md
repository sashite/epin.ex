# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-05

### Changed

- **Breaking**: requires `sashite_pin` 4.0, whose identifiers carry the
  Piece Name in `name` instead of `abbr` (`epin.pin.name`).
- **Breaking**: `Sashite.Epin.Parser.parse/1` returns the PIN component as a
  `Sashite.Pin.Identifier` struct under `:pin`, instead of a map of its
  attributes.
- Requires Elixir 1.16 or later.
- `CHANGELOG.md` is shipped in the Hex package and linked from the
  documentation, which points to the sources of the release.
- Dialyzer keeps its PLT in `priv/plts`, which Git ignores.

### Removed

- **Breaking**: the `Sashite.Epin.Constants` module. The parser inlines its
  values.

[2.0.0]: https://github.com/sashite/epin.ex/compare/v1.2.0...v2.0.0
