# blood_cdr

CDR and XCDR serialization for [Blood](https://github.com/anomalyco/blood): byte-exact
readers and writers for the Common Data Representation used by DDS, RTPS and ROS 2
(OMG DDS-XTypes 1.3, § 7.4), written in pure Blood — `std` only, no C code, no FFI.

## Status

XCDR1 is implemented and tested (17 tests, including two hand-built 20-byte vectors and a
seeded property sweep). XCDR2 (DHEADER, EMHEADER, appendable and mutable types) is planned.
The package is pre-alpha: the API can change until 1.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-cdr@v0.1.1 --name blood_cdr
blood pkg lock
```

`--name blood_cdr` is needed because the repository name uses a dash and the package name an
underscore.

## Quick start

```blood
let w = blood_cdr.Writer.new(.LittleEndian)
w.write_i32(7)
w.write_string("abc", 8)?      // string<8>: length 4 counts the NUL
let bytes = w.into_vec()       // 00 01 00 00 07 00 00 00 04 00 00 00 61 62 63 00

let r = blood_cdr.Reader.new(bytes)?
let id = r.read_i32()?         // 7
let text = r.read_string(8)?   // "abc"
r.expect_end()?                // fails if bytes remain
```

## What it does

- **Encapsulation:** `CDR_BE` (`00 00 00 00`) and `CDR_LE` (`00 01 00 00`). Of the two option
  bytes only the padding count may be set — the two low bits say how many octets the payload
  needs after its end to reach the next four-octet boundary (XTypes 1.3 § 7.6.3.1.2); the
  writer sets them in `into_vec` and the reader hands them out as `Reader.padding()`.
  CycloneDDS writes them in every sample. Any other option bit fails
  `Error.InvalidOptions`; any other identifier (including the XCDR2 ones until that lands)
  fails `Error.UnknownRepresentation`.
- **Alignment:** every primitive is aligned to its size counted from the start of the body,
  after the four header bytes, exactly as XCDR1 prescribes.
- **Scalars:** `u8 i8 bool u16 i16 u32 i32 u64 i64` in both representations, sequence lengths
  (`write_sequence_len` / `read_sequence_len`), bounded strings.
- **Strings:** a CDR string is a 32-bit length that counts the terminating NUL, the UTF-8 bytes
  and the NUL. A reader validates *before allocating*: the length against the bound and the
  remaining bytes, the terminator, interior NULs and UTF-8, and only then builds the text.
- **Errors** carry the stream offset (`Truncated { at, needed }`, `BoundExceeded { at, len, bound }`,
  `UnterminatedString { at }`, `EmbeddedNul { at }`, `InvalidUtf8 { at }`,
  `InvalidLength { at, len }`, `UnknownRepresentation { at, id }`, `InvalidOptions { at, options }`,
  `TrailingBytes { at, count }`, `LengthTooLarge { len }`).

`Reader` borrows the caller's buffer; keep the buffer alive while reading.

## Not yet

- XCDR2 streams, `float`/`double` members, arrays and sequences as single calls (write the
  length with `write_sequence_len` and the elements yourself).
- No type discovery: this package only moves bytes.

## Development

Requires Linux x86-64 (x86-64-v3), Blood 0.0.26 (pinned in `workspace.blood`) and Clang 16+.

```sh
blood check
blood test
blood test --seeds 0:64
blood build blood_cdr_examples.main -o /tmp/cdr_example && /tmp/cdr_example
```

## License

MIT — see [LICENSE](LICENSE).
