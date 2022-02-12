## [EntityFramework package]

_From versions > [3.0.0] please check it [changelog](https://github.com/ChustaSoft/DBAccess/blob/main/changelog.md) file._

### [3.0.0]
- Added support to .NET 5.0
- SelectablePropertiesBuilder refactorized, syntax in queries changed
- Documentation improved

### [2.0.2]
- Allowed Queryables from AsyncRepository

### [2.0.1]
- GetSingleAsync Behaviour align on IAsyncRepository like in IRepository

### [2.0.0]
- Added new abstractios for Builder filtering Actions, improving queries syntax
- Added TakeFrom method allowing to filter starting from a condition, being discriminator entitie inclusive or not
- Descending sort added
- Full CRUD implementation for AsyncRepositories
- IAsyncRepository adds support for IAsyncEnumerable on .NET Core 3.1

### [1.0.0]
- Released version with changes explained in rc versions
- Fixed error when casting default repositories

### [1.0.0-rc.1]
- Removed restriction on CommonNET IKeyable interface
- Provided default implementations for Guid Keys
- Added configuration for .NET Framework with Unity container

### [1.0.0-rc]
- First package published:
  - UnitOfWork implementation provided
  - IRepositoryBase implementation provided
  - IAsyncRepositoryBase implementation provided
  - IQueryableExtensions extension methods provided for pagination, included properties, filters and sorting
  - Configuration provided for .NET Core projects


## [Abstractions package]

### [3.0.0]
- Added support to .NET 5.0
- SelectablePropertiesBuilder refactorized, syntax in queries changed
- Documentation improved

### [2.0.0]
- Added new abstractios for Builder filtering Actions, improving queries syntax
- Descending sort added
- IAsyncRepository adds support for IAsyncEnumerable on .NET Core 3.1
- Query property exposed from IReadonlyRepository

### [1.0.0]
- Released version with changes explained in rc versions
- Fixed error when casting default repositories

### [1.0.0-rc.1]
- Removed restriction on CommonNET IKeyable interface
- Provided default interfaces for Guid Keys
- Added configuration for .NET Framework with Unity container

### [1.0.0-rc]
- First package published:
  - IUnitOfWork interface provided
  - IRepositoryBase interface provided
  - IAsyncRepositoryBase interface provided