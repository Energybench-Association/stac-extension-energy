# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `aggregate` as a suggested `energy:entity_type` value, for assets reported together that
  are neither a single company's portfolio nor the complete total of a region (e.g.
  residential rooftop PV within a district).

### Changed

- **Breaking:** `energy:fuel_subtype` is now an unordered list of strings instead of a single
  string, to allow multiple subtypes per entity (e.g. `["diesel", "fuel_oil"]`). For hybrids,
  it lists the subtypes of all components. Existing values must be wrapped in a list.
- Clarified that `energy:hybrid_fuel_fractions` are based on `energy:generation_capacity`
  values.

### Deprecated

### Removed

### Fixed

## [v0.1.0] - 2026-10-26

- First release of the Energy Extension.

[Unreleased]: <https://github.com/Energybench-Association/stac-extension-energy/compare/v0.1.0...HEAD>
[v0.1.0]: <https://github.com/Energybench-Association/stac-extension-energy/releases/tag/v0.1.0>
