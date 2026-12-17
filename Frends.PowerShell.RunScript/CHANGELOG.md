# Changelog

## [2.1.0] - 2026-12-17
### Important

- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature is not available and will be added in a future Frends release.
### Changed

- Added automatic migration for Task parameters from 1.x to 2.0.0.

## [2.0.0] - 2026-10-15 (UNLISTED, use 2.1.0)
> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 2.1.0 instead. Existing 2.0.0 installations can remain as they are.
### Changed
- **[Breaking Change]** The script output is now returned in the `Output` property of the Task result (previously `Result`).
- **[Breaking Change]** The Task parameters are now named `Input` and `Options`, and the Task returns a `Result` object.
### Added
- `Success` and `Error` properties in the Task result.
- `ThrowErrorOnFailure` and `ErrorMessageOnFailure` options. By default, the Task still throws when script execution fails; when `ThrowErrorOnFailure` is false, a failed result is returned instead.
- Completed the documentation of the Task.

## [1.3.0] - 2026-09-23
### Added
- Option to execute scripts with a custom PowerShell executable. New option can't use shared session, but can have execution policy set
### Changed
- Updated PowerShell to 7.4.20
- Update target framework to .NET 8.0
- `ReadFromFile = true` now executes the script file directly, preserving `$PSCommandPath`, `$PSScriptRoot`, and relative dot-sourcing; inline scripts continue to run as script text.

## [1.2.0] - 2024-10-09
### Changed
- Added explicit reference to Microsoft.Management.Infrastructure

## [1.1.0] - 2024-10-08
### Changed
- Updated PowerShell version to 7.2.23

 [1.0.2] - 2022-12-21
### Changed
- Memory leak fix.

# [1.0.1] - 2022-03-04
### Changed
- Targeting changed to only include .NET 6.0 (removed .NET Standard 2.0)

## [1.0.0] - 2022-02-25
### Added
- Initial implementation
