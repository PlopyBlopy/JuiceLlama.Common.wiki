# JuiceLlama.Common - Dependency Injection Extensions

## Overview

The `JuiceLlama.Common` library provides extension methods for automatic type registration and decorator pattern implementation using reflection. These methods simplify Dependency Injection configuration by scanning assemblies and registering appropriate types with their corresponding interfaces.

## Methods

### AddAssemblyTypes<TBase>

Registers types from the specified assembly that implement interfaces derived from `TBase` with scoped lifetime.

#### Signature

```csharp
public static IServiceCollection AddAssemblyTypes<TBase>(
    this IServiceCollection services, 
    Assembly assembly)
```

#### Parameters

- **`TBase`** (interface): The base interface type used to filter implementable interfaces
- **`services`** (`IServiceCollection`): The service collection to register the types with
- **`assembly`** (`Assembly`): The assembly to scan for types

#### Returns

- `IServiceCollection`: The service collection with registered types for method chaining

#### Exceptions

- `ArgumentNullException`: Thrown when `assembly` is null
- `ArgumentException`: Thrown when `TBase` is not an interface

#### Behavior

This method:
1. Scans the provided assembly for concrete classes
2. Excludes classes that implement `IDecorator` interface
3. Filters classes that implement `TBase` or its derived interfaces
4. For each matching class, finds the most specific derived interface (excluding `TBase` itself)
5. Registers the class as a scoped service with that interface

#### Example Usage

```csharp
// Register all repository implementations
services.AddAssemblyTypes<IRepository>(typeof(UserRepository).Assembly);

// Register all service implementations
services.AddAssemblyTypes<IService>(Assembly.GetExecutingAssembly());
```

#### Example Scenario

Given:
```csharp
interface IRepository { }
interface IUserRepository : IRepository { }
interface IProductRepository : IRepository { }

class UserRepository : IUserRepository { }
class ProductRepository : IProductRepository { }
class LoggingDecorator : IUserRepository, IDecorator { } // Excluded
```

Calling `AddAssemblyTypes<IRepository>(assembly)` will register:
- `UserRepository` as `IUserRepository` (scoped)
- `ProductRepository` as `IProductRepository` (scoped)

---

### AddAssemblyDecoratorTypes<TDecorator, TDecorated>

Registers decorators for implementations of the specified interface in the assembly, enabling the decorator pattern for dependency injection.

#### Signature

```csharp
public static IServiceCollection AddAssemblyDecoratorTypes<TDecorator, TDecorated>(
    this IServiceCollection services, 
    Assembly assembly)
```

#### Parameters

- **`TDecorator`** (interface): Marker interface that decorator classes must implement
- **`TDecorated`** (interface): Base interface for which decorators are applied
- **`services`** (`IServiceCollection`): The service collection to register the types with
- **`assembly`** (`Assembly`): The assembly to scan for types

#### Returns

- `IServiceCollection`: The service collection with registered decorators

#### Exceptions

- `ArgumentNullException`: Thrown when `assembly` is null
- `ArgumentException`: Thrown when `TDecorator` or `TDecorated` are not interfaces

#### Behavior

This method:
1. Finds all concrete classes in the assembly that implement `TDecorated` interface
2. Filters classes that implement `TDecorator` interface (decorator marker)
3. For each decorator class, finds the target interface for decoration
4. Registers the decorator for the found interface using the appropriate decoration method

#### Example Usage

```csharp
// Register all logging decorators for repositories
services.AddAssemblyDecoratorTypes<ILoggingDecorator, IRepository>(
    typeof(LoggingDecorator).Assembly);

// Register all caching decorators for services
services.AddAssemblyDecoratorTypes<ICachingDecorator, IService>(
    Assembly.GetExecutingAssembly());
```

#### Example Scenario

Given:
```csharp
interface IRepository { }
interface IUserRepository : IRepository { }
interface ILoggingDecorator { } // Marker interface

class UserRepository : IUserRepository { }
class LoggingUserRepository : IUserRepository, ILoggingDecorator { }
class CachingUserRepository : IUserRepository, ICachingDecorator { }
```

Calling `AddAssemblyDecoratorTypes<ILoggingDecorator, IRepository>(assembly)` will:
- Register `LoggingUserRepository` as a decorator for `IUserRepository`
- Ignore `CachingUserRepository` (wrong marker interface)
- Ignore `UserRepository` (not a decorator)

## Installation

Add the JuiceLlama.Common package to your project:

```xml
<PackageReference Include="JuiceLlama.Common" Version="1.0.0" />
```

## Requirements

- .NET 6.0 or later
- Microsoft.Extensions.DependencyInjection

## Best Practices

1. **Use meaningful base interfaces** to ensure proper type discovery
2. **Separate decorator classes** using marker interfaces for clear intent
3. **Organize assemblies strategically** to control scanning scope
4. **Combine with manual registration** for special cases

## Error Handling

Both methods validate inputs and throw appropriate exceptions:
- Null assembly parameter
- Non-interface generic type parameters
- Invalid type configurations

## Performance Considerations

- Assembly scanning uses reflection and should be used judiciously
- Consider caching results in production scenarios
- Limit assembly scanning to development or startup phases

---

*This documentation is for JuiceLlama.Common version 1.0.0*