# blood_cdr

CDR and XCDR serialization for [Blood](https://github.com/anomalyco/blood): byte-exact
readers and writers for the Common Data Representation used by DDS, RTPS and ROS 2
(OMG DDS-XTypes 1.3), written in pure Blood — `std` only, no C code, no FFI.

## Status

Pre-alpha, under construction. The package currently holds the scaffold; the XCDR1 codec
lands with the first tagged release, tested against hand-built byte vectors. Until then the
API will change without notice. See [CHANGELOG.md](CHANGELOG.md).

## Install

```sh
blood pkg add github:mzet97/blood-cdr@v0.1.0 --name blood_cdr
blood pkg lock
```

`--name blood_cdr` is needed because the repository name uses a dash and the package name an
underscore.

## Scope

- XCDR1: encapsulation identifiers (`CDR_LE` = `00 01 00 00`, `CDR_BE` = `00 00 00 00`),
  alignment measured from the start of the body, primitives, bounded strings, sequences,
  arrays and bounds.
- Validation before allocation: impossible lengths, short buffers, missing NUL terminator,
  unknown representation, value above the bound, invalid UTF-8.
- XCDR2 (DHEADER, EMHEADER, appendable and mutable types): planned.

## Development

Requires Blood 0.0.26 (pinned in `workspace.blood`) and Clang 16+.

```sh
blood check
blood test
blood build blood_cdr_examples.main -o /tmp/cdr_example && /tmp/cdr_example
```

## License

MIT — see [LICENSE](LICENSE).
