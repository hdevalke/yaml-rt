# yaml-rt-cli changelog

## Unreleased

## 0.3.6 - 2026-12-28

- Batch independent scalar replacements in a single query to reduce reparsing.

### Dependencies

- Require `yaml-rt-core` 0.3.6 for batched replacements.
- Raise the minimum `clap` version to 4.6.10.

## 0.3.5 - 2026-11-22

- Build the CLI with updated parser and round-trip editing behavior, including
  fixes for block scalars, omitted values, and alias bindings.
- Refresh locked dependencies, including `url` 2.5.9 and `yoke-derive` 0.8.4.

### Dependencies

- Update `yaml-rt-core` (normal) requirement from `^0.3.3` to `^0.3.5`.

## 0.3.4 - 2026-11-12

### Fixes

* **parser:** propagate multiline child source spans (9589e01), closes #5
* bound input and diagnostic resource usage (795da42)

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
