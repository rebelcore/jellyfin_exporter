# Changelog

## 1.6.1
* [ENHANCEMENT] Add `--jellyfin.token-file` (`JELLYFIN_TOKEN_FILE`) to read the API token from a file, such as a Docker or Kubernetes secret; it is read again on every scrape, so a rotated token takes effect without a restart #134
* [ENHANCEMENT] Stop at startup when the API token is empty or only whitespace, or the token file can't be read, instead of failing every scrape #134
* [BUG FIX] Emit `jellyfin_up` as 0 when the Jellyfin settings can't be read, such as a token file removed while the exporter runs, instead of leaving it out of the scrape #134
* [CLEANUP] Upgrade Go toolchain to 1.27.4
* [CLEANUP] Update dependencies (common 0.74.0, exporter-toolkit 0.21.0, go-systemd 22.8.0, kong 1.17.0, x/crypto 0.60.0, x/net 0.63.0)
* [CLEANUP] Update the embedded fallback CA roots to the 2026-12-02 bundle

## 1.6.0
* [CHANGE] Remove the `last_seen` and `total_play_time` labels from `jellyfin_activity_count`, which created a new series every minute #128
* [CHANGE] Build the container image from scratch; it holds only the exporter binary, has no shell and runs as user 65534
* [ENHANCEMENT] Add `jellyfin_activity_play_time_seconds` and `jellyfin_activity_last_seen_seconds` to the `activity` collector #128
* [ENHANCEMENT] Embed fallback CA roots, so `https://` Jellyfin addresses work without a system trust store
* [CLEANUP] Upgrade Go toolchain to 1.27.3
* [CLEANUP] Update dependencies (procfs 0.23.0, backoff 1.1.0)

## 1.5.3
* [CHANGE] Add a `session_id` label to `jellyfin_user_active` and the `jellyfin_now_playing_*` metrics
* [CHANGE] Add a `path` label to `jellyfin_storage_free_bytes` and `jellyfin_storage_used_bytes`
* [CHANGE] Replace kingpin with kong for command-line parsing; flags are unchanged, but `@file` arguments, `--help-long` and `--help-man` are no longer supported
* [BUG FIX] Report every session when several share the same labels, instead of dropping all but one with a "collected before" error #119
* [BUG FIX] Report every folder of a library that maps several folders, instead of only the first
* [BUG FIX] Emit `jellyfin_up` as 0 when the Jellyfin server is unreachable
* [BUG FIX] Stop reporting remuxing sessions in the `jellyfin_transcoding_*` metrics
* [BUG FIX] Trim whitespace from the API token and trailing slashes from `--jellyfin.address`
* [BUG FIX] Reject an invalid `--web.telemetry-path` at startup instead of panicking
* [BUG FIX] Return 400 for an `exclude[]` query that excludes every collector
* [BUG FIX] Reject a non-numeric `--collector.activity.days`
* [BUG FIX] Keep API error messages valid UTF-8 when truncating them
* [CLEANUP] Upgrade Go toolchain to 1.27.2
* [CLEANUP] Update dependencies (client_golang 1.25.0, common 0.72.1, exporter-toolkit 0.20.0)
* [CLEANUP] Update Alpine base image to 3.24.2
* [CLEANUP] Group Dependabot updates and add a 7-day release cooldown
* [CLEANUP] Fix the integration tests and tidy collector internals

## 1.5.2
* [ENHANCEMENT] Add `--web.enable-pprof` flag to expose pprof profiling endpoints (disabled by default)
* [BUG FIX] Fix a data race when a scrape request excludes every collector
* [BUG FIX] Only show profiling links on the landing page when pprof is enabled
* [ENHANCEMENT] Limit Jellyfin API response size to avoid unbounded memory use
* [ENHANCEMENT] Include the build version in the HTTP User-Agent
* [CLEANUP] Upgrade Go toolchain to 1.26.4
* [CLEANUP] Pin Alpine base image by digest
* [CLEANUP] Harden CI/GitHub workflows (timeouts, concurrency, vulnerability scanning)
* [CLEANUP] Add code documentation and refresh the README

## 1.5.1
* [CLEANUP] Upgrade Go toolchain to 1.25.10
* [CLEANUP] Pin Alpine base image to 3.23.4
* [CLEANUP] Improve CI/GitHub workflow security

## 1.5.0
* [FEATURE] Add `transcoding` collector (disabled by default)
* [FEATURE] Add `storage` collector (disabled by default)
* [FEATURE] Add `tasks` collector (disabled by default)
* [ENHANCEMENT] Add playback position, duration, remaining, and progress metrics to `playing` collector
* [ENHANCEMENT] Add server info and pending restart metrics to `system` collector
* [ENHANCEMENT] Add user account details (admin status, last access) and active session info to `users` collector
* [ENHANCEMENT] Improve error handling across collectors
* [ENHANCEMENT] Simplify session data sharing between collectors
* [CLEANUP] Major codebase refactor with consistent coding patterns
* [CLEANUP] Improved test coverage
* [CLEANUP] Upgrade Go toolchain and modules
* [CLEANUP] Improve CI/GitHub workflows

## 1.4.0
* [ENHANCEMENT] Add env based flags
* [CLEANUP] Go mods, docker alpine and GitHub automation upgrades

## 1.3.9
* [ENHANCEMENT] Add activeWithinSeconds query to session api calls

## 1.3.8
* [ENHANCEMENT] Improve all collectors to work better with the jellyfin api

## 1.3.7
* [ENHANCEMENT] Improve user collection
* [CLEANUP] Mods upgrade

## 1.3.6
* [ENHANCEMENT] Improve error handling

## 1.3.5
* [ENHANCEMENT] Expose the type of stream (direct or transcoded) #33
* [ENHANCEMENT] Playback state #34
* [CLEANUP] Mods & docker alpine upgrade

## 1.3.4
* [BUG FIX] Return nil when user ip now present
* [BUG FIX] Only include season and episode info if found

## 1.3.3

* [ENHANCEMENT] Add device name to now playing records
* [CLEANUP] Mods upgrade

## 1.3.2

* [ENHANCEMENT] Add kubernetes example
* [CLEANUP] Mods upgrade

## 1.3.1

* [ENHANCEMENT] Upgrade logging to use `slog`
* [CLEANUP] Improve GitHub workflows

## 1.3.0

* [FEATURE] Add activity collector

## 1.2.0

* [FEATURE] Add playing collector

## 1.1.0

* [FEATURE] Add users collector
* [CLEANUP] Clean collector code

## 1.0.0

Initial Release

* [FEATURE] Add system collector
* [FEATURE] Add media collector
