# Changelog

## 4.0.5 - 2026-12-29

### Changes
- Microsoft.EntityFrameworkCore updated to version 10.0.16.
- Microsoft.EntityFrameworkCore.Relational updated to version 10.0.16.
- Microsoft.EntityFrameworkCore.SqlServer updated to version 10.0.16.
- Microsoft.EntityFrameworkCore.InMemory updated to version 10.0.16.
- Microsoft.NET.Test.Sdk updated to version 18.13.0.
- Removed the pinned transient package System.Security.Cryptography.Pkcs.

## 4.0.4 - 2026-11-23

### Changes
- Microsoft.EntityFrameworkCore updated to version 10.0.15.
- Microsoft.EntityFrameworkCore.Relational updated to version 10.0.15.
- Microsoft.EntityFrameworkCore.SqlServer updated to version 10.0.15.
- System.Security.Cryptography.Pkcs updated to version 10.0.15.

## 4.0.3 - 2026-11-02

### Added

- No new functionality added.

### Changes

- Microsoft.EntityFrameworkCore updated to version 10.0.14.
- Microsoft.EntityFrameworkCore.Relational updated to version 10.0.14.
- Microsoft.EntityFrameworkCore.SqlServer updated to version 10.0.14.
- Microsoft.EntityFrameworkCore.InMemory updated to version 10.0.14.
- Microsoft.NET.Test.Sdk updated to version 18.11.0.

## 4.0.2 - 2026-10-30

### Added

- No new functionality added.

## Changes

- Microsoft.EntityFrameworkCore updated to version 10.0.13.
- Microsoft.EntityFrameworkCore.SqlServer updated to version 10.0.13.
- Microsoft.EntityFrameworkCore.InMemory updated to version 10.0.13.
- Microsoft.EntityFrameworkCore.Relational updated to version 10.0.13.
- Transient package System.Security.Cryptography.Pkcs pinned to version 10.0.14.

## 4.0.1 - 2026-10-05

### Added

- No new functionality added

### Changes

- Microsoft.EntityFrameworkCore updated to version 10.0.12
- Microsoft.EntityFrameworkCore.Relational updated to version 10.0.12
- Microsoft.EntityFrameworkCore.SqlServer updated to version 10.0.12
- Microsoft.EntityFrameworkCore.InMemory updated to version 10.0.12
- Microsoft.NET.Test.Sdk updated to version 18.10.1

## 4.0.0 - 2026-05-07

### Added

- No new functionality added

### Changes

- All projects and test project upgraded to .NET 10.
- All nuget dependencies updated to latest versions.
- Added shared README reference for each NuGet package to `Directory.Build.Props`.
- Conslidated shared properties into `Directory.Build.Props` and removed from individual projects.
- Removed redundant version in test project.
- Replace xunit with xunit.v3 in test project.
- Replace FluentAssertions with Shouldly in test project.
- `Audacia.CodeAnalysis.Analyzers.Helpers` now referenced as private asset.

## 3.0.5 - 2025-05-01

### Fixed

- Made enum properties on `AuditEntry` non-nullable again

## 3.0.4 - 2024-11-26

### Fixed

- Made `ReadDataRepository` unsealed so that external consumers can continue to make child classes.

## 3.0.3 - 2024-11-21

### Added

- No new functionality added

### Changed

- No functionality changed

### Fixed

- Updated vulnerable dependencies ([#6](https://github.com/audaciaconsulting/Audacia.DataAccess/pull/6))

## 3.0.2 - 2024-08-02

### Added

- No new functionality added

### Changes

- Added null checks to throw exceptions on required fields ([08ca56b](https://github.com/audaciaconsulting/Audacia.DataAccess/pull/4/commits/08ca56bf1f5e2c382c84ec117fd92d23e26f0512))

## 3.0.1 - 2024-07-09

### Added

- No new functionality added

### Changes

- Resolved some code analysis errors ([cb8179a](https://github.com/audaciaconsulting/Audacia.DataAccess/pull/3/commits/cb8179a7a52fc9e29cb9865ef639c05b62528f31))

## 3.0.0 - 2024-05-20

### Added

- No new functionality added

### Changes

- Upgraded solution to .Net 8 ([2fe8763](https://github.com/audaciaconsulting/Audacia.DataAccess/pull/1/commits/2fe876371ee706b19ffff494c17819f129f08f35))
