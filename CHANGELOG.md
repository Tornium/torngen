# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Fixed
- Fixed parse order of child types in `oneOf`, `allOf`, and `anyOf`
- \[Elixir\] Fixed spacing of parameters and response modules in generated path modules
- \[Elixir\] Fixed validating and parsing of required keys
- \[Python\] Fixed `**kwargs` incorrectly typing the parameter type of a path
- \[Python\] Fixed the `BaseSchema` including a dead `parse` abstract static method

## 0.1.11 - 2026-10-06
### Added
- Added `:response_type` to the `Torngen.Spec.Path` to support CSV responses

### Fixed
- \[Elixir\] Fixed `inspect/2` on some schemas shortening the generated code with `...`
- \[Elixir\] Fixed object validation failing when parsing

### Removed
- Removed non-JSON responses from the code generation

## 0.1.10 - 2026-27-03
### Added
- \[Elixir\] Added `moduledoc/0` to the `Torngen.Client.Path.*` template

### Fixed
- \[Python\] Fixed typing of the variadic path parameter in `BaseQuery.select`

## 0.1.9 - 2026-21-03
### Added
- \[Elixir\] Added `response_modules/0` to the `Torngen.Client.Path.*` template

## 0.1.8 - 2026-17-03
### Added
- \[Python\] Added parsing and type validation of `typing.Dict` types
- \[Python\] Added type validation of primitives
- Added parsing of `schema`-typed parameter specifications

### Fixed
- \[Python\] Fixed relative imports

## 0.1.7 - 2026-28-01
### Fixed
- \[Elixir\] Fixed validation in `allOf`
- \[Elixir\] Fixed parsing and validation of valid types in `oneOf`

## 0.1.6 - 2026-01-01
### Fixed
- \[Elixir\] Fixed representation and parsing of non-required object keys
- \[Python\] Fixed representation and parsing of nested `allOf` code generation
- \[Python\] Fixed parsing of the `typing.Any` representation

## 0.1.5 - 2025-12-05
### Added
- \[Elixir\] Added code generation for `oneOf` (#1)

### Fixed
- \[Elixir\] Fixed missing validation and parsing for enums

## [0.1.4] - 2025-09-23
### Added
- Added parsing for objects with non-required keys

### Fixed
- Fixed parsing of embedded objects
- Fixed representation of untyped objects (#8)

## [0.1.3] - 2025-07-31
### Added
- Added python code generation

### Changed
- Changed newline characters in path to use space characters
- Changed inline Elixir object code generation to use atoms instead of strings for keys

### Fixed
- Fixed unnecessary required `:out_dir` configuration for compile-time

## [0.1.2] - 2025-07-04
### Fixed
- Fixed priv loading for CI/CD

## [0.1.1] - 2025-07-04
### Fixed
- Fixed missing reason in Elixir generation of `@deprecated` tags for parameters
- Fixed missing `validate?/2` of `Torngen.Client.Schema` for the `:object`, `:one_of`, and `:all_of` types (#3)

### Removed
- Removed deprecated `normalize_string`

## [0.1.0] - 2025-05-31
### Added
- Added Torn APIv2 Open API specification parsing
- Added Torn APIv2 code generation for Elixir

