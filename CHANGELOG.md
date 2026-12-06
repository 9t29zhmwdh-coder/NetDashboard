# Changelog

All notable changes to NetDashboard will be documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.0.13] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.0.12, each with green checks:

- chore(ci): Bump the actions group across 1 directory with 6 updates (#56)
- ci(dependabot): monatlich und gruppiert (#59)
- chore(ci): Bump the actions group with 5 updates (#60)
- chore(deps): Bump the nuget group with 3 updates (#61)

---

## [1.0.12] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.0.11, each with green checks:

- chore(deps): Bump the nuget group with 2 updates (#50)
- chore(ci): Bump the actions group with 4 updates (#51)

---

## [1.0.11] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.0.10] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.0.9, each with green checks:

- chore(deps): Bump the nuget group with 1 update (#46)
- chore(ci): Bump the actions group with 3 updates (#47)

---

## [1.0.9] - 2026-09-27

### Changed

Dependency and CI updates merged since v1.0.8, each with green checks:

- chore(deps): Bump xunit.runner.visualstudio from 3.1.5 to 4.0.0 (#40)
- chore(ci): Bump the actions group across 1 directory with 4 updates (#41)
- chore(deps): Bump the nuget group with 1 update (#43)

---

## [1.0.8] - 2026-09-25

### Security

- The release workflow no longer pastes the manual `version` input into its PowerShell script. It reaches the script through an environment variable, and anything but a plain version number (`1.2.3` or `1.2.3-rc.1`) stops the build, because later steps put the version into command lines.

---

## [1.0.7] - 2026-08-01

### Fixed

- Dependency groups outside `github-actions` now carry `update-types: ["minor", "patch"]`, so a major version arrives as its own pull request. Without it, a breaking change gets bundled with a dozen harmless patches: the combined diff cannot be reviewed honestly, and one incompatible package blocks every other update in the group, including a security patch that is needed at once. The template in `engineering-standards` has documented this since it happened; this repository had not applied it.

---

## [1.0.6] - 2026-07-31

### Changed

- Both READMEs now open with the situation the tool collapses, which is checking MX, SPF, DKIM and DMARC across four sites and then repeating it against a second resolver, rather than listing the four areas the window covers. A short paragraph says that anyone comfortable with `dig` and `nslookup` gets the same answers and scripts them better, and the Windows-only constraint is now stated on the first screen instead of implied by a badge.

---

## [1.0.5] - 2026-07-29

### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.

---

## [1.0.4] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.0.3:

- chore(ci): bump the actions group across 1 directory with 4 updates
- chore(deps): Bump coverlet.collector and 4 others

---

## [1.0.3] - 2026-07-28

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup skips pull requests that touch no code of a given language, so a dependency pull request changing only a lock file reported `skipping` on the required checks forever and could never be merged. The workflow runs on every pull request regardless of what changed and uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged.

## [1.0.2] - 2026-07-28

### Added

- `.github/dependabot.yml`, with grouped weekly updates. The file was missing, and without it there are no version updates at all: repository security alerts only fire for disclosed vulnerabilities. Follows `engineering-standards` v0.10.0.

### Fixed

- Note: this is the only repository in the portfolio whose default branch is `master` rather than `main`. Left as is here, since renaming a default branch touches the ruleset, existing clones and every link that points at it.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Initial xUnit suite for the DNS/mail/network-check logic (59 tests) with coverage reporting in CI.
- Fixed the UI defaulting to German on launch; English is now the default per this portfolio's i18n standard.
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-17

First stable release: a real, packaged, installable distribution
(`NetDashboard-Setup-*.exe`, attached to every GitHub Release) already
exists for end users, the prerequisite for a 1.0 release per this
portfolio's own SemVer discipline.

## [0.1.11] - 2026-07-17

### Changed
- CI: added an explicit `permissions: contents: read` block to the workflow(s) that were missing one (CodeQL `actions/missing-workflow-permissions`), narrowing the default GITHUB_TOKEN scope.

## [Unreleased]

## [0.1.10] - 2026-07-12

### Added

- Release workflow (`release.yml`) that publishes a framework-dependent build and packages it with Inno Setup into `NetDashboard-Setup-*.exe`, attached to a GitHub Release on every `v*.*.*` tag push. Previously there was no prebuilt installer; users had to build from source.
- README download section (EN + DE) pointing to the Releases page.

### Fixed

- Pinned `actions/checkout` and `actions/setup-dotnet` in `ci.yml` to a commit SHA instead of a mutable tag, per the portfolio's supply-chain integrity standard.

## [0.1.9] - 2026-07-11

### Fixed

- Removed an eszett and em-dashes/en-dashes across the repo (TEMPLATE_NOTES.md, MainWindow.xaml.cs, GETTING_STARTED.md/.de.md, SKELETON.md, Services/NetworkService.cs, CONTRIBUTING.md), including the DE/EN/FR in-app help text. Swiss German orthography.

## [0.1.8] - 2026-07-11

### Added

- Documented Dual-Licensing assessment (Community-only) in ROADMAP.md.

## [0.1.7] - 2026-07-11

### Fixed

- Replaced the unmonitored security@raystudio.ch email in SECURITY.md with a GitHub Security Advisory link, matching the rest of the portfolio.

## [0.1.6] - 2026-07-11

### Fixed

- Updated actions/checkout and actions/setup-dotnet to their latest major versions in CI, since GitHub is deprecating the Node.js 20 runtime and older action versions were being forced onto Node 24 and crashing during post-run cleanup.

## [0.1.5] - 2026-07-11

### Fixed

- Corrected README hero section: only the title image and title stay centered, tagline and badges are now left aligned like the rest of the document

## [0.1.4] - 2026-07-10

### Fixed

- Removed em-dashes from CHANGELOG.md date headers, replaced with plain hyphens

## [0.1.3] - 2026-07-10

### Fixed

- Added missing `<Version>` element to NetDashboard.csproj so the assembly version tracks the release tag (was previously untracked in code)

## [0.1.2] - 2026-07-10

### Fixed

- Removed a duplicate "New here? -> beginners guide" callout from README.md and README.de.md (was shown twice in both)

## [0.1.0] - 2026-06-15
### Added
- Initial import: WPF dark-theme UI (.NET 8)
- Network diagnostics module
- Mail toolkit (SMTP/IMAP)
- Multi-language support (DE/EN/FR)
