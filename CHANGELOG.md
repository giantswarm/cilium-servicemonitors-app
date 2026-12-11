# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project's packages adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Make the port of the Hubble flow metrics PodMonitor configurable, for Cilium installations that don't name the Hubble metrics port, such as AKS with Advanced Container Networking Services.

## [0.3.0] - 2026-12-09

### Fixed

- Relabeling settings are lists validated against the relabel config, and `releaseLabel` is declared.
- Set the team label from the chart annotation.
- Align the chart `appVersion` with the chart version.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

### Added

- Optionally scrape the Hubble flow metrics of the Cilium agents (`hubbleMetrics.enabled`, off by default).
- Declare the `io.giantswarm.application.managed` (`true`) annotation, the last field this
  chart was missing from the
  [chart metadata standard](https://docs.giantswarm.io/reference/platform-api/chart-metadata/).

## [0.2.0] - 2026-07-20

### Added

- Add per-monitor `enabled` flag for the agent, hubble and operator.

### Changed

- Switch all monitors from ServiceMonitor to PodMonitor.

## [0.1.4] - 2026-02-19

### Changed

- Migrate chart metadata annotations

## [0.1.3] - 2025-04-17

- Fix home URL in chart metadata

### Changed

- Change ownership from `phoenix` to `cabbage`.
- Use the app-build-suite.

## [0.1.2] - 2023-07-26

### Changed

- Drop metrics with high cardinality.
- Increase scrape interval to 60s.

## [0.1.1] - 2023-05-16

### Added

- Add overridability to the servicemonitors relabelings and metric_relabelings sections.

## [0.1.0] - 2023-05-15

### Added

- Allow disabling service monitors via helm value `disabled`.

### Fixed

- Fix helm template filenames to match actual content.

## [0.0.2] - 2023-02-24

### Changed

- Add labels to servicemonitors

## [0.0.1] - 2023-02-24

### Added

- Create ServiceMonitors to scrape Cilium


[Unreleased]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.0.2...v0.1.0
[0.0.2]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/giantswarm/cilium-servicemonitors-app/compare/v0.0.0...v0.0.1
