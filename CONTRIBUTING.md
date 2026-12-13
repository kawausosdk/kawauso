# Contributing to Kawauso

Thank you for helping build private, non-custodial payment infrastructure.

## Core Invariants
Every contribution must preserve:
- **Zero custody & zero identity:** No accounts, no user tracking, and destination wallets stay encrypted inside URL `#fragment` payloads.
- **Tor-first privacy:** Community relay nodes never fall back to clearnet on Tor circuit timeouts.
- **Strict Rust safety:** Files in `verify/` and `node/` stay under 150 lines, enable workspace lints, and forbid `.unwrap()`, `.expect()`, `panic!()`, `todo!()`, and `unimplemented!()`.

## Submitting Changes
1. Pick an open issue (look for `Good First Issue` or `Help Needed`) or start a thread in [Discussions](https://github.com/kawausosdk/kawauso/discussions).
2. Open a pull request in the relevant linked repository (`verify`, `node`, `js`, `python`, `go`, `rust`, `php`, or `plugins`) or here for umbrella updates.
3. Ensure CI checks pass before requesting review.

## Security Disclosures
Please report security vulnerabilities responsibly to `support@kawauso.app` rather than opening a public issue.
