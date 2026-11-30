# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.6] - 2026-11-30

### Fixed

- Python wheels and locked CLI builds now use toml 1.2.3 when loading
  language configurations. This fixes a stack overflow on malformed TOML
  and applies the parser's recursion limit to keys.

### Changed

- Updated anyhow to 1.0.105 and env_logger to 0.11.12 in Cargo.lock.
- Updated the coverage workflow's install-action and the Python development
  dependency types-setuptools.

## [0.4.5] - 2026-11-24

### Fixed

- Python wheels and locked CLI builds now use regex 1.13.2 for language rules.
  This includes an upstream fix for incorrect match offsets when alternatives
  start with the same repetition ([rust-lang/regex#1400](https://github.com/rust-lang/regex/issues/1400)).

### Changed

- Updated the release lockfile to smallvec 1.16.6 and toml 1.2.1.
- Updated Ruff to 0.17.6, install-action to 2.90.6, and setup-uv to 10.4.0.

## [0.4.4] - 2026-11-15

### Fixed

- Updated the Python wheels to encoding_rs 0.8.44, including upstream fixes
  for ISO-2022-JP decoding at output-buffer boundaries, small-buffer decoding
  after possible BOM bytes, maximum buffer-length queries, and a size-computation
  panic on 32-bit targets.

### Changed

- Updated toml and toml_writer to 1.2.0 and log to 0.4.35 in the release lockfile.
- Updated Ruff, types-setuptools, and the coverage workflow's install-action.
- Moved macOS release wheel builds to the supported macos-15 runner after
  GitHub retired macos-14.
- The public API, Rust 1.88 minimum, Python 3.10 minimum, and CPython stable
  ABI (`abi3-py310`) are unchanged.

## [0.4.3] - 2026-11-02

### Security

- The Python wheels and locked CLI builds now use crossbeam-epoch 0.9.21
  through Rayon. Version 0.4.2 locked 0.9.18, which could dereference an
  invalid pointer when formatting it. See
  [RUSTSEC-2026-0204](https://rustsec.org/advisories/RUSTSEC-2026-0204.html).

### Fixed

- The Python `benchmark` extra now requires pytest-benchmark 5.3.1 or later
  in the 5.x series so benchmarks can run with pytest 9.2.

### Changed

- Updated smallvec to 1.16.4 in the release lockfile and refreshed Python
  development tools and GitHub Actions dependencies.

## [0.4.2] - 2026-10-19

### Fixed

- Updated the Python wheels to PyO3 0.30.1, including upstream fixes for
  garbage collection of Python classes and Python function call behavior.
  Removed the redundant `skip_from_py_object` option, which is now the default.
- Updated TOML handling to 1.1.8, including fixes since 0.4.1 for duplicate-key
  validation when deserializing tables and key encoding during serialization.

### Changed

- Updated serde_json to 1.0.154 and smallvec to 1.16.3 in the release lockfile.
- Updated proptest to 1.12.0, Ruff to 0.17.1, and other Python development/test
  tooling and GitHub Actions dependencies.
- The public API, Rust 1.88 minimum, Python 3.10 minimum, and CPython stable
  ABI (`abi3-py310`) are unchanged.

## [0.4.1] - 2026-10-05

### Fixed

- Updated the Python wheels to PyO3 0.29.3, including upstream fixes for
  crashes during interpreter finalization and class attribute initialization,
  and fixes to FFI bindings and Windows linking.

### Changed

- Updated smallvec to 1.16.2, encoding_rs to 0.8.42, and thiserror to 2.0.21
  in the release dependency lockfile.
- Updated Python development/test tooling and GitHub Actions dependencies.
- The public API, Rust 1.88 minimum, Python 3.10 minimum, and CPython stable
  ABI (`abi3-py310`) are unchanged.

## [0.4.0] - 2026-09-14

### Changed

- **Breaking**: the workspace minimum supported Rust version (MSRV) is now 1.88
  to support encoding_rs 0.8.41. Prebuilt Python wheels still require only
  CPython 3.10 or later; the public API and stable ABI are unchanged.
- Updated encoding_rs from 0.8.35 to 0.8.41, including upstream fixes for
  streaming decoder buffer boundaries and panic safety, plus ASCII decoding
  optimizations.
- Updated toml to 1.1.6 for reduced parsing allocations, along with the
  dependency maintenance accumulated since 0.3.0.
- Updated Python development/test tooling and GitHub Actions dependencies.

## [0.3.0] - 2026-08-10

This release raises the supported toolchain baselines, resolves two PyO3
security advisories, and hardens the large-file and release workflows. The
public Rust API and the CPython 3.10 stable ABI (`abi3-py310`) remain unchanged.

### Changed

- **Breaking**: the workspace minimum supported Rust version (MSRV) is now 1.86
- Updated the Python bindings from PyO3 0.27 to 0.29.2 while retaining the
  CPython 3.10 stable ABI for published wheels
- **Breaking**: the Python package now requires Python 3.10 or later. Published wheels use
  the CPython 3.10 stable ABI and are tested through Python 3.14
- Updated the Python development and test toolchain to current releases, including
  pytest 9, pytest-cov 7, pytest-benchmark 5, Ruff 0.15, mypy 2.2, and maturin 1.14
- **Breaking**: `SentenceSplitter.iter_split()` now exposes the documented
  `preserve_whitespace` keyword instead of the unintended private-looking
  `_preserve_whitespace` spelling
- Explicit parallel modes now select the available worker count rather than
  falling back to adaptive execution. This applies to the CLI `--parallel`
  option and the Python `parallel=True` compatibility alias
- Clarified that CLI `--stream` and Python `streaming=True` retain the complete
  input; use Python `split_large_file()` for incremental file input

### Fixed

- `SentenceSplitter.iter_split()` now retains custom language configuration and
  execution settings, and applies `preserve_whitespace` consistently with
  `split()` and detailed sentence results
- Whitespace-only trailing input is no longer returned as an extra sentence
- `split_large_file()` now accepts path-like objects and preserves every
  sentence across real chunk boundaries, exact EOF/overlap boundaries, and
  oversized unterminated regions
- Non-UTF-8 incremental input now uses a stateful decoder, preventing multibyte
  characters such as Shift_JIS text from being corrupted when split across a
  read boundary
- The release workflow now validates the tag, manifests, lockfile, and
  CHANGELOG; builds all packages and wheels before the first registry write;
  and only creates the GitHub Release after crates.io and PyPI succeed

### Performance

- Large-file carry-over grows geometrically and buffered sentences use a queue,
  avoiding quadratic rescanning and front-removal costs without changing
  sentence boundaries

### Security

- Updated PyO3 to 0.29.2, addressing GHSA-36hh-v3qg-5jq4 (out-of-bounds reads
  in `PyList`/`PyTuple` iterator `nth`/`nth_back`) and GHSA-chgr-c6px-7xpp
  (a missing `Sync` bound in `PyCFunction::new_closure`)
- Require pytest 9.0.3 or later for test and benchmark environments, addressing
  CVE-2025-71176 (GHSA-6w46-j5rx-g56g)

## [0.2.0] - 2026-07-07

### Added

- **Sequential equivalence is now guaranteed**: processing with any chunk size and thread count produces exactly the same boundaries as processing the whole text sequentially. Boundary decisions and enclosure-suppression decisions whose context crosses a chunk edge are deferred and resolved with the neighboring chunk's context (the "pending" mechanism of the deferred-judgment pipeline), closing the known v0.1.2 limitation at chunk edges. The guarantee is enforced by chunk-invariance property tests that run without ignores
- `SentenceProcessor::with_language_config(config, &LanguageConfig)` creates a processor from a custom language configuration, and `LanguageConfig::from_file(path, code_override)` loads one from an external TOML file
- `sakurs_core::api::language_config` exposes the TOML configuration schema types for constructing configurations programmatically

### Changed

- **Breaking**: the public Rust API is now the `api` module re-exported at the crate root: `SentenceProcessor`, `Config`/`ConfigBuilder`, `Input`, `Output`, `Boundary`, `Language`, `LanguageConfig`, `ProcessingMetadata`, `ProcessingStats`. The `application` and `domain` modules are private; `pub use domain::*` and the legacy root exports are gone. Migration:

  | v0.1.x | v0.2.0 |
  |---|---|
  | `SentenceProcessor::with_custom_rules(cfg, Arc<dyn LanguageRules>)` | `SentenceProcessor::with_language_config(cfg, &LanguageConfig)` |
  | `ConfigurableLanguageRules::from_file(path, code)` | `LanguageConfig::from_file(path, code)` |
  | `DeltaStackProcessor` / `ExecutionMode` / `ProcessorConfig` | use `SentenceProcessor` + `Config` (`threads`, `chunk_size`) |
  | `domain::language::config::LanguageConfig` | `sakurs_core::LanguageConfig` |
  | `Boundary.confidence` (always `1.0`) / `Boundary.context` (always `None`) | removed; `Boundary` is `{ offset, char_offset }` |
  | `ProcessingMetadata.memory_peak` (always `0`) | removed |
  | `Config.overlap_size` / `ConfigBuilder::overlap_size` | removed (a no-op since v0.1.2) |

- **Breaking**: the `LanguageRules` trait and its implementations (`ConfigurableLanguageRules`, rule modules, enclosure suppressors) are removed; TOML language configurations compiled by the core are the single way to define languages. The TOML schema itself is unchanged
- **Breaking**: `Config.parallel_threshold` / `ConfigBuilder::parallel_threshold` are removed — they did not influence execution in v0.1.x either; thread selection is driven by `Config.threads` and text size
- The CLI `validate` command now also compiles the configuration, catching rule-level problems (invalid regexes, rules whose context needs exceed the algorithm's judgment window) rather than only schema errors

### Fixed

- Boundary decisions no longer change at exact chunk edges (abbreviation lookahead, sentence starters, ellipsis context, decimals) — the class of failures pinned by the formerly-ignored `chunk_invariance` and `chunking_regressions` tests
- Enclosure suppression (e.g. apostrophes in contractions) is no longer guessed from truncated context at chunk edges, which previously corrupted quotation parity for the rest of the chunk
- Very small chunk sizes produce correct boundaries (Issue #102)
- Multi-character terminator patterns with multibyte characters (e.g. Japanese `！？`) are matched byte-correctly
- Ellipsis characters (`…`) now produce boundaries: in v0.1.x a byte-arithmetic quirk prevented single-character ellipsis patterns from ever completing, so `…`/`……` never ended a sentence. Each maximal ellipsis run now yields at most one boundary at its end, subject to the configured context rules (dot runs like `....` behave exactly as before). On 吾輩は猫である this adds 137 boundaries after `……` runs while every v0.1.2 boundary is preserved; English output on War and Peace is byte-identical to v0.1.2

### Performance

- Plain English, single thread: 12.3 → **252 MB/s** (~20×) at the core layer, 225 MB/s through the public API (measured on 50MB, Apple M2 Max); quote-heavy and abbreviation-heavy text reach ~70 MB/s on 1MB criterion benchmarks (from 7.4 / 3.1)
- Near-linear multithread scaling: 1.44 GB/s at 8 threads (71% efficiency) at the core layer; the parallel scan is followed by an O(chunks) prefix fold over aggregates and an embarrassingly parallel reduce
- Throughput no longer degrades as chunk size grows; chunking is zero-copy (borrowed slices), the scanner does constant work per character, abbreviation matching is a single backward trie walk, and suppression regexes run as one `RegexSet` pass over a stack buffer

## [0.1.2] - 2026-07-06

### Fixed

- **Chunked/parallel results now match single-chunk results** for enclosure
  tracking (#231). Previously, Japanese text larger than one chunk lost
  roughly half of all boundaries at default settings, and quote-heavy
  English lost up to 100% at smaller chunk sizes. Four root causes fixed:
  overlapping chunks double-counted enclosure deltas (chunks are now
  strictly contiguous), the tree-based prefix sum computed incorrect
  cumulative deltas for more than four chunks (replaced with a sequential
  scan), symmetric quotes decided open/close from chunk-local depth (now
  tracked by parity), and line-start suppression rules mistook every chunk
  start for a line start
- The final sentence boundary is no longer dropped when the text ends
  exactly at a terminator in multi-chunk mode (#231)
- Abbreviation lookup no longer mixes byte offsets and character indices;
  abbreviations after non-ASCII text (e.g. "Café note: Dr. Smith") are
  recognized again (#231)
- Terminator characters defined in TOML configurations are now actually
  evaluated during scanning; previously a hardcoded set was used and the
  single-character ellipsis `…` never reached the ellipsis rules (#231)
- Fixed a panic on multi-byte characters at the edges of the ellipsis
  exception window (`byte index N is not a char boundary`), trivially
  triggered by ordinary prose with accented characters (#236)
- Unbalanced enclosures no longer suppress the rest of the document (#237):
  the line-start `)` / `）` list-item suppression rules misfired on CJK
  characters and hard-wrapped prose (Aozora Bunko's 吾輩は猫である
  segmented into zero sentences; Project Gutenberg's War and Peace lost 94%
  of its boundaries), and closing delimiters without matching openers drove
  the depth negative, silencing everything after them. The rules were
  removed and negative depth no longer suppresses boundaries

### Changed

- `overlap_size` no longer affects processing: the delta-stack pipeline
  always uses strictly contiguous chunks, because overlapping chunks
  corrupt the prefix sum by construction. The setting is deprecated and
  will be removed in v0.2.0 (#231)
- Updated dependencies: thiserror 2.0, criterion 0.8, pyo3 0.27 (with
  migration off deprecated APIs), and assorted minor bumps (#235)

### Performance

- 35–110× faster at default settings (256KB chunks, single thread) compared
  to v0.1.1: plain English 0.18 → 12.3 MB/s, quote-heavy 0.07 → 7.4 MB/s,
  abbreviation-heavy 0.09 → 3.1 MB/s. Real texts reach 17–41 MB/s
  single-threaded and up to 94 MB/s with 8 threads (#231)
- Removed per-terminator full-chunk copies and re-decodes, reused the rayon
  thread pool across phases, and replaced a quadratic character-offset
  calculation in the output layer (#231)

### Known Issues

- Boundary decisions whose lookahead is cut exactly at a chunk edge (e.g.
  an abbreviation split as `Dr.`|`Smith` across chunks) can differ from
  single-chunk results at aggressive chunk sizes (16–64KB). Not observed at
  the default 256KB in testing. A structural fix ships with the v0.2.0
  scanner redesign
- Curly quotes (`“ ” ‘ ’`) are not tracked as enclosures in the English
  configuration, so terminators inside curly-quoted speech split sentences

## [0.1.1] - 2025-07-27

### Fixed
- Fixed artifact name collision in release workflow that prevented PyPI uploads
- Release workflow now properly handles all platform builds (Linux, macOS Intel/ARM, Windows)

### Changed
- Release workflow artifacts now include OS name to prevent naming conflicts

## [0.1.0] - 2025-07-27

### Added

- **Core Features**
  - High-performance sentence boundary detection using the Delta-Stack Monoid algorithm
  - Parallel text processing with configurable execution modes (sequential, parallel, adaptive)
  - Built-in support for English and Japanese languages
  - Cross-chunk boundary resolution for accurate sentence detection in parallel processing

- **Language System**
  - TOML-based configurable language rule system - add new languages without code changes
  - External language configuration support via CLI (`--language-config`) and API
  - Language validation and configuration generation tools (`validate`, `generate-config` commands)
  - Comprehensive language rules including:
    - Abbreviation detection with Trie-based lookup
    - Context-aware ellipsis handling
    - Nested enclosure tracking (quotes, parentheses, brackets)
    - Suppression patterns for contractions and special cases
    - Multi-character terminator patterns (e.g., "!?", "?!")

- **Python API (`sakurs`)**
  - Primary `split()` function for text segmentation
  - `SentenceSplitter` class with configurable parameters
  - Streaming support with `iter_split()` and `split_large_file()` for memory-efficient processing
  - Multiple input types: text, bytes, files, and file-like objects
  - Rich output with character offsets and processing metadata
  - Performance parameters: `chunk_kb`, `stream_chunk_mb`, threads, execution modes
  - NLTK-compatible whitespace handling with `preserve_whitespace` option

- **Command-Line Interface (`sakurs-cli`)**
  - Process multiple files with glob patterns
  - Stdin/stdout support for pipeline integration
  - Multiple output formats: text, JSON, Markdown
  - Performance tuning with `--chunk-kb` option (default 256KB)
  - Thread count configuration with `--threads`
  - Language aliases for convenience (e.g., 'en'/'eng', 'ja'/'jpn')
  - Progress bars for large file processing

- **Performance Features**
  - Adaptive execution mode that automatically selects optimal processing strategy
  - Configurable chunk sizes for different workload optimizations
  - Memory-efficient streaming for processing files larger than RAM
  - Zero runtime overhead with compile-time embedded language configurations
  - UTF-8 safe chunking ensuring valid boundaries

### Fixed

- Year abbreviation handling with apostrophes (e.g., '90s, '60s)
- Thread pool configuration initialization issues
- Character vs byte offset discrepancies in Python API
- Cross-chunk abbreviation detection (e.g., "U.S." split across chunks)
- Compound punctuation pattern handling ("!?", "?!")
- Symmetric quote processing using depth-based context determination

### Security

- No external runtime dependencies for language configurations
- Safe handling of untrusted text input with bounded memory usage
- UTF-8 validation at chunk boundaries

[Unreleased]: https://github.com/sog4be/sakurs/compare/v0.4.6...HEAD
[0.4.6]: https://github.com/sog4be/sakurs/releases/tag/v0.4.6
[0.4.5]: https://github.com/sog4be/sakurs/releases/tag/v0.4.5
[0.4.4]: https://github.com/sog4be/sakurs/releases/tag/v0.4.4
[0.4.3]: https://github.com/sog4be/sakurs/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/sog4be/sakurs/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/sog4be/sakurs/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/sog4be/sakurs/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/sog4be/sakurs/releases/tag/v0.3.0
[0.2.0]: https://github.com/sog4be/sakurs/releases/tag/v0.2.0
[0.1.0]: https://github.com/sog4be/sakurs/releases/tag/v0.1.0
