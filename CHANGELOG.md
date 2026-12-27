Change Log
==========

All notable changes to *Zsh Quiet-Accept-Line* will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).


## [Unreleased]
- Remove the second pager shortcut and its `ZLE_QAL_PAGER_KEY2` configuration. The apparent different bindings `\e^\C-M` and `^[^M` both resolve to `Esc Enter`, causing a collision with `quiet-accept-line` when configured with `^[^M`.


## [0.4.0] - 2025-10-30
Release from [#5]
- Introduce help


## [0.3.0] - 2025-10-29
Release from [#4]
- Introduce a new command `history-ignore-accept-line`
- Refresh CI configuration

## [0.2.0] - 2024-10-28
Release from [#3]
- Introduce two new commands: `pager-accept-line` and `compact-accept-line`
- Do nothing if no command typed
- Migration to github Actions for CI

[#5]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/pull/5
[#4]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/pull/4
[#3]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/pull/3

[unreleased]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/AdrieanKhisbe/zsh-quiet-accept-line/compare/v0.1.0...v0.1.1
