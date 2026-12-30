# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[SemVer](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-30

### Fixed
- The two low bits of the encapsulation options are the padding count — how many octets the
  payload needs after its end to reach the next four-octet boundary (XTypes 1.3 § 7.6.3.1.2).
  `Reader.new` refused any option but zero, and CycloneDDS writes the count in every sample
  (`00 01 00 02` for an 18-octet payload), so every sample from it failed with `InvalidOptions`.
  The reader now accepts a padding count and refuses any other option bit; `Writer.into_vec`
  sets the count as the clause asks, without padding the payload; `Reader.padding` and
  `PADDING_MASK` are public. Found against CycloneDDS 0.11 in the BloodDDS interoperability lab.

## [0.1.0] - 2026-12-29

### Added
- XCDR1 `Writer` and `Reader` (OMG DDS-XTypes 1.3 § 7.4): `CDR_BE`/`CDR_LE` encapsulation,
  alignment from the body start, `u8 i8 bool u16 i16 u32 i32 u64 i64`, bounded strings and
  sequence lengths in both representations.
- Validation before allocation on every read: bound, remaining bytes, terminator, interior
  NUL and UTF-8; typed `Error` with the stream offset.
- Tests: two hand-built 20-byte vectors (little- and big-endian), error vectors, the full
  truncation sweep, a struct with non-trivial alignment and a seeded round-trip property.
- Consumer example and package scaffold pinned to Blood 0.0.26.

[0.1.0]: https://github.com/mzet97/blood-cdr/releases/tag/v0.1.0
