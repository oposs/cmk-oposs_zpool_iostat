# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### New

### Changed

### Fixed

## 0.5.0 - 2026-12-09

### New

- Each release now also goes to the Checkmk Exchange (exchange.checkmk.com) as a new version of the package "oposs-zpool-iostat". It shows there once Checkmk has reviewed it.

## 0.4.1 - 2026-11-12
### Fixed
- When zpool failed on a host, the "ZPool I/O" services said "Parse error: …", for example "Parse error: zpool command not found. ZFS not installed?", although nothing was parsed. They now say "No data from zpool: …" with the same reason; the state stays UNKNOWN.

## 0.4.0 - 2026-11-09
### New
- The package carries the release version in its check plugin (`__version__`).
- The agent plugin from the MKP carries the release version in `__version__`.

### Changed
- Licence is now GNU General Public License v2, aligning this plugin
  with the rest of the OPOSS Checkmk plugin set. The `LICENSE` file
  previously held the MIT text.

### Fixed
- The agent bakery rule "OPOSS zpool iostat Agent Deployment" accepted a command timeout that was not longer than the sampling duration, so every zpool call timed out and the "ZPool I/O" services got no data. The rule now refuses such a value with "The command execution timeout (…) must be longer than the zpool iostat sampling duration (…)".
- When zpool failed on a host (zpool missing, ZFS module not loaded, a timeout, no pools), the agent plugin wrote the reason only to its error output, and the "ZPool I/O" services did not say why their data was missing. They now go UNKNOWN with the reason, for example "Parse error: zpool command not found. ZFS not installed?".
- An agent bakery rule "OPOSS zpool iostat Agent Deployment" without an execution interval ran the agent plugin every 60 seconds, although the rule offers 300 seconds. It now runs it every 300 seconds.
- The "ZPool I/O" service showed read and write throughput as a size, for example "Read throughput: 9.50 MiB", when throughput levels were set. It now shows a rate, "9.50 MiB/s".
- The agent bakery rule "OPOSS zpool iostat Agent Deployment" accepted a sampling duration of 0. zpool iostat refuses that ("interval cannot be zero"), so the "ZPool I/O" services got no data. The rule now asks for at least 1 second.
- The same rule accepted a command timeout of 0, which made every zpool call time out at once and left the "ZPool I/O" services without data. The timeout must now be at least 1 second.

## 0.3.1 - 2026-08-17
### New
- Metric translations (`graphing/translations.py`) that map all 33 pre-0.3.0 metric names onto their `oposs_zpool_`-prefixed equivalents. This recovers the graph history that the 0.3.0 rename orphaned: RRD files are never renamed on disk, so the translation aliases the old data onto the new metric name at query time and merges the two series chronologically. Sites that already upgraded to 0.3.0 get their pre-upgrade history back; no manual RRD migration is needed. This supersedes the "RRD history is not carried over" note in the 0.3.0 entry below.

## 0.3.0 - 2026-08-17
### Changed
- **BREAKING**: All metric names are now prefixed with `oposs_zpool_` (e.g. `read_ops` -> `oposs_zpool_read_ops`, `free` -> `oposs_zpool_free`) to avoid collisions with built-in metrics introduced in Checkmk 3.0 (e.g. `cmk.plugins.collection.graphing.standalone:metric_read_ops`). This caused "plug-in 'read_ops' already defined" errors on Checkmk 3.0. Existing graphs and RRD history for the old metric names are not carried over.
- **BREAKING**: Graph and perfometer names are now prefixed with `oposs_zpool_` as well (e.g. `zpool_capacity` -> `oposs_zpool_capacity`). These live in the same global registry as metric names and are exposed to the same collision risk, so they are renamed in the same breaking change rather than in a later one.
- Documentation (`README.md`, checkman page) updated to the prefixed metric names, the `_s` seconds suffix on wait times, and the `oposs_zpool_rebuild*` metrics that were previously undocumented.

### Fixed
- Checkman page listed two metrics that the check never emits (`trimq_read_pend`, `trimq_read_activ`); the actual metrics are `oposs_zpool_trimq_write_pend` and `oposs_zpool_trimq_write_activ`.
- `cmk-validate-plugins` validation error: `check_default_parameters` used plain `None` for level parameters, which the `SimpleLevels` form spec in the referenced ruleset cannot transform. Defaults now use the proper SimpleLevels consumer model (`('fixed', (warn, crit))` / `('no_levels', None)`), and the check function treats `('no_levels', None)` as "no thresholds configured" instead of evaluating it as truthy fixed levels.
- Fixed compatibility with Checkmk 3.0: "plug-in '...' already defined" errors during `cmk-update-config` / upgrade caused by unprefixed metric names colliding with new built-in metrics

## 0.2.1 - 2025-09-02
### Fixed
- Fixed #3: Crash with TypeError when using default storage_levels parameter - incorrect dict format replaced with proper SimpleLevels tuple format

## 0.2.0 - 2025-08-15
### New
- Dynamic header parsing in agent plugin - automatically adapts to changes in `zpool iostat` output format
- Support for ZFS rebuild operations (rebuild_wait, rebuildq_write_pend, rebuildq_write_activ metrics)
- Much improved graph organization with 5 logical groups:
  - **Capacity**: Pool storage allocation and usage
  - **Operations**: Read/write operations per second
  - **Bandwidth**: Bidirectional read/write throughput visualization
  - **Wait Times**: Comprehensive view of all wait metrics in a single graph
  - **Task Queues**: All queue depths (sync, async, scrub, trim, rebuild) in one view

### Changed
- **BREAKING**: All wait time metrics now have `_s` suffix to indicate seconds unit (e.g., `read_wait_s`)
- Wait time metrics converted from nanoseconds to seconds internally (SI base unit)
- Agent now parses headers dynamically instead of using a hardcoded field list
- Fixed field naming: trimq_read_* corrected to trimq_write_* (matching actual zpool iostat output)
- Improved header position calculation by preserving leading whitespace
- User thresholds configured in milliseconds for convenience, internally converted to seconds

### Fixed
- Incorrect parsing of `free` field due to header alignment issues
- Missing support for rebuild-related fields in newer ZFS versions
- Proper handling of missing metrics (NaN values) in graphs

## 0.1.5 - 2025-08-11
### Fixed
- Code cleanup

## 0.1.4 - 2025-08-08
### Fixed
- Use proper v2 check_levels instead of doing it manually

## 0.1.3 - 2025-08-07
### Fixed
- Interval must be an integer

## 0.1.2 - 2025-08-07
### Fixed
- Respin with updated mkp-builder to properly include backery plugin path

## 0.1.1 - 2025-08-07
### Fixed
- Added Download URL

## 0.1.0 - 2025-08-07
### New
- Initial release


