#### [ATM](index.md 'index')
### [Atm.UserMenu](Atm.UserMenu.md 'Atm.UserMenu').[Menu](Atm.UserMenu.Menu.md 'Atm.UserMenu.Menu')

## Menu.Run(int, IMenuOption[], bool) Method

Runs menu for user with injected menu options

```csharp
public void Run(int accountId, Atm.UserMenu.IMenuOption[] menuOptions, bool clearConsole=true);
```
#### Parameters

<a name='Atm.UserMenu.Menu.Run(int,Atm.UserMenu.IMenuOption[],bool).accountId'></a>

`accountId` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

accountId associated with current user

<a name='Atm.UserMenu.Menu.Run(int,Atm.UserMenu.IMenuOption[],bool).menuOptions'></a>

`menuOptions` [IMenuOption](Atm.UserMenu.IMenuOption.md 'Atm.UserMenu.IMenuOption')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

options used to populate the menu

<a name='Atm.UserMenu.Menu.Run(int,Atm.UserMenu.IMenuOption[],bool).clearConsole'></a>

`clearConsole` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

optional flag to clear console output on menu exit

Implements [Run(int, IMenuOption[], bool)](Atm.UserMenu.IMenu.Run(int,Atm.UserMenu.IMenuOption[],bool).md 'Atm.UserMenu.IMenu.Run(int, Atm.UserMenu.IMenuOption[], bool)')