# yaml-rt changelog

## Unreleased

## 0.3.5 - 2026-12-28

- Require `yaml-rt-core` 0.3.6 to expose `YamlDoc::replace_many_at` and pick up
  parser and editing optimizations and the resource limit fix for commits.

## 0.3.4 - 2026-11-22

- Pick up parser and round-trip editing fixes from core and multiline literal
  output when the `serde` feature is enabled.

### Dependencies

- Update `yaml-rt-core` (normal) requirement from `^0.3.3` to `^0.3.5`.
- Update `yaml-rt-serde` (normal) requirement from `^0.3.2` to `^0.3.4`.

## 0.3.3 - 2026-10-17

### Features

* **release:** support independent package releases (6cc386c)

### Documentation

* add badges to crate readmes (b0316e1)
* add crate-specific readmes and usage guidance (20fd67e)

### Dependencies

- Update `yaml-rt-core` (normal) requirement from `^0.3.2` to `^0.3.3`.

## Historical releases

Version 0.3.2 is the migration baseline for independent releases.
Earlier synchronized release history is preserved in the
[root changelog](../../CHANGELOG.md). That archive includes workspace changes
and does not imply that every package changed in each release.
