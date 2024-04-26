#### [ATM](index.md 'index')
### [Atm.UserMenu](Atm.UserMenu.md 'Atm.UserMenu')

## Menu Class

Manages menu with relevent options for the user based on role

```csharp
public class Menu :
Atm.UserMenu.IMenu
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Menu

Implements [IMenu](Atm.UserMenu.IMenu.md 'Atm.UserMenu.IMenu')

| Constructors | |
| :--- | :--- |
| [Menu(IInputGetter, IAccountDAL)](Atm.UserMenu.Menu.Menu(Atm.Common.IInputGetter,Atm.Dal.IAccountDAL).md 'Atm.UserMenu.Menu.Menu(Atm.Common.IInputGetter, Atm.Dal.IAccountDAL)') | Constructor for menu object |

| Methods | |
| :--- | :--- |
| [Run(int, IMenuOption[], bool)](Atm.UserMenu.Menu.Run(int,Atm.UserMenu.IMenuOption[],bool).md 'Atm.UserMenu.Menu.Run(int, Atm.UserMenu.IMenuOption[], bool)') | Runs menu for user with injected menu options |
