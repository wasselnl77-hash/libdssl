# libdssl

A native C implementation of DSSL, a style language. Turns DSSL into CSS. The language itself lives in [dssl](https://github.com/wasselnl77-hash/dssl).

Part of [FreeLFS](https://github.com/wasselnl77-hash/freelfs), an independent Linux distribution that ended in December 2026. This repository holds the code on its own,
with its history, for anyone who wants to use it or carry it on. The copy in the FreeLFS repository stays as it was in the last release.

## Build

Needs:

- a C compiler

```sh
make
make check
```

Builds in a clean Fedora 45 container. (Tested 2026-12-20.)

More in [README](README).

## State

Nobody maintains this full time. Issues and pull requests are welcome; if you want to take it over, open an issue.

## License

Apache License 2.0. Keep the [NOTICE](NOTICE) file if you redistribute it.
