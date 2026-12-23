# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.
- deflate `^0.2.0` is required.

## [0.9.1] - 2026-12-11

### Changed
- Requires mach 8 and builds against std 10.9.0 and deflate 0.1.4 (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8`, and the pins live in `mach.toml` as `pin`, where they were `dep/std` and `dep/deflate` gitlinks. `.gitmodules` is gone and `dep/` is ignored, so `mach dep pull .` realizes them. The API is unchanged.

## [0.9.0] - 2026-12-03

### Changed
- image builds with mach 7 and is imported by source path, `use image.lib.image`.
- PNG decodes through mach-deflate's inflate, zlib, adler32 and crc32, which left std in std 10. mach-deflate is a new dependency, selected by release, `^0.1.0`, and pinned at 0.1.0.
- std is selected by release, `^10.5.0`, and pinned at std 10.5.0, so the release reproduces from its tag.
- CI and CD run on mach 7.7.0, the oldest compiler std 10.5.0 accepts.

### Fixed
- Library archives are no longer all named `-target`, each overwriting the last.

## [0.8.0] - 2026-09-26

### Changed
- **Breaking: builds against std 9.0.0 and requires mach 6** (#58). `[dep.std]` moves from `^8.0` to `^9.0`, realized to v9.0.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.12` to `^6`, which std 9 requires. Resolution is flat, so a consumer of mach-image must move to std 9 and mach 6 with it.
- api: `codec.same_case` is `#[testing]`, since only tests use it, and `pngsuite_decodable` and `PNGSUITE_DECODABLE_COUNT` are no longer `pub` (#58). None of them is forwarded from the entry.
- test: tests are named with identifiers (`test subject__case`), as mach 6 requires, and pruned to the mach 6 test policy, from 79 to 39 (#58). Raster, signature, CRC and header checks the PngSuite corpus already covers are dropped, the per-category PngSuite geometry tests fold into the decode test, which now also checks each file's channel count, and related refusals fold into one test per subject. `tools/gen_pngsuite.py` changes to match and `src/pngsuite.mach` is regenerated.
- ci: the lib job seeds mach v6.0.0 until the family pin moves (briar-systems/.github#103), and `test/selections/verify.sh` matches declared tests to `mach test --list` by qualified name, which is what mach 6 lists (#58).

## [0.7.1] - 2026-09-25

### Changed
- chore: artifact entries move under `src/lib/` (#54), as across the family (briar-systems/.github#107). The library entry moves from `src/image.mach` to `src/lib/image.mach` and the test-only `tests` entry from `src/test/tests.mach` to `src/lib/tests.mach`. The entry's full module path is now `image.lib.image` where it was `image.image`. A bare `use image;` binds it as before, and every other module path (`image.png`, `image.format`, `image.codec`, ...) is unchanged. `mach test . --list` and `mach test . --lib tests --list` collect the same tests as before.

## [0.7.0] - 2026-09-25

### Changed
- **Breaking: builds against std 8.0.0 and requires mach 5.12** (#50). `[dep.std]` moves from `^6.0` to `^8.0`, realized to v8.0.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.9` to `^5.12`, which std 8 requires. Resolution is flat, so a consumer of mach-image must move to std 8 and mach 5.12 with it, and must rebuild anything that links std rather than only recompiling against the new sources. No source change was needed: nothing here calls `io.runtime.make`, reads `data.toml.Value` or uses `buffers.SecretSource`, the surfaces std 7 and 8 changed, and the only allocator it builds is `allocator.fixed`, which std 7's `align` change did not touch.
- test: the PngSuite corpus tests run under `mach test . --lib tests` (#50). mach 5.12 tests only the selected artifact's closure (briar-systems/mach#3813), and nothing the library exports reaches `src/pngsuite.mach`, so `mach test .` alone dropped its 10 tests. The test-only `[artifact.tests]` (entry `src/test/tests.mach`) reaches it, and `[artifact.image]` stays the default, so `mach build .` and `--all-targets` still build the library alone. `test/selections/verify.sh`, run by the CI verify hook, fails when a test declared under `src` is collected by neither run on any target.
- ci: the lib job seeds mach v5.12.0 until the family pin moves (briar-systems/.github#103), and runs the `--lib tests` selection in every profile (#50).

## [0.6.0] - 2026-09-19

### Changed
- build: std moves to 6.0.0, declared as `version = "^6.0"` with the committed `dep/std` gitlink (980386e) as the pin. std 6 gives the collections one ordering contract and reshapes `sort`, `heap`, `map`, `set`, `ct` and `buffers.open_account`; mach-image uses none of those, so no source changed. A std major moves every consumer's resolution, so this ships as a minor.
- manifest: `[project]` declares `mach = "^5.9"`, the family compiler seed. Building now needs mach 5.9.0 or later.

## [0.5.0] - 2026-09-19

### Changed
- build: std moves to 5.7.1, declared by range (`version = "^5.7.1"`) with the committed `dep/std` gitlink as the pin. A range is what a fresh `mach init` root declares, so an exact tag below it would conflict the day std tags 5.8.0. A root project pinning std 5.x overrides every dependency's std, so staying on std 4 broke under such a root. No source change was needed: the codecs use only `std.types`, `std.memory.raw_*`, `std.allocator`, `std.compress`, `std.crypto.hash` and `std.runtime`, none of which std 5 reshaped.
- manifest: `[project]` declares the compiler range `mach = "^5.5.2"`, so mach 5.3 and later stop warning about a missing range. `^5.5.2` is the floor std 5.7.1 itself requires, and mach 5.5.1 refuses the dependency closure. Building now needs mach 5.5.2 or later.
- ci: Release runs are serialized per tag, so a tag push GitHub delivers twice cannot publish twice.
- license: Copyright is attributed to Briar Systems LLC.
- ci: Releases run through the family workflow (`briar-systems/.github` `mach-release.yml`). Pushing a `v*` tag checks it against the manifest version and changelog, runs every CI leg, and publishes the GitHub release with the changelog section as notes.

## [0.4.1] - 2026-09-16

### Changed
- build: std moves to 4.0.0 (`tag/v4.0.0`), which needs mach 5.2.0 or later. No source changes were needed, since the codecs use none of the OS, io or table surface std 4 reworked.

### Fixed
- tools: `gen_pngsuite.py` pipes its output through `mach fmt -`, so a regenerated `src/pngsuite.mach` passes `mach fmt --check`. It needs a mach with `fmt -` (5.1.0 or later).

## [0.4.0] - 2026-09-16

### Added
- manifest: `linux-arm64` and `darwin-aarch64` targets, so the native aarch64 hosts build and test for themselves instead of falling back to linux-x86_64.
- format: `detect` recognizes the JPEG start-of-image marker, so `Format.jpeg`
  is a case detection can produce. JPEG is still not decoded.

### Changed
- build: std moves to 3.2.0 (`tag/v3.2.0`). No source changes were needed, since the codecs use none of the io surface std 3 reworked.
- ci: CI runs the family pipeline (`briar-systems/.github` `mach-lib.yml`) on the pinned, checksum-verified mach seed: debug and release build and test, `mach fmt --check` and an all-targets release build on x86_64-linux for pull requests into dev, plus native aarch64-linux, windows and darwin legs for pull requests into main. A `gate` job is the one required check. The PNG encoder golden check runs as its verify hook.
- build: Moved to Mach 5.0 and std 2.1. The manifest states every profile
  field, marks its defaults, and depends on `[dep.std]` pinned by the committed
  `dep/std` gitlink in place of `mach.lock`.
- codec: `DecodeStatus` and the `DECODE_*` codes are replaced by the
  `DecodeError` tag (`truncated`, `bad_magic`, `bad_header`,
  `short_buffer: usize`, `short_scratch: usize`, `unsupported`, `corrupt`).
  The buffer cases carry the bytes required. `decode_status_name` is now
  `decode_error_name`.
- codec: Encoders report the new `EncodeError` tag (`empty`, `too_large`,
  `channels`, `colorspace`, `short_buffer: usize`) with `encode_error_name`.
- codec: `image_byte_len(w, h) usize` returning 0 is now `opt[usize]`.
- format: The `FORMAT_*` constants are replaced by the `Format` tag.
  `format_name` takes a `Format`, and `detect` returns `opt[Format]`.
- qoi, tga, png: `*_info(src, len, out) DecodeStatus` is now
  `*_info(src, len) res[Image, DecodeError]`, and
  `*_decode(src, len, dst, dst_len, out) DecodeStatus` is now
  `*_decode(src, len, dst, dst_len) res[Image, DecodeError]`. `png_decode`
  keeps its scratch pair before the dropped `out`.
- qoi, tga, png: `png_scratch_len` returns `res[usize, DecodeError]`,
  `*_encode_bound` returns `res[usize, EncodeError]`, and `*_encode` returns
  `res[usize, EncodeError]` in place of a 0 sentinel.
- qoi, tga, png: Nil buffer and image arguments are caller contract violations
  under std's raw-memory rules instead of reported outcomes.

### Fixed
- image: `VERSION` reported 0.2.0 on the 0.3.0 release.

## [0.3.0] - 2026-08-09

### Added
- png: A PNG decoder. Chunk framing with the ordering and type rules enforced,
  scanline defiltering, Adam7 interlace, sub-byte sample depths, transparency
  keys including the narrow-key masking RGB needs, and IDAT inflated through
  `std.compress.zlib`. Checked against the PngSuite corpus plus property tests
  for the cases a corpus cannot reach.
- png: Deterministic, allocation-free RGBA8 encoding with filter-0 scanlines
  and stored DEFLATE blocks.
- codec: `DECODE_CORRUPT`, so an integrity failure is distinguishable from an
  unsupported format. A decoder that answers "no" the same way for both leaves
  a caller unable to tell a broken file from one it never handled.
- format: PNG is detected by signature, and the format matrix is documented.

### Changed
- manifest: Re-touched to RFC-exact totality per mach#1964/mach#1979.

## [0.2.0] - 2026-07-07

Overhauls the build manifest to comply with the v2 build system schema.

### Changed
- manifest: Migrated manifest to v2 schema (`[artifact.image]`).
- deps: Renamed the `mach-std` dependency section from `[deps.X]` to `[dep.X]`.

## [0.1.0] - 2025-11-15

### Added
- Initial release of mach-image.
