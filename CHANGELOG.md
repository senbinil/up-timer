# Changelog

## [Unreleased]

## [0.6.3] - 2026-12-19

### Security

- Bump `crass` from 1.0.8 to 1.0.10 (transitive via `loofah`), fixing:
  - `preserve_hacks` incorrectly tokenizes `*` within names, enabling CSS sanitizer bypass (GHSA-cpc4-vxpc-8mf7)
  - Incorrect serialization of adjacent tokens enables CSS sanitizer bypass (GHSA-r354-rvfx-wqvc)

### Dependencies

- Bump puma from 8.1.4 to 8.2.0
- Bump resend from 1.22.0 to 1.23.1
- Bump image_processing from 2.2.2 to 2.3.1 and update the Gemfile requirement to `~> 2.3`
- Bump net-imap from 0.6.8 to 0.6.9
- Bump selenium-webdriver from 4.54.0 to 4.55.0
- Bump mini_magick from 5.4.0 to 5.4.1
- Bump pg from 1.7.0 to 1.7.1
- Bump debug from 1.11.1 to 1.11.2
- Update transitive/default gems: bigdecimal 4.1.3 to 4.1.4, date 3.6.0 to 3.7.1, erb 6.0.7 to 6.1.0, io-console 0.9.5 to 0.9.6, prism 2.1.0 to 2.3.0, rbs 4.2.0 to 4.3.0, and reline 0.7.0 to 0.8.0

## [0.6.2] - 2026-12-12

### Security

- Bump `rack` from 3.2.8 to 3.2.9 (transitive), fixing:
  - CVE-2026-142590
  - CVE-2026-142594
- Bump `websocket-driver` from 0.8.2 to 0.9.2 and `websocket-extensions` to 0.3.0 (transitive), fixing:
  - GHSA-pf93-24xc-xgxc
  - CVE-2026-140015
  - CVE-2026-144293
  - CVE-2026-144294
- Bump `addressable` from 2.9.2 to 2.10.0 (transitive), fixing 14 advisories
  (CVE-2026-141524 through CVE-2026-141536) covering template variable
  reassignment, ReDoS in URI templates, IDNA and bidi host spoofing in
  `display_uri`, and `URI#origin=`/`URI#hostname` parsing

### Dependencies

- Bump puma from 8.1.2 to 8.1.4
- Bump resend from 1.20.0 to 1.22.0
- Bump selenium-webdriver from 4.53.0 to 4.54.0
- Bump image_processing from 2.2.0 to 2.2.2
- Bump pagy from 43.8.5 to 43.8.9
- Bump tilt from 2.9.0 to 2.10.0
- Bump mailgun-ruby from 1.4.6 to 1.4.7
- Bump chartkick from 5.3.0 to 5.3.1

### Documentation

- Sync a container-focused overview to Docker Hub from `DOCKERHUB.md` (#210)
- Bump the Docker Hub description action to v5 (#211)
- Document the guided installer in the Docker Hub overview (#212)
- Add a shield logo hero header to `README.md` (#224)
- Add a ready-to-upload Docker Hub avatar asset (#226)

## [0.6.1] - 2026-11-28

### Security

- Bump `net-ssh` from 7.3.8 to 7.3.10 (transitive via `kamal`), fixing:
  - `@revoked` known_hosts entries treated as valid pinned host keys (High) (GHSA-hjwv-j52r-xcg7)
  - `Net::SSH::Proxy::HTTPS` disabling TLS certificate verification by default (GHSA-qcf4-j55x-72hv)

### Dependencies

- Bump bootsnap from 1.26.1 to 1.26.2
- Bump pagy from 43.8.2 to 43.8.5
- Bump puma from 8.0.3 to 8.1.2
- Bump resend from 1.19.0 to 1.20.0
- Bump selenium-webdriver from 4.52.0 to 4.53.0
- Bump thruster from 0.1.27 to 0.1.28

## [0.6.0] - 2026-11-21

### Security

- Upgrade Ruby to 4.0.10, which fixes a critical remote code execution vulnerability
  - CVE-2026-132825: remote code execution in Ruby 4.0.9 and earlier
- Bump `addressable` from 2.9.0 to 2.9.2, fixing seven advisories:
  - ReDoS in URI templates with multiple variables (CVE-2026-126352 / GHSA-9f42-57jx-vpp3)
  - ReDoS in URI templates with several exploded variables (GHSA-4w5q-wg7v-w6gp)
  - ReDoS in URI templates with certain exploded expressions (CVE-2026-126350 / GHSA-j82w-28jv-3pmj)
  - Denial of service in URI path normalization (CVE-2026-126351 / GHSA-qq38-m9mg-xjj5)
  - URI normalization resolving some dotted path segments to the wrong path (GHSA-8gmh-2hhj-2hv9)
  - `display_uri` showing misleading hosts with invalid Punycode A-labels (GHSA-9crm-g4mf-wc5j)
  - `display_uri` showing misleading hosts containing bidi and invisible characters (GHSA-539f-xcgw-2gjg)
- Bump `rodauth` from 2.48.0 to 2.51.0, fixing:
  - WebAuthn authentication challenges not bound to a session or single-use, allowing a captured assertion to be replayed (High) (GHSA-jv3v-q542-9c26)
  - OTP codes replayed on a later time step due to drift (GHSA-26qw-xq5q-hv9w)
- Bump `brakeman` from 8.1.0 to 8.1.1

### Changed

- Docker images now publish to `senbinil/up-timer`; the old `binilsn/up-timer`
  namespace stays available but no longer receives updates
  - Update image references in `docker-compose.yml`, installer-generated compose
    files, and deployment docs

### CI & Chore

- Add a `lint_markdown` CI job and `.markdownlint-cli2.jsonc` so Markdown is
  checked on every pull request

### Docs

- Fix all markdownlint findings across the documentation set (fence languages,
  blank lines around headings, lists and fences, hard tabs)

### Dependencies

- Bump tailwindcss-rails from 4.6.0 to 4.7.0
- Bump bootsnap from 1.26.0 to 1.26.1
- Bump selenium-webdriver from 4.51.0 to 4.52.0
- Bump sqlite3 from 2.10.1 to 2.10.2
- Bump rspec-rails from 8.0.4 to 8.1.0
- Bump resend from 1.18.0 to 1.19.0
- Bump solid_queue from 1.7.0 to 1.7.2
- Bump rails from 8.1.4 to 8.1.4.1
- Bump pagy from 43.8.1 to 43.8.2
- Bump puma from 8.0.2 to 8.0.3

## [0.5.3] - 2026-10-31

### Security

- Upgrade Ruby to 4.0.9, which fixes four regexp (Onigmo) compiler bugs
  - CVE-2026-89078: double free when parsing a pattern fails after an alternation
  - CVE-2026-93577 / CVE-2026-97229: integer overflow in the size of a compiled pattern
  - CVE-2026-110264: overflow of internal IDs in a pattern with many repeats
  - Only reachable when an application compiles attacker-controlled regular expressions; `Regexp.timeout` does not mitigate them
- Bump indirect `net-ssh` to 7.3.8 for the SSH agent and certificate authentication advisories in GHSAs qpg5-fx6p-8cq3, vxj5-fg65-x765, 3x7f-q7wf-fp73, ggxh-cfwq-5xqc, pfqh-p9vh-wx4p, r75w-7fhp-84w8 and rpq3-v334-f5pm

### Fixes

- Return one generic "invalid email or password" error for every login failure, so the response no longer reveals whether an address is registered
- Suppress the duplicate login error flash, leaving the form-level alert as the only message shown

### CI & Chore

- Label the signup login field as email and drop the unused master key from `.env.example`

### Docs

- Document the no-prefix release tag convention in the release instructions

### Dependencies

- Bump resend from 1.17.0 to 1.18.0
- Bump mailgun-ruby from 1.4.5 to 1.4.6
- Bump sqlite3 from 2.10.0 to 2.10.1
- Bump chartkick from 5.2.1 to 5.3.0
- Bump pagy from 43.7.1 to 43.8.1

## [0.5.2] - 2026-10-26

### Fixes

- Bump crass to 1.0.8 for GHSA-pq4g-8rxf-4g29

### Docs

- Add a debugging and deploy runbook to the troubleshooting guide
- Correct the ZJIT enablement steps for upgrades

### Dependencies

- Bump net-imap from 0.6.7 to 0.6.8
- Bump pagy from 43.7.0 to 43.7.1
- Bump sqlite3 from 2.9.6 to 2.10.0
- Bump rodauth-rails from 2.2.2 to 2.2.3
- Bump selenium-webdriver from 4.50.0 to 4.51.0
- Bump thruster from 0.1.26 to 0.1.27

## [0.5.1] - 2026-10-14

### Features

- Add opt-in ZJIT compiler support via the `ZJIT_ENABLE` environment variable
  - Set `ZJIT_ENABLE=true` (or `1`, case-insensitive) to launch app processes with Ruby's `--zjit` flag
  - Requires a Ruby built with `--enable-zjit` (the official `ruby:4.0` images qualify); other builds warn and continue without a JIT
  - While ZJIT is active, YJIT is disabled for that process — Ruby runs only one JIT at a time
- Forward `ZJIT_ENABLE` through the generated compose file and installer

### Fixes

- Honour `email_notify` for recovery mail
- Honour `MAIL_FROM` for outbound mail

### CI & Chore

- Run the ZJIT shell spec in CI

### Docs

- Document the `ZJIT_ENABLE` environment variable

## [0.5.0] - 2026-10-13

### Features

- Track outages as incidents, decoupled from alerts (#155)
- Add site settings and permissions with a registration toggle (#138)
- Add fleet status overview card to nodes index (#134, #135)

### Fixes

- Report last resolved incident, ignoring insignificant blips (#155)
- Rescue `RecordNotUnique` in admin settings update to prevent a 500
- Remove dead `SiteSetting` caching infrastructure and replace raw SVGs with Lucide
- Fix release draft tag prefix, header/body formatting, and nesting (#158, #159, #160, #161)
- Stop mail adapter specs mutating ActionMailer globals (#154)
- Clean up alert chart and add services empty state (#134, #135)

### ⚠️ Behavior Changes

- Default `down_threshold` for monitors changed from 1 to 2
- Registration now defaults to disabled (enforced via `site_settings`)
- Rename `/settings` route to `/profiles`

### CI & Chore

- Add release-drafter draft workflow (#157)
- Update `AGENTS.md` with installer shell tests
- Disable PR review workflow

### Docs

- Document registration controls and admin toggle in README (#162)
- Consolidate `agent.md` into `AGENTS.md` (#137)
- Restructure README for new users and fix outdated info (#156)

### Dependencies

- Bump rails from 8.1.3.1 to 8.1.4 (#147)
- Bump pg from 1.6.3 to 1.7.0 (#153)
- Bump solid_cable from 4.0.2 to 4.1.0 (#145)
- Bump image_processing from 2.0.3 to 2.2.0 (#130, #149)
- Bump pagy from 43.6.2 to 43.7.0 (#148)
- Bump resend from 1.13.0 to 1.17.0 (#132, #141, #144, #146)
- Bump selenium-webdriver from 4.48.0 to 4.50.0 (#140, #150)
- Bump mailgun-ruby from 1.4.4 to 1.4.5 (#152)
- Bump bootsnap from 1.25.0 to 1.26.0 (#133)
- Bump mini_magick from 5.3.3 to 5.4.0 (#131)
- Bump net-imap from 0.6.6 to 0.6.7 (#143)
- Bump mission_control-jobs from 1.2.0 to 1.3.1 (#142)
- Update brakeman to 8.1.0 and drop the version pin

## [0.4.4] - 2026-09-05

### CI & Chore

- Add up-reviewer for automated PR code reviews (#128)

### Dependencies

- Bump resend from 1.10.0 to 1.13.0 (#124)
- Bump thruster from 0.1.25 to 0.1.26 (#125)
- Bump pagy from 43.6.1 to 43.6.2 (#126)
- Bump selenium-webdriver from 4.47.0 to 4.48.0 (#127)
- Bump mission_control-jobs from 1.1.0 to 1.2.0 (#129)

## [0.4.3] - 2026-08-27

### Dependencies

- Bump bootsnap from 1.24.6 to 1.25.0 (#116)
- Bump rodauth-rails from 2.1.2 to 2.2.2 (#117)
- Bump thruster from 0.1.22 to 0.1.25 (#118)
- Bump image_processing from 2.0.2 to 2.0.3 (#119)
- Bump solid_queue from 1.4.0 to 1.7.0 (#120)
- Bump selenium-webdriver from 4.46.0 to 4.47.0 (#121)
- Bump solid_cable from 4.0.0 to 4.0.2 (#122)
- Bump resend from 1.7.0 to 1.10.0 (#123)

## [0.4.2] - 2026-08-20

### Features

- Switch Active Storage variants to ImageMagick (#115)

### Docs

- Document `/rails/db` volume shadowing fix (#114)

### Dependencies

- Bump image_processing from 1.14.0 to 2.0.2 (#3)
- Bump tailwindcss-rails from 4.4.0 to 4.6.0 (#37)
- Bump kamal from 2.11.0 to 2.12.0 (#38)
- Bump shoulda-matchers from 6.5.0 to 8.0.1 (#53)
- Bump rspec-rails from 7.1.1 to 8.0.4 (#54)
- Bump thruster from 0.1.21 to 0.1.22 (#55)
- Bump resend from 1.3.0 to 1.7.0 (#93)
- Bump selenium-webdriver from 4.44.0 to 4.46.0 (#94)
- Bump pagy from 43.5.6 to 43.6.1 (#95)
- Bump tilt from 2.7.0 to 2.8.0 (#96)

## [0.4.1] - 2026-08-04

### Fixes

- Upgrade Rails to 8.1.3.1 to patch an Active Storage CVE (#113)
- Stop shadowing the `/rails/db` volume so migrations deploy (#112)

## [0.4.0] - 2026-07-28

### Features

- Add human-friendly check interval input and display (#102)
- Replace map with geo-location details stored in JSONB (#103)

### Fixes

- Remove duplicate settings link from sidebar (#100)
- Unify shield icon (#111)

## [0.3.7] - 2026-07-19

### Fixes

- Auth form mobile padding (#99)

## [0.3.6] - 2026-07-19

### Features

- Extract FleetStatsService, switch to httpx, refactor dashboard broadcast (#97)

### Fixes

- Fix Mailgun API host not being forwarded to delivery method (#98)

_Note: tags 0.3.1–0.3.5 were released without changelog entries._

## [0.3.0] - 2026-07-16

### Features

- **Public Status Page**: Live updates via Turbo Streams, flash messages, improved Chartkick reinitialization after DOM updates, heat strip bars with Tippy tooltips
- **PostgreSQL Support**: DbAdapter pattern (`DB_PROVIDER=postgres`) for runtime database switching
- **UI**: Help modal on public page, remove help icon from auth pages
- **Deploy**: PostgreSQL support via compose override

### Fixes

- Fix Turbo Stream redirects on Firefox form submissions
- Fix Chartkick chart loss after Turbo Stream replacements (morph stream actions)
- Fix flash messages not appearing on public status page
- Fix logout button appearing on public status page header
- Fix redundant per-check broadcasts in MonitorCheckJob
- Fix Rodauth Sequel adapter selection for PostgreSQL compatibility
- Disable Turbo Drive on all form submissions to prevent redirect issues
- Fix chart cache and "Last 24 checks" label display

### CI & Chore

- Add PostgreSQL matrix to CI test job
- Add cancel-in-progress strategy for CI runs

### Docs

- Add adapter pattern documentation
- Add PostgreSQL deployment documentation
- Add broadcasting architecture documentation updates
- Update README with PostgreSQL config and email table header

## [0.2.18] - Earlier

- Previous stable release with core monitoring, alerting, and deploy infrastructure
