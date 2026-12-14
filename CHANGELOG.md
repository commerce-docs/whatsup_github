# Changelog

## 2.1.2

### Bug fixes

- Preserved asterisks in `whatsnew` descriptions, so wildcard identifiers such as `MAGENTO_DC_*`, Markdown emphasis, inline code, links, and leading `*` list markers are no longer altered. Only carriage returns are removed.

### Maintenance

- Updated `addressable` to 2.10.0 and `rack` to 3.2.9 to address reported security vulnerabilities
- Updated Ruby to 3.4.13 for upstream security fixes
- Pinned test workflow actions to commit SHAs, disabled persisted checkout credentials, and removed an unused permission
- Added Dependabot updates for Bundler and GitHub Actions with a 7-day cooldown
- Moved development dependencies from the gemspec to the `Gemfile` and resolved RuboCop offenses

## 2.1.1

### Bug fixes

- Deduplicated pull requests that match multiple labels so each PR appears once in the output

## 2.1.0

### New features

- Added a `custom` `output_format` that renders rows through a project-supplied Mustache template (`templates.custom` / `custom_output` config keys)
- `markdown` output now renders through a Mustache template instead of hand-built strings

### Testing

- Added RSpec coverage (SimpleCov, WebMock) across Config, Client, EnterpriseClient, Pulls, RowCollector, Row, Runner, CLI, and the output formatters
- Replaced Cucumber and Aruba with RSpec integration tests covering config validation, output formats, and the enterprise SSRF guard
- Included offline VCR replay of recorded GitHub API responses in the default test suite
- Added fixture-based regression tests for nested template paths and directory-symlink escapes

## 2.0.0

### Breaking changes

- Removed `membership` field from YAML output and configuration — the org-membership check has been removed entirely
- Enterprise hostname must now be set via the `WHATSUP_GITHUB_ENTERPRISE_HOSTNAME` environment variable instead of the `enterprise` key in `.whatsup.yml`, so the config file is safe to commit to git
- Enterprise PR links in generated output now use the format `enterprise:org/repo/pull/N` instead of the internal hostname URL, hiding the private hostname from committed files

### New features

- GitHub Enterprise Cloud (GHEC) support — `WHATSUP_GITHUB_ENTERPRISE_HOSTNAME` defaults to `github.com` (GHEC) when unset
- PR data fetching replaced N+1 REST calls with a single GraphQL `nodes(ids: [...])` batch query for a significant performance improvement
- Query logging is now opt-in: set `DEBUG=1` to print GitHub search queries to stderr
- Unauthenticated mode now warns at startup and reminds how to set credentials
- `.netrc` file permission check warns when the file is world-readable

### Security fixes

- YAML configuration is now loaded with `safe_load` to prevent arbitrary object deserialization
- Config file path validated against path traversal (`..` and absolute paths rejected)
- Enterprise hostname validated against an allowlist regex; private/internal IP ranges are blocked
- `.netrc` path resolved with `File.expand_path('~/.netrc')` for correctness in containerized environments

### Bug fixes

- `faraday-retry` promoted from development to runtime dependency — fixes missing-gem warning for consumers

### Maintenance

- Updated all dependencies to their latest compatible versions

## 1.2.0

Maintenance:

- Upgraded octokit dependency from ~> 8.0 to ~> 10.0
- Upgraded cucumber dependency from ~> 9.1 to ~> 10.1
- Updated all dependencies to their latest compatible versions

## 1.0.1

Fixes:

- Fixed bug with missing whatsnew in enterprise repos

## 1.0.0

### General

- Major version release with significant updates
- Updated gemspec dependencies
- Updated Ruby requirement to >= 2.7.0
- Updated octokit to ~> 6.0
- Updated thor to ~> 1.2

### CLI improvements

- Added version CLI option
- Removed default option to make 'help' option default

### Testing

- Added test for 'version' CLI option
- Updated tests to run with rake by default
- Added code testing workflow
- Removed Travis CI workflow

### Bug fixes

- Fixed GitHub API query requirement to include 'is:pull-request'
- Updated search query as required by GitHub API

## 0.5.0

Fixes:

- Fixed bug "422 - Query must include 'is:issue' or 'is:pull-request'"

Maintenance:

- Updated gemspec dependencies
- Updated Ruby requirement to >= 2.7.0
- Updated octokit to ~> 6.0
- Updated thor to ~> 1.2
- Updated development dependencies (aruba, bundler, cucumber, rspec, fileutils, faraday-retry)

## 0.4.2

Fixes:

- Fixed a bug with non-working membership

Maintenance:

- Added code linting

## 0.4.1

- Added authentication via an environment variable `WHATSUP_GITHUB_ACCESS_TOKEN`

## 0.4.0

### General

- Loading more data about pull requests via API
- Loading data about configured organization members via API
- Upgraded gem specs
- Removed non-working tests. TODO: Add tests for the output file.

### New configuration option

Added `membership` to configuration. Value: name of an organization to check membership of a contributor.

### New output data

Added `merge_commit`, `labels`, and `membership` to YAML output.
Values for `membership`:
    - `true` if contributor is a member of the configured organization
    - `false` if not a member
    - empty if not configured

## 0.3.1

- Added `contributor` and `profile` output data.

## 0.3.0

- Added "magic word" to configuration file
- Added the requested GitHub query to terminal output (#13)
- Fixed the issue with empty description (#21)

## 0.2.0

- Implemented two types of labels in configuration: 'optional' and 'required'.

## 0.0.1

The tool is released as a gem.
