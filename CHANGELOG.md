# Changelog

## [v1.9.1](https://github.com/sivchari/govalid/compare/v1.9.0...v1.9.1) - 2026-12-21
- deps: bump golang.org/x/tools from 0.42.0 to 0.43.0 in the all-go-mod-patch-and-minor group across 1 directory by @dependabot[bot] in https://github.com/sivchari/govalid/pull/248
- run pinact by @sivchari in https://github.com/sivchari/govalid/pull/250
- ci: fix pinact-check install failure by @sivchari in https://github.com/sivchari/govalid/pull/264
- ci: switch read-only checks from pull_request_target to pull_request by @sivchari in https://github.com/sivchari/govalid/pull/265
- ci: add go.mod toolchain directive so pinact can be installed by @sivchari in https://github.com/sivchari/govalid/pull/267
- ci: run PR fuzz check on pull_request with read-only permissions by @sivchari in https://github.com/sivchari/govalid/pull/271

## [v1.9.0](https://github.com/sivchari/govalid/compare/v1.8.0...v1.9.0) - 2026-03-26
- ci(deps): bump actions/github-script from 7 to 8 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/208
- docs: improve README readability by @sivchari in https://github.com/sivchari/govalid/pull/210
- deps(deps): bump golang.org/x/tools from 0.40.0 to 0.41.0 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/213
- docs: add working example directory by @sivchari in https://github.com/sivchari/govalid/pull/217
- ci: migrate from Dependabot to Renovate by @sivchari in https://github.com/sivchari/govalid/pull/221
- Implement context aware validation functions by @egor-denysenko in https://github.com/sivchari/govalid/pull/218
- test: improve CEL validator coverage by @wafuwafu13 in https://github.com/sivchari/govalid/pull/214
- ci: consolidate coverage reporting to Codecov by @sivchari in https://github.com/sivchari/govalid/pull/226
- chore(deps): update dependency highlight.js to v11.11.1 by @renovate[bot] in https://github.com/sivchari/govalid/pull/225
- test: improve coverage by testing Validate/ValidateContext interface methods by @sivchari in https://github.com/sivchari/govalid/pull/227
- refactor: remove deprecated IsValidCEL helper by @sivchari in https://github.com/sivchari/govalid/pull/228
- refactor: remove deprecated legacy error variable aliases by @sivchari in https://github.com/sivchari/govalid/pull/229
- refactor: change old marker format from warning to error diagnostic by @sivchari in https://github.com/sivchari/govalid/pull/230
- test: improve coverage and remove internal ignore from codecov by @sivchari in https://github.com/sivchari/govalid/pull/231
- release v1.9.0 by @sivchari in https://github.com/sivchari/govalid/pull/232
- ci: switch from Renovate to Dependabot for dependency updates by @sivchari in https://github.com/sivchari/govalid/pull/242
- fix generating error when the test file is in same package by @sivchari in https://github.com/sivchari/govalid/pull/245
- ci: bump the all-github-actions group with 3 updates by @dependabot[bot] in https://github.com/sivchari/govalid/pull/244
- deps: bump the all-go-mod-patch-and-minor group across 2 directories with 5 updates by @dependabot[bot] in https://github.com/sivchari/govalid/pull/243
- refactor: replace string-based code generation with AST-based representation by @sivchari in https://github.com/sivchari/govalid/pull/246

## [v1.8.0](https://github.com/sivchari/govalid/compare/v1.7.4...v1.8.0) - 2025-12-24
- feat: add coverage reporting and refactor UUID validator by @sivchari in https://github.com/sivchari/govalid/pull/198
- fix codecov by @sivchari in https://github.com/sivchari/govalid/pull/200
- re-fix token by @sivchari in https://github.com/sivchari/govalid/pull/201
- feat: use .golden.go extension for golden test files by @sivchari in https://github.com/sivchari/govalid/pull/202
- feat: use go doc directive syntax for markers by @sivchari in https://github.com/sivchari/govalid/pull/204
- fix: change DO NOT EDIT to scaffold message for validator template by @sivchari in https://github.com/sivchari/govalid/pull/203
- feat: add deprecation warning for old marker format by @sivchari in https://github.com/sivchari/govalid/pull/205
- feat: add govalid migrate command by @sivchari in https://github.com/sivchari/govalid/pull/206
- cut v1.8.0 by @sivchari in https://github.com/sivchari/govalid/pull/207

## [v1.7.4](https://github.com/sivchari/govalid/compare/v1.7.3...v1.7.4) - 2025-12-22
- update vulncheck by @sivchari in https://github.com/sivchari/govalid/pull/196
- deps(deps): bump golang.org/x/tools from 0.39.0 to 0.40.0 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/194
- ci(deps): bump actions/upload-artifact from 5 to 6 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/193
- ci(deps): bump actions/download-artifact from 6 to 7 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/191
- ci(deps): bump actions/cache from 4 to 5 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/192
- deps(deps): bump golang.org/x/text from 0.31.0 to 0.32.0 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/195

## [v1.7.3](https://github.com/sivchari/govalid/compare/v1.7.2...v1.7.3) - 2025-11-24
- ci(deps): bump actions/upload-pages-artifact from 3 to 4 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/189
- ci(deps): bump actions/download-artifact from 4 to 6 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/188
- ci(deps): bump actions/github-script from 7 to 8 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/186
- ci(deps): bump actions/checkout from 5 to 6 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/187

## [v1.7.2](https://github.com/sivchari/govalid/compare/v1.7.1...v1.7.2) - 2025-11-17
- add dependabot by @sivchari in https://github.com/sivchari/govalid/pull/162
- ci(deps): bump actions/upload-artifact from 4 to 5 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/175
- deps(deps): bump golang.org/x/tools from 0.29.0 to 0.39.0 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/176
- ci(deps): bump actions/cache from 3 to 4 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/177
- ci(deps): bump actions/configure-pages from 4 to 5 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/179
- ci(deps): bump actions/setup-go from 4 to 6 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/181
- ci(deps): bump actions/checkout from 4 to 5 by @dependabot[bot] in https://github.com/sivchari/govalid/pull/182
- use go-version-file by @sivchari in https://github.com/sivchari/govalid/pull/185
- update dependencies by @sivchari in https://github.com/sivchari/govalid/pull/184

## [v1.7.1](https://github.com/sivchari/govalid/compare/v1.7.0...v1.7.1) - 2025-11-12
- Fix validator file output path and correct README usage by @sivchari in https://github.com/sivchari/govalid/pull/172

## [v1.7.0](https://github.com/sivchari/govalid/compare/v1.6.0...v1.7.0) - 2025-11-10
- fix goreleaser to dismiss deprecated syntax by @sivchari in https://github.com/sivchari/govalid/pull/165
- Add IP address markers by @t4kamura in https://github.com/sivchari/govalid/pull/164
- cut v1.7.0 by @sivchari in https://github.com/sivchari/govalid/pull/168

## [v1.6.0](https://github.com/sivchari/govalid/compare/v1.5.1...v1.6.0) - 2025-09-30
- Propagate toplevel marker by @sivchari in https://github.com/sivchari/govalid/pull/144
- Avoid conflict when run add test by @sivchari in https://github.com/sivchari/govalid/pull/120
- update version by @sivchari in https://github.com/sivchari/govalid/pull/161

## [v1.5.1](https://github.com/sivchari/govalid/compare/v1.5.0...v1.5.1) - 2025-09-08
- fix: resolve flaky test issue by making MarkerSet preserve order by @sivchari in https://github.com/sivchari/govalid/pull/151
- integrate tagpr by @sivchari in https://github.com/sivchari/govalid/pull/159

## [v1.5.0](https://github.com/sivchari/govalid/compare/v1.4.0...v1.5.0) - 2025-09-06
- Remove obsolete benchmarks by @BlackBuck in https://github.com/sivchari/govalid/pull/123
- arrange order by @sivchari in https://github.com/sivchari/govalid/pull/126
- use strings.ToLower to be consist between OSs by @sivchari in https://github.com/sivchari/govalid/pull/127
- rename files by @sivchari in https://github.com/sivchari/govalid/pull/128
- Collect multiple errors on validation run by @egor-denysenko in https://github.com/sivchari/govalid/pull/121
- Adding benchmark syncing to GHA by @BlackBuck in https://github.com/sivchari/govalid/pull/124
- add go report card badge in readme by @egor-denysenko in https://github.com/sivchari/govalid/pull/133
- always run sync-benchmark workflow by @sivchari in https://github.com/sivchari/govalid/pull/139
- Fix benchmark by @sivchari in https://github.com/sivchari/govalid/pull/141
- improve benchmark script by @sivchari in https://github.com/sivchari/govalid/pull/142
- Add pre-commit hooks by @t4kamura in https://github.com/sivchari/govalid/pull/137
- Handle multiple marker by @sivchari in https://github.com/sivchari/govalid/pull/125
- fix golden test by @sivchari in https://github.com/sivchari/govalid/pull/143
- chore: add govulncheck workflow by @shiiyan in https://github.com/sivchari/govalid/pull/146
- Generate validator interface for middleware by @shiiyan in https://github.com/sivchari/govalid/pull/136
- Run formatting file and sorting impport block by @sivchari in https://github.com/sivchari/govalid/pull/145
- chore: remove Hugo build artifacts from version control by @sivchari in https://github.com/sivchari/govalid/pull/148
- fix GHA user by @sivchari in https://github.com/sivchari/govalid/pull/150
- Add field path tracking for nested structures by @t4kamura in https://github.com/sivchari/govalid/pull/134
- docs: clarify error detection timing by @ras0q in https://github.com/sivchari/govalid/pull/138
- Add tagpr to control release version by @sivchari in https://github.com/sivchari/govalid/pull/152
- prepare release v1.5.0 by @sivchari in https://github.com/sivchari/govalid/pull/154
- update goreleaser by @sivchari in https://github.com/sivchari/govalid/pull/155

## [v1.4.0](https://github.com/sivchari/govalid/compare/v1.3.0...v1.4.0) - 2025-07-31
- Introduced registry-based system for complete automation of validator registration by @sivchari in https://github.com/sivchari/govalid/pull/90
- Restore length test by @sivchari in https://github.com/sivchari/govalid/pull/110
- add workflow to check generated code by @sivchari in https://github.com/sivchari/govalid/pull/115
- fix generation code by @sivchari in https://github.com/sivchari/govalid/pull/116
- Fix nested structures generate files even without marker comments by @t4kamura in https://github.com/sivchari/govalid/pull/97
- Adding alpha validator by @BlackBuck in https://github.com/sivchari/govalid/pull/79
- Remove reset stop timer from benchmark tests by @shiiyan in https://github.com/sivchari/govalid/pull/113
- implement numeric validation by @ferenc-zagon in https://github.com/sivchari/govalid/pull/112
- follow up benchmark syntax by @sivchari in https://github.com/sivchari/govalid/pull/122

## [v1.3.0](https://github.com/sivchari/govalid/compare/v1.2.0...v1.3.0) - 2025-07-24
- run fmt, then add format and mod diff check workflow by @sivchari in https://github.com/sivchari/govalid/pull/93
- enable gosec by @sivchari in https://github.com/sivchari/govalid/pull/95
- enable gci in golangci-lint by @ccoVeille in https://github.com/sivchari/govalid/pull/98
- enable thelper in golangci-lint by @ccoVeille in https://github.com/sivchari/govalid/pull/99
- make workflows pull_request_target by @sivchari in https://github.com/sivchari/govalid/pull/101
- Add nolintlint configuration by @sivchari in https://github.com/sivchari/govalid/pull/102
- fix release check workflow by @sivchari in https://github.com/sivchari/govalid/pull/107
- Feature/length marker by @taua-almeida in https://github.com/sivchari/govalid/pull/92
- fix fmt by @sivchari in https://github.com/sivchari/govalid/pull/108
- delete previous fuzzing result comments by @sivchari in https://github.com/sivchari/govalid/pull/109

## [v1.2.0](https://github.com/sivchari/govalid/compare/v1.0.0...v1.2.0) - 2025-07-16
- update docs by @sivchari in https://github.com/sivchari/govalid/pull/71
- update doc by @sivchari in https://github.com/sivchari/govalid/pull/73
- Contain structname by @sivchari in https://github.com/sivchari/govalid/pull/74

## [v1.1.0](https://github.com/sivchari/govalid/compare/v1.0.1...v1.1.0) - 2025-07-15
- run benchmark on GHA automatically by @sivchari in https://github.com/sivchari/govalid/pull/56
- fix benchmark.yaml by @sivchari in https://github.com/sivchari/govalid/pull/57
- Revert run bench automatically gha by @sivchari in https://github.com/sivchari/govalid/pull/60
- improve doc by @sivchari in https://github.com/sivchari/govalid/pull/61
- add CONTRIBUTING.md by @sivchari in https://github.com/sivchari/govalid/pull/63
- Feature/cel marker by @sivchari in https://github.com/sivchari/govalid/pull/58

## [v1.0.1](https://github.com/sivchari/govalid/commits/v1.0.1) - 2025-07-11
- Add markers analyzer by @sivchari in https://github.com/sivchari/govalid/pull/1
- add markers registry to manage some analyzers more easily by @sivchari in https://github.com/sivchari/govalid/pull/2
- update tools module path by @sivchari in https://github.com/sivchari/govalid/pull/3
- Implement required marker by @sivchari in https://github.com/sivchari/govalid/pull/4
- Setup documentation and add benchmark by @sivchari in https://github.com/sivchari/govalid/pull/13
- fix test by @sivchari in https://github.com/sivchari/govalid/pull/14
- Add min marker by @sivchari in https://github.com/sivchari/govalid/pull/19
- Add max marker by @sivchari in https://github.com/sivchari/govalid/pull/20
- rename min/max to lt/gt by @sivchari in https://github.com/sivchari/govalid/pull/21
- Use mit license by @sivchari in https://github.com/sivchari/govalid/pull/22
- Implement MaxLength marker with interface-based import system by @sivchari in https://github.com/sivchari/govalid/pull/23
- Implement MaxItems marker for slice/array validation by @sivchari in https://github.com/sivchari/govalid/pull/27
- Implement MinItems marker by @sivchari in https://github.com/sivchari/govalid/pull/24
- Implement MinLength marker by @sivchari in https://github.com/sivchari/govalid/pull/29
- Implement GTE markers by @sivchari in https://github.com/sivchari/govalid/pull/25
- Implement LTE marker by @sivchari in https://github.com/sivchari/govalid/pull/26
- Feature/enum marker by @sivchari in https://github.com/sivchari/govalid/pull/30
- Implement email marker with HTML5-compliant validation by @sivchari in https://github.com/sivchari/govalid/pull/34
- Implement UUID marker with RFC 4122 validation by @sivchari in https://github.com/sivchari/govalid/pull/36
- Implement URL marker with HTTP/HTTPS validation by @sivchari in https://github.com/sivchari/govalid/pull/35
- refactor by @sivchari in https://github.com/sivchari/govalid/pull/37
- Add fuzz test by @sivchari in https://github.com/sivchari/govalid/pull/38
- fix artifact actions by @sivchari in https://github.com/sivchari/govalid/pull/39
- add goreleaser by @sivchari in https://github.com/sivchari/govalid/pull/40
- Create govalid pages. by @sivchari in https://github.com/sivchari/govalid/pull/41
- update docs flow by @sivchari in https://github.com/sivchari/govalid/pull/42
- add token to push homebrew-tap by @sivchari in https://github.com/sivchari/govalid/pull/43
- Add token by @sivchari in https://github.com/sivchari/govalid/pull/44
- fix ENV to Env by @sivchari in https://github.com/sivchari/govalid/pull/45
- separate docs by @sivchari in https://github.com/sivchari/govalid/pull/46
- update docs by @sivchari in https://github.com/sivchari/govalid/pull/47
- fix test by @sivchari in https://github.com/sivchari/govalid/pull/48
- add benchmark to compete other major Go validation libraries by @sivchari in https://github.com/sivchari/govalid/pull/49

## [v1.0.0](https://github.com/sivchari/govalid/commits/v1.0.0) - 2025-07-10
