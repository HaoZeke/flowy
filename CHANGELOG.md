# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This project uses [*towncrier*](https://towncrier.readthedocs.io/) and the changes for the upcoming release can be found in <https://github.com/flowy-code/flowy/tree/main/docs/newsfragments/>.

<!-- towncrier release notes start -->

## [1.1.0](https://github.com/flowy-code/flowy/tree/v1.1.0) - 2026-12-17

### Changed

- ASC reads parse with `fast_float::from_chars`, and bulk ASC writes use `fmt::format_to` plus one write.
- Topography thickness uses Highway (`hwy::HWY_NAMESPACE`). An OpenMP ensemble can run several simulations.
- The development environment is pixi, with `libhwy`, `fast_float`, and `llvm-openmp`. CI actions stay pinned to commit SHAs.

