# Slate Store

> **SlateOS is a fork of [Raye Linux](https://github.com/Raye-Linux) 2.0.** This repository comes from [Raye-Linux/store](https://github.com/Raye-Linux/store), renamed and restyled for SlateOS (grey accent, SlateOS logo). Raye Linux's copyright notices and licences are kept as they were; SlateOS's own changes are under the same licences.

Apps for SlateOS in one place: Flatpak apps and system packages, with
screenshots, sizes, ratings and reviews, and a Library tab that keeps your
apps up to date. It also installs Windows programs that are known to work.

- `src/` the app (Qt 6, QML)
- `data/` the lists the Store ranks and curates with
- `windows/`, `runner/` Windows programs
- `tests/` the tests

## Build

    cmake -S . -B build -G Ninja -DBUILD_TESTING=ON
    cmake --build build

## Test

    ctest --test-dir build --output-on-failure

## License

GPL-3.0-or-later (`LICENSE`).

## Links

- Website: https://slateinside.com
- Discord: https://www.slateinside.com/discord (questions, bug reports, news)
