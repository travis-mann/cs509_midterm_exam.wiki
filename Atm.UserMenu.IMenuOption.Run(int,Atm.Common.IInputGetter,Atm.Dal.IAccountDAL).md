#### [ATM](index.md 'index')
### [Atm.UserMenu](Atm.UserMenu.md 'Atm.UserMenu').[IMenuOption](Atm.UserMenu.IMenuOption.md 'Atm.UserMenu.IMenuOption')

## IMenuOption.Run(int, IInputGetter, IAccountDAL) Method

Method to run the core functionality of the menu option

```csharp
void Run(int accountId, Atm.Common.IInputGetter inputGetter, Atm.Dal.IAccountDAL accountDAL);
```
#### Parameters

<a name='Atm.UserMenu.IMenuOption.Run(int,Atm.Common.IInputGetter,Atm.Dal.IAccountDAL).accountId'></a>

`accountId` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

user accountId

<a name='Atm.UserMenu.IMenuOption.Run(int,Atm.Common.IInputGetter,Atm.Dal.IAccountDAL).inputGetter'></a>

`inputGetter` [IInputGetter](Atm.Common.IInputGetter.md 'Atm.Common.IInputGetter')

class to manage gathering and validating user input

<a name='Atm.UserMenu.IMenuOption.Run(int,Atm.Common.IInputGetter,Atm.Dal.IAccountDAL).accountDAL'></a>

`accountDAL` [IAccountDAL](Atm.Dal.IAccountDAL.md 'Atm.Dal.IAccountDAL')

manages interactions with persistant data storage