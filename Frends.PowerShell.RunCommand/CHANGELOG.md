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
- **[Breaking Change]** The Task's parameter and result types were renamed to follow the Frends Task standard (`Input`, `Options` and `Result`). Existing process definitions may need to be re-saved.
- **[Breaking Change]** The `Result` property of the Task result was renamed to `Results`. Update any references such as `#result.Result` to `#result.Results`.
- Added `ThrowErrorOnFailure` and `ErrorMessageOnFailure` options. By default, the Task still throws on failure; when `ThrowErrorOnFailure` is disabled the Task returns a result with `Success` set to false and the failure details in `Error`.
- Added `Success` and `Error` properties to the Task result.
- Added missing documentation to the Task.

## [1.3.0] - 2026-09-29
### Added
- Option to execute commands with a custom PowerShell executable. Custom PowerShell executions cannot use a shared session and can set an execution policy.
### Changed
- Updated PowerShell to 7.4.20.
- Updated target framework to .NET 8.0.

## [1.2.0] - 2024-10-09
### Changed
- Added explicit reference to Microsoft.Management.Infrastructure
- 
## [1.1.0] - 2024-10-08
### Changed
- Updated PowerShell version to 7.2.23

## [1.0.2] - 2022-12-29
### Fixed
- Memory leak fix by unloading assembly context after Task execution.

## [1.0.1] - 2022-03-07
### Changed
- Targeting changed to only include .NET 6.0 (removed .NET Standard 2.0)

## [1.0.0] - 2022-03-04
### Added
- Initial implementation
