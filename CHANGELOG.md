## 0.1.31 — 2026-12-07

### Changed
- chore(deps): bump go.opentelemetry.io/otel/sdk to v1.47.0 (#64)
- docs(claude): refresh CLAUDE.md from the services-registry canonical e992ee420 [skip ci]
- docs(claude): refresh CLAUDE.md from the services-registry canonical 97c3193a9 [skip ci]
- docs(claude): refresh CLAUDE.md from the services-registry canonical c928b1a3d [skip ci]

## 0.1.27 — 2026-10-28

### Fixed

- Isolate Unicode normalization transformers between concurrent country lookups to prevent data races.

## 0.1.26 — 2026-10-20

### Fixed
- Retain legacy CLDR 32 territory names exposed by the pinned `golang.org/x/text` locale data, mapping all 3,486 country labels across 14 locales to the current ISO alpha-2 codes. Add a regression matrix for every assigned country in those locales.

## 0.1.25 — 2026-10-20

### Fixed
- Add the complete Vietnamese territory-name set from Unicode CLDR 48.2.3 for all 249 assigned ISO 3166-1 entries. A reproducible CLDR matrix now resolves every Vietnamese label to its expected alpha-2 code.
- Resolve Vietnamese labels before accent-insensitive fallback when they would otherwise fold onto another country's ISO code. Preserve the ISO-code results for `AO`, `BI`, and `NGA`, while accepting the corresponding title-cased Vietnamese country names.

## 0.1.24 — 2026-10-20

### Changed
- fix: report current matcher version

## 0.1.23 — 2026-10-20

### Changed
- fix: add Indonesian United States alias

## 0.1.22 — 2026-10-20

- _No changes recorded since the previous version._

## 0.1.21 — 2026-10-20

### Changed
- fix: fold Unicode width variants in country lookups (#52)

## 0.1.20 — 2026-10-20

### Fixed
- Add 234 valid previously unmapped UN M49 country or area labels across six languages and the verified UN Arabic member-state name `مملكة هولندا`; omit three malformed Arabic M49 strings because valid aliases for those areas already exist. The nomenclature audit resolves 1,484 of 1,488 exact M49 labels, with no wrong-code matches or cross-country alias collisions. Regression tests cover Congo/Korea homonyms, corrected and rejected Arabic labels, and every bundled alias. No current DomainScope rows were available, so this version's evidence is nomenclature coverage rather than a production replay.

## 0.1.18 — 2026-10-19

### Changed
- fix: resolve Korean localized country names
- fix: add CLDR localized country names (#46)
- chore: release country matcher 0.1.16 (#44)
- fix: recognize native-script country labels (#43)
- docs(claude): refresh CLAUDE.md from the services-registry canonical 9a62b0cad [skip ci]

## 0.1.17 — 2026-10-19

### Fixed
- Add CLDR 48.2.3 country and territory display names for 13 locales to the alias corpus. On 3,237 locale-country labels, the six-script holdout improved from 58/1,494 correct with 0 false positives to 1,494/1,494 correct with 0 false positives; the seven-locale discovery split improved from 763/1,743 correct with 1 false positive to 1,743/1,743 correct with 0 false positives.
- Correct the Portuguese CLDR label “Guiana” to resolve to Guyana (GY), not French Guiana (GF).
- `go test ./...`, `go vet ./...`, `go build ./...`, and `git diff --check` passed.

## 0.1.16 — 2026-10-19

### Fixed
- Recognize native-script country labels for Russia, Ukraine, China, Japan, and South Korea (#43). A bounded read-only production sample contained 87 office-location labels the prior matcher missed; discovery and holdout countries were disjoint.
- `go test ./...`, `go vet ./...`, `go build ./...`, and `git diff --check` passed.

## 0.1.15 — 2026-10-17

### Fixed
- Quote comma-bearing country names in the bundled CSV so the loader preserves the full name, accepts the full input, and keeps “Congo” mapped to the Republic of the Congo (CG) rather than the Democratic Republic (CD). Local regression tests cover the five affected names.

## 0.1.14 — 2026-10-16

### Fixed
- Add the common English country names “Syria” and “Venezuela” to the bundled alias corpus. Regression tests reproduce both names as not found on 0.1.13 and resolve to their assigned ISO alpha-2 codes on 0.1.14.

## 0.1.13 — 2026-10-16

### Fixed
- Preserve canonical ISO alpha-2 keys when loading aliases, preventing `SA` from resolving to South Africa and `SK` from resolving to South Korea. The same 20,000 production-derived office-country inputs replayed through the current local HTTP handler returned zero wrong codes after the fix (183 before); 17 inputs remain unresolved. This is a local handler replay, not direct production output coverage.

## 0.1.12 — 2026-10-14

### Added
- Wire the custom HTTP server through Go Common Fleet Graph middleware so inbound requests emit attributed graph events; initialize the canonical service identity and version.
- Add a local-collector regression test for inbound event delivery and file-backed writer authentication.

## 0.1.11 — 2026-10-10

### Added
- Add opt-in Pyroscope profiling through Go Common with protected file credentials.
- Upgrade Go Common to v0.102.41.

## 0.1.10 — 2026-10-09

### Changed
- Delegate host-port publication to the Fleet Runner generated Compose override so private replica bindings do not duplicate public bindings.

## 0.1.9 — 2026-10-08

### Changed
- Update the shared go-common dependency to v0.102.34.

## 0.1.8 — 2026-10-06

### Changed

- Route telemetry through the stable OTLP ingress using Go Common v0.102.18.

## 0.1.7 — 2026-10-06

### Changed
- chore(deps): update go-common telemetry
- fix(telemetry): mount 0own ingestion token for canary

## 0.1.6 — 2026-10-05

Align runtime /version with service manifest and fix telemetry canary release check.

## 0.1.5 — 2026-10-01

### Changed
- chore(deps): upgrade go-common to v0.102.13
- chore(deps): bump go-common to v0.102.11
- feat(otel): instrument service with go-common (#11)
- fix(deps): update vulnerable Go modules (#10)
- ci: gate country corpus coverage in Woodpecker
- feat: add global multilingual country aliases
- Add Woodpecker validation workflow
- Improve global geographic coverage

## 0.1.4 — 2026-10-01

Add shared OpenTelemetry HTTP spans and flush telemetry on graceful shutdown.

## 0.1.3 - 2026-09-13

- Add generated multilingual endonyms and official-name aliases for the
  remaining global ISO-3166-1 entries, not just the original 59-country
  alias subset. This improves recall for native-script and regional-name
  inputs across Africa, Asia, the Americas, Oceania, and long-tail
  territories. Add a regression invariant requiring every bundled country
  to have at least one alias.

## 0.1.2 - 2026-09-13

- Expand the bundled country corpus from 183 to all 249 assigned ISO 3166-1
  entries, including territories and long-tail country codes used by global
  DomainScope traffic.

## 0.1.1 - 2026-09-01

- Fix CSV and TSV country sources to return their real ISO 3166-1 alpha-3
  codes instead of incorrectly mirroring the alpha-2 code. The bundled
  production CSV now carries the verified ISO-3 value for every country.
- Preserve the legacy two-column source format as a compatibility fallback.

## 0.1.0 - 2026-08-29

First fleet-registered release. The service itself already existed; this
version onboards it onto the `mesh-0exec` container fleet.

### Added
- `service.yaml` / `deploy.yaml` — fleet registry + deploy descriptors
  (`id: country-iso-matcher`, `category: geo`, host port `18315`).
- `GET /version` → `{"version":"<ver>"}`, the fleet-canonical version probe
  that `fleet-runner deploy`'s smoke gate compares against the pushed tag.
- `src/internal/version` — single source of truth for service id + version,
  now also feeding the `build_info` Prometheus metric.
- `CHANGELOG.md`, plus `.gitignore` rules for pre-built host binaries.

### Changed
- `GET /health` now returns the fleet-canonical
  `{"status":"ok","service":"country-iso-matcher","version":"<ver>"}`
  (was `{"status":"healthy", ...}` with no version).
- `Dockerfile` — non-root `app` user, `tini` as PID 1, `HEALTHCHECK`,
  `-trimpath -ldflags="-s -w"`, Go 1.25, default port `18315`.
- `docker-compose.yml` — canonical fleet shape: pulls
  `ghcr.io/baditaflorin/country-iso-matcher` instead of building locally,
  and drops the `./data` / `./web` bind mounts (they don't exist on the
  dockerhost, so the container would have started with no country data).
- `GUI_ENABLED` now defaults to **false**. The `/admin` GUI also mounts
  `/api/config` (returns the full config including `database.password`)
  and `/api/config/save` (writes caller-supplied config to disk), neither
  of which has its own authorization check.
- `metrics.SetBuildInfo` reports the real version instead of a hardcoded
  `"1.0.0"`.

### Fixed
- `src/internal/service/country_service_test.go` no longer compiled — it
  referenced the pre-ISO3 `domain.Country{Code,Name}` / `CountryResponse.ISOCode`
  shape. Updated to `ISO2`/`ISO3`/`Names` and `ISO2Code`/`ISO3Code`.
- `benchmarks/country_lookup_test.go` no longer compiled — it imported
  `github.com/baditaflorin/country-iso-matcher/internal/...`, a module path
  this repo never used. The lookup benchmark moved to
  `src/internal/service/country_lookup_bench_test.go` (Go forbids importing
  `src/internal/...` from outside `src/`); the normalizer benchmark stayed
  in `benchmarks/`.

### Removed
- Committed pre-built `bin/server` host binary (13.9 MB).

### Known issues
- `iso3Code` is **not real** under the default `DATA_SOURCE=csv`:
  `data/countries.csv` has only `code,name`, so `csv_loader.go` falls back
  to `ISO3: code` and the API returns e.g. `{"iso2Code":"DE","iso3Code":"DE"}`.
  The `json` data source (`data/countries/*.json`) does carry correct
  alpha-3 codes and multilingual names, but only covers 11 countries, so
  CSV remains the deployed source. Fixing this needs an alpha-3 column
  backfilled into the CSV corpus.
