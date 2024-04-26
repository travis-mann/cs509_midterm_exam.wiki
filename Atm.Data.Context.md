#### [ATM](index.md 'index')
### [Atm.Data](Atm.Data.md 'Atm.Data')

## Context Class

Manages MySQL database connections

```csharp
public class Context : Microsoft.EntityFrameworkCore.DbContext
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.EntityFrameworkCore.DbContext](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.EntityFrameworkCore.DbContext 'Microsoft.EntityFrameworkCore.DbContext') &#129106; Context

| Properties | |
| :--- | :--- |
| [Account](Atm.Data.Context.Account.md 'Atm.Data.Context.Account') | Reference to AccountRepository Table |

| Methods | |
| :--- | :--- |
| [OnConfiguring(DbContextOptionsBuilder)](Atm.Data.Context.OnConfiguring(Microsoft.EntityFrameworkCore.DbContextOptionsBuilder).md 'Atm.Data.Context.OnConfiguring(Microsoft.EntityFrameworkCore.DbContextOptionsBuilder)') | Creates connection to MySQL database |
