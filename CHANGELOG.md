# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

## Unreleased

## v4.1.0 - 2026-12-21

- Added the `ecg.wavedet` and `ecg.wavedel` contracts for wavelet-based ECG beat detection and P, QRS and T wave delineation, with shared cases on the Medicom ECG.

- Added the `ecg.waveletbank` contract for reusable five-scale filter banks and `ecg.waveletparams` for shared defaults and per-field overrides. Specified how overlapping ECG excerpts are aligned and how beats are assigned to them.

## v4.0.0 - 2026-12-01

- Promoted the v4.0.0-beta contracts, fixtures and conformance cases to stable.
- Added PPG pulse detection, delineation and envelopes, Hjorth artifact detection, and respiratory cycle amplitude and envelope estimation.
- Added the Hjorth, windowing, peak selection, NaN handling and spectral analysis tools introduced during the beta series.
- Updated the public method names to `ppg.pulsedet`, `tools.nanfilter`, `tools.nanfiltfilt`, `tools.lpdfilter` and `tools.snaptopeak`. MATLAB and Python report native sample indices for `tools.snaptopeak`.

## v4.0.0-beta - 2026-11-20

- Added the `resp.tidalvolume` contract for cycle amplitude and respiratory envelopes.

- Added the `ppg.pulsenv` contract for pulse envelopes and specified optional fiducial selection in Python.

- Breaking: renamed `ppg.pulsedetection` to `ppg.pulsedet`.

- Added the `ppg.pulsedel` contract for apex, basal, mid-amplitude and onset times.

## v3.1.0-beta - 2026-11-18

- Added ppg.pulsedetection with continuous adaptive state, optional inactivity resets, refined times in seconds and shared conformance cases.

## v3.0.0-beta - 2026-11-13

- Added stable and beta release support with the same exact downstream-pin requirements.

- Added tools.peakedness and tools.ispeaky with unrestricted reference frequencies, finite nonnegative spectra and shared analytical cases.

- Added tools.nanpwelch with explicit one-sided PSD normalization, short-FFT folding, window weighting, and NaN/channel conformance cases.

- Added ppg.hjorth_artifacts with temporal merging, NaN-window exclusion and shared analytical cases.

- Updated tools.snaptopeak to specify native index origins: one-based MATLAB positions and zero-based Python positions, with canonical shared-case normalization.

- Added tools.hjorth with mean-square activity, difference-energy ratios, and shared analytical edge cases.

- Added tools.localmax with highest interior peak selection, axis semantics, and shared vector and matrix cases.

- Added tools.slicesignal with shared window selection, padding and time-center cases.

- Added tools.findsequences with exact equality, preserved category ordering, native implementation index origins, and shared analytical cases.

- Added tools.interpgap with shared analytical cases for four interpolation methods, original neighboring support, and isolation across long gaps.

- Breaking: renamed tools.nan_filter, tools.nan_filtfilt, tools.lpd_filter, and tools.snap_to_peak to tools.nanfilter, tools.nanfiltfilt, tools.lpdfilter, and tools.snaptopeak. Updated method pages, shared case IDs, and references without changing numerical behavior or expected outputs.

- Added tools.expandnans with analytical cases for gap expansion, boundary clipping, overlapping neighborhoods, and half-way rounding.

- Added tools.trimnans with analytical shared cases and method documentation.

## v2.0.0 - 2026-08-12

### Added

- Added the normative `ecg.baselineremove` contract, eight focused shared cases, and a scientific note covering one-based fiducial normalization, half-away-from-zero rounding, post-rounding sorting and deduplication, boundary-truncated local means, even-window expansion, reduced-degree and not-a-knot spline behavior, endpoint extrapolation, explicit zero- and one-valid-fiducial outcomes, and finite-real input requirements.
- Added the Meyer and Keiser 1977 ECG baseline-noise publication while distinguishing its PR-segment and cubic-spline rationale from empirical Biosigmat compatibility rules.

### Changed

- Replaced implementation conformance manifests with a one-line `biosiglib.lock` containing the exact tested commit. Conformance is now the invariant for merged implementation code rather than metadata carried by the pin.
- Removed the implementation-manifest schema and external-manifest mode from the Biosiglib validator; implementation test suites now validate their own lock and execute every shared case through their normal test command.
- Changed release coordination so Biosiglib can only publish a commit already pinned by both Biosigmat and Biosigpy.
- Removed unused draft statuses from informative scientific notes and replaced manual specification subsets with the generated authoritative catalog.

This is a MAJOR change because removing the implementation-manifest schema changes the release coordination contract incompatibly. It also adds the compatible `ecg.baselineremove` specification; Biosigmat and Biosigpy must conform to the complete release target before Biosiglib is published.

## v1.4.0 - 2026-08-06

### Added

- Added the normative `hrv.fdmetrics` contract, fifteen focused shared cases, and a scientific note covering its single-spectrum and respiration-separated OSP modes, original-grid LF/HF integration, limited and unlimited HF behavior, robust normalized ratio, retained separated-power rejections, removal of the unit-dependent single-power rejection, atomic missing/zero-power behavior, and stable aggregated VLF and zero-power warnings.
- Added compatible schema and documentation support for normative warning definitions and successful conformance cases that require canonical warning ids with complete affected-id sets.
- Added the Liu et al. 2019 robust cardiorespiratory HRV index publication and linked the established Task Force and Varon et al. provenance to `hrv.fdmetrics`.
- Added the normative `hrv.osp` contract, twelve focused shared cases, and a scientific note covering MATLAB-compatible 90% occupied-power integration, the inherited peak-count heuristic, configurable respiratory-frequency floor, positive half-way delay rounding, delayed-signal alignment, analytical reconstruction and residual orthogonality, an explicit Gram-matrix pseudoinverse threshold, and the established empty/`NaN`/short-signal compatibility behavior with explicit infinite-value rejection.
- Added the Varon et al. 2017 and 2019 OSP publications with provenance that separates the literature-backed linear respiratory decomposition from empirical Biosigmat frequency-selection choices.

This is a MINOR release because it adds compatible `hrv.osp` and `hrv.fdmetrics` specifications and conformance profiles without changing any released contract. Biosigmat and Biosigpy require adaptation and must pass the applicable shared cases before declaring either new specification conformant.

## v1.3.0 - 2026-08-05

### Added

- Added the normative `hrv.ipfm` sampled contract, six focused shared cases, and a scientific note covering MATLAB-compatible `aptknt` knot placement, order-14 heart-timing reconstruction, the no-extrapolation grid, TVIPFM Approach A, exact forward-backward filtering compatibility, input-dependent spline-order bounds, and defensive numerical-result failures.
- Added the Mateo-Laguna IPFM and ectopic-heart-timing publications, the original Bailón et al. TVIPFM publication, and the Sörnmo-Bailón-Laguna review with provenance that separates literature-backed behavior from empirical Biosigmat constants.
- Added compatible schema support for `scientific_context` provenance, output-dependent conformance requests, and `invalid_numerical_result` expected errors.

This is a MINOR change because it adds a new compatible specification and conformance profile without changing any released contract. Biosigmat and Biosigpy must adapt before declaring `hrv.ipfm` conformance.

## v1.2.1 - 2026-08-03

### Fixed

- Clarified that `hrv.fillgaps` evaluates over-insertion before sufficiency. An attempt below the lower boundary necessarily also falls below the upper boundary, but the normative fallback to the preceding insertion count takes precedence. The existing analytical fallback case already encoded this result. This is a PATCH clarification with no conformance-case change.

## v1.2.0 - 2026-08-03

### Added

- Added the normative `hrv.fillgaps` contract, seven analytical shared cases, and a scientific note covering strict event ordering, explicit preprocessing boundaries, configurable empirical factors, segment-wide iterative PCHIP reconstruction, exact gap-duration preservation, over-insertion fallback, and NaN-marked unresolved gaps. This is a MINOR change because it adds a new compatible specification; Biosigmat #55 and Biosigpy #45 must adapt before declaring conformance.

## v1.1.0 - 2026-08-03

### Added

- Added the normative `hrv.removefp` contract, four analytical shared cases, and a scientific note covering strictly ordered event times, adaptive-baseline detection, strict threshold equality, simultaneous one-pass removal, adjacent short intervals, and empirical-threshold limitations. This is a MINOR change because it adds a new compatible specification; Biosigmat #54 and Biosigpy #44 must adapt before declaring conformance.
- Extended the conformance-case schema with literal vector expected outputs so compact analytical vector cases do not require redundant fixture files.

## v1.0.0 - 2026-08-03

### Added

- Documented the manual ecosystem SemVer classification and release-readiness checklist, including downstream propagation and exact-commit checks.

### Changed

- Expanded the normative `ecg.sloperange` contract from the `edr` output alone to all five outputs by adding signal-aligned `upslopes` and `downslopes` vectors plus zero-based `upslope_max_positions` and `downslope_min_positions`. The shared analytical cases now verify complete-window masking, boundary `NaN` alignment, and earliest-sample selection for tied extrema. This is a MAJOR release change because downstream implementations must adapt before declaring conformance to the expanded contract.

## v0.6.0 - 2026-07-31

### Changed

- Defined `hrv.tdmetrics` minimum-data behavior per metric and added analytical conformance cases for one valid interval and one successive difference.
- Clarified that NaN samples are hard finite-segment boundaries for `ecg.pantompkins` and recorded the Biosigmat commit that generated the Medicom oracle.
- Added every generated specification page to the specification index and MkDocs navigation.

### Added

- Validator checks and isolated negative tests that require every specification to have a generated, indexed, and navigable documentation page.

## v0.5.5 - 2026-07-08

### Changed

- Updated `tools.snap_to_peak` to allow NaN values as detection markers and ECG segment gaps while continuing to reject Inf and -Inf values.

### Added

- Shared `tools.snap_to_peak` conformance cases for NaN ECG segment boundaries, NaN detections returning NaN, and finite detections that fall on NaN ECG samples.

### Removed

- Obsolete `tools.snap_to_peak` expected-error conformance cases for NaN values in `ecg` and `detections`.

## v0.5.4 - 2026-07-08

### Fixed

- Fixed the released `nan_filtfilt_long_gap_filterable_segments` endpoint expected values to match independent MATLAB `filtfilt` calls on each finite segment.

## v0.5.3 - 2026-07-08

### Fixed

- Corrected `nan_filtfilt_long_gap_filterable_segments` endpoint values to match independent MATLAB `filtfilt` calls on each finite segment.

## v0.5.2 - 2026-07-08

### Fixed

- Corrected a stale `tools.nan_filtfilt` long-gap fixture so it matches the v0.5.1 minimum segment-length semantics.

## v0.5.1 - 2026-07-08

### Added

- Lazaro et al. 2014 reference for low-pass differentiator filter provenance.
- Shared tool conformance cases for filtering boundary-NaN preservation, too-short filtering segments, include-NaN median behavior, `medfilt_threshold` `window = 1` rejection, and `snap_to_peak` NaN rejection.

### Changed

- Clarified `tools.lpd_filter` explicit-order conformance requirements and optional automatic-order support.
- Clarified `tools.nan_filter` and `tools.nan_filtfilt` boundary-NaN handling and too-short segment behavior.
- Clarified `tools.medfilt_threshold` include-NaN median behavior, `x` minimum length, and `window >= 2` constraint.
- Clarified `tools.snap_to_peak` finite-value requirements for both `ecg` and `detections`.

## v0.5.0 - 2026-07-07

### Breaking changes

- Removed `algorithm_status` and `specification_status` from algorithm specification metadata and from the algorithm-spec schema.
- Renamed existing shared conformance case files and IDs to remove unnecessary `_001` suffixes.

### Added

- Draft tool specifications for `tools.medfilt_threshold`, `tools.lpd_filter`, `tools.nan_filter`, `tools.nan_filtfilt`, and `tools.snap_to_peak`.
- Shared tool fixtures and conformance cases covering reference outputs, meaningful edge behavior, orientation handling, invalid values, and NaN-aware filtering semantics.

### Changed

- Regenerated specification documentation for the updated schemas, renamed conformance cases, and new tool specifications.
- Clarified insufficient-data behavior for ECG signal specifications.
- Documented agent policy to avoid trivial all-NaN or empty fixtures and to avoid serial suffixes in descriptive conformance case names.
- Removed implementation-specific MATLAB and Python mapping notes from tool specifications so Biosiglib remains the normative source of truth.

### Removed

- Trivial tool conformance fixtures for empty outputs and all-NaN inputs where the behavior is fully specified in text.
- Biosigmat-derived wording from tool specifications while retaining fixture/reference provenance where applicable.

## v0.4.0 - 2026-07-07

### Changed

- Renamed the normative `ecg.pantompkins` intermediate output from `decg` to `decg_squared` to reflect that it is the squared derivative signal.

## v0.3.0 - 2026-06-30

### Added

- Draft `ecg.sloperange` specification for slope-range ECG-derived respiration.
- Kontaxis et al. 2020 and Varon et al. 2020 references for ECG-derived respiration.
- Scientific note for `ecg.sloperange`.
- Focused shared `ecg.sloperange` conformance cases covering positive synthetic EDR output, boundary `NaN` alignment, R-wave time outside the derivative ECG sample grid, and non-strict or repeated `r_wave_times`.
- Fixture metadata and derived-parent provenance for the R-wave timing table.
- Validation for snake_case structured IDs and forbidden `r_peak` identifiers in specifications, conformance mappings, fixture IDs, file roles, and channel IDs.
- Naming and conformance-case policy in `AGENTS.md`.

### Changed

- Renamed ECG timing contract identifiers from `r_peak_*` to `r_wave_*`.
- Clarified `ecg.sloperange` timing semantics using `r_wave_times` and conceptual `r_wave_samples`.
- Kept `hrv.tdmetrics` modality-generic with `dtk`.
- Renamed Medicom MTD fixtures and CSV columns to canonical names.

## v0.2.1 - 2026-06-26

### Fixed

- Corrected the expected outputs for `hrv.tdmetrics.valid_dtk_with_nan_001` so the case matches omit-missing-value semantics on the fixture `dtk` column.
- Restored equivalence between the fixture `dtk` column after omitting its leading missing-value marker and the interval sequence obtained from the corresponding `tk` differences.

## v0.2.0 - 2026-06-26

### Breaking changes

- Corrected the canonical `hrv.tdmetrics` input from event times `tk` to interval series `dtk`.
- Updated `hrv.tdmetrics` so `NaN` values in `dtk` are allowed as missing or invalid interval markers and omitted from all metric calculations.
- Replaced `tk`-based `hrv.tdmetrics` conformance cases with `dtk`-based cases.
- Updated successive-difference metric definitions to operate on the cleaned valid interval sequence after omitting `NaN` markers.

### Added

- Missing-data and preprocessing guidance reference: Cajal et al. 2022, “Effects of Missing Data on Heart Rate Variability Metrics”.
- `hrv.tdmetrics` conformance coverage for clean `dtk`, `dtk` with `NaN` markers, non-numeric input, matrix-shaped input, negative intervals, zero intervals, and infinite intervals.
- Optional `article_number` support in the reference catalog schema.
- `preprocessing_guidance` as a controlled provenance relation for algorithm specifications.

### Changed

- Regenerated the `hrv.tdmetrics` documentation page from the corrected JSON specification.
- Updated fixture catalog notes to describe `dtk` missing-value handling.
- Removed stale documentation and agent guidance that described `tk` as the canonical `hrv.tdmetrics` input.

## v0.1.1 - 2026-06-26

### Added

- Automatic Biosigmat propagation after Biosiglib releases through `repository_dispatch`.
- Automatic Biosigpy propagation after Biosiglib releases through `repository_dispatch`.
- Multi-implementation release path from Biosiglib releases to downstream implementation pull requests.
- Biosigpy conformance manifest integration for the pilot `hrv.tdmetrics` and `ecg.pantompkins` specifications.

### Changed

- Documented release propagation secrets and target-repository permissions for Biosigmat and Biosigpy.
- Updated Biosigpy CI to read the pinned Biosiglib commit from `conformance.json` instead of duplicating the commit in the workflow.

## v0.1.0 - 2026-06-24

### Added

- Initial repository structure for language-independent specifications, shared fixtures, conformance cases, references, tools, and documentation.
- Persistent AI agent guidance in AGENTS.md.
- Initial algorithm specification schema.
- Initial reference catalog schema.
- Initial scientific reference catalog.
- Task Force HRV 1996 reference.
- Draft `hrv.tdmetrics` specification.
- Local validator.
- Cross-validation between specs and references.
- Repository-local `.venv` for Python development tooling.
- Windows and POSIX environment setup documentation.
- Virtual-environment and Python-cache exclusions in `.gitignore`.
- Fixture catalog schema.
- Conformance case schema.
- First synthetic HRV interval fixture.
- First `hrv.tdmetrics` conformance case.
- Cross-validation of specs, references, fixture files, inputs, parameters, and outputs.
- Implementation conformance manifest schema.
- Version-pinning policy requiring implementation manifests to reference an exact Biosiglib commit.
- Implementation manifest specification support now uses an object keyed by canonical specification ID, guaranteeing identifier uniqueness and simplifying lookup by implementations.
- External implementation-manifest validation with current Biosiglib commit matching.
- Replaced the small synthetic `tdmetrics` fixture with the existing Biosigmat ECG timing fixture.
- Adopted the Biosigmat ECG timing fixture `tk` column for `hrv.tdmetrics`.
- Defined `dtk` as the successive differences derived from canonical event times `tk`.
- Recalculated full-precision expected outputs for the `hrv.tdmetrics` ECG timing conformance case.
- Pan-Tompkins 1985 reference entry.
- Draft `ecg.pantompkins` specification.
- Fixture-column references for ordered vector expected outputs in conformance cases.
- ECG signal fixture copied from the existing Biosigmat regression data.
- First `ecg.pantompkins` conformance case.
- Normative `ecg_filtered`, `decg_squared`, and `decg_envelope` outputs for `ecg.pantompkins`.
- Expected-error conformance cases with language-independent error categories and literal inputs.
- Initial invalid-type, invalid-shape, and invalid-value cases for both pilot specifications.
