# JuiceLlama.Common - Расширения для Dependency Injection

## Обзор

Библиотека `JuiceLlama.Common` предоставляет методы-расширения для автоматической регистрации типов и реализации паттерна декоратор с использованием рефлексии. Эти методы упрощают конфигурацию Dependency Injection путем сканирования сборок и регистрации соответствующих типов с их интерфейсами.

## Методы

### AddAssemblyTypes<TBase>

Регистрирует типы из указанной сборки, которые реализуют интерфейсы, производные от `TBase`, с временем жизни Scoped.

#### Сигнатура

```csharp
public static IServiceCollection AddAssemblyTypes<TBase>(
    this IServiceCollection services, 
    Assembly assembly)
```

#### Параметры

- **`TBase`** (интерфейс): Базовый тип интерфейса, используемый для фильтрации реализуемых интерфейсов
- **`services`** (`IServiceCollection`): Коллекция сервисов для регистрации
- **`assembly`** (`Assembly`): Сборка для сканирования типов

#### Возвращает

- `IServiceCollection`: Коллекция сервисов с зарегистрированными типами для цепочки вызовов

#### Исключения

- `ArgumentNullException`: Выбрасывается когда `assembly` равен null
- `ArgumentException`: Выбрасывается когда `TBase` не является интерфейсом

#### Поведение

Этот метод:
1. Сканирует указанную сборку для поиска конкретных классов
2. Исключает классы, которые реализуют интерфейс `IDecorator`
3. Фильтрует классы, которые реализуют `TBase` или его производные интерфейсы
4. Для каждого подходящего класса находит наиболее специфичный производный интерфейс (исключая сам `TBase`)
5. Регистрирует класс как сервис с временем жизни Scoped с этим интерфейсом

#### Пример использования

```csharp
// Регистрация всех реализаций репозиториев
services.AddAssemblyTypes<IRepository>(typeof(UserRepository).Assembly);

// Регистрация всех реализаций сервисов
services.AddAssemblyTypes<IService>(Assembly.GetExecutingAssembly());
```

#### Пример сценария

Дано:
```csharp
interface IRepository { }
interface IUserRepository : IRepository { }
interface IProductRepository : IRepository { }

class UserRepository : IUserRepository { }
class ProductRepository : IProductRepository { }
class LoggingDecorator : IUserRepository, IDecorator { } // Исключен
```

Вызов `AddAssemblyTypes<IRepository>(assembly)` зарегистрирует:
- `UserRepository` как `IUserRepository` (scoped)
- `ProductRepository` как `IProductRepository` (scoped)

---

### AddAssemblyDecoratorTypes<TDecorator, TDecorated>

Регистрирует декораторы для реализаций указанного интерфейса в сборке, включая паттерн декоратор для dependency injection.

#### Сигнатура

```csharp
public static IServiceCollection AddAssemblyDecoratorTypes<TDecorator, TDecorated>(
    this IServiceCollection services, 
    Assembly assembly)
```

#### Параметры

- **`TDecorator`** (интерфейс): Интерфейс-маркер, который должны реализовывать классы-декораторы
- **`TDecorated`** (интерфейс): Базовый интерфейс, для которого применяются декораторы
- **`services`** (`IServiceCollection`): Коллекция сервисов для регистрации
- **`assembly`** (`Assembly`): Сборка для сканирования типов

#### Возвращает

- `IServiceCollection`: Коллекция сервисов с зарегистрированными декораторами

#### Исключения

- `ArgumentNullException`: Выбрасывается когда `assembly` равен null
- `ArgumentException`: Выбрасывается когда `TDecorator` или `TDecorated` не являются интерфейсами

#### Поведение

Этот метод:
1. Находит все конкретные классы в сборке, которые реализуют интерфейс `TDecorated`
2. Фильтрует классы, которые реализуют интерфейс `TDecorator` (маркер декоратора)
3. Для каждого класса-декоратора находит целевой интерфейс для декорирования
4. Регистрирует декоратор для найденного интерфейса с использованием соответствующего метода декорирования

#### Пример использования

```csharp
// Регистрация всех декораторов логирования для репозиториев
services.AddAssemblyDecoratorTypes<ILoggingDecorator, IRepository>(
    typeof(LoggingDecorator).Assembly);

// Регистрация всех декораторов кэширования для сервисов
services.AddAssemblyDecoratorTypes<ICachingDecorator, IService>(
    Assembly.GetExecutingAssembly());
```

#### Пример сценария

Дано:
```csharp
interface IRepository { }
interface IUserRepository : IRepository { }
interface ILoggingDecorator { } // Интерфейс-маркер

class UserRepository : IUserRepository { }
class LoggingUserRepository : IUserRepository, ILoggingDecorator { }
class CachingUserRepository : IUserRepository, ICachingDecorator { }
```

Вызов `AddAssemblyDecoratorTypes<ILoggingDecorator, IRepository>(assembly)`:
- Зарегистрирует `LoggingUserRepository` как декоратор для `IUserRepository`
- Проигнорирует `CachingUserRepository` (неправильный интерфейс-маркер)
- Проигнорирует `UserRepository` (не является декоратором)

## Установка

Добавьте пакет JuiceLlama.Common в ваш проект:

```xml
<PackageReference Include="JuiceLlama.Common" Version="1.0.0" />
```

## Требования

- .NET 6.0 или новее
- Microsoft.Extensions.DependencyInjection
- Scrutor

## Рекомендации

1. **Используйте осмысленные базовые интерфейсы** для обеспечения правильного обнаружения типов
2. **Разделяйте классы-декораторы** с использованием интерфейсов-маркеров для ясности намерений
3. **Организуйте сборки стратегически** для контроля области сканирования
4. **Комбинируйте с ручной регистрацией** для особых случаев

## Обработка ошибок

Оба метода проверяют входные параметры и выбрасывают соответствующие исключения:
- Параметр assembly равен null
- Параметры универсального типа не являются интерфейсами
- Неверные конфигурации типов

## Соображения производительности

- Сканирование сборок использует рефлексию и должно применяться осмотрительно
- Рассмотрите кэширование результатов в рабочих сценариях
- Ограничьте сканирование сборок фазами разработки или запуска

---

*Данная документация предназначена для JuiceLlama.Common версии 1.0.0*