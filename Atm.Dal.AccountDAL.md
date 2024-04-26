#### [ATM](index.md 'index')
### [Atm.Dal](Atm.Dal.md 'Atm.Dal')

## AccountDAL Class

MySQL data access layer control implementation for interacting with persistant data storage

```csharp
public class AccountDAL :
Atm.Dal.IAccountDAL
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AccountDAL

Implements [IAccountDAL](Atm.Dal.IAccountDAL.md 'Atm.Dal.IAccountDAL')

| Constructors | |
| :--- | :--- |
| [AccountDAL(IContextFactory)](Atm.Dal.AccountDAL.AccountDAL(Atm.Data.IContextFactory).md 'Atm.Dal.AccountDAL.AccountDAL(Atm.Data.IContextFactory)') | Constructor for AccountDal class |

| Methods | |
| :--- | :--- |
| [CreateAccount(string, int, string, string, string, int)](Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).md 'Atm.Dal.AccountDAL.CreateAccount(string, int, string, string, string, int)') | Creates a new account |
| [DeleteAccount(int)](Atm.Dal.AccountDAL.DeleteAccount(int).md 'Atm.Dal.AccountDAL.DeleteAccount(int)') | Deletes an existing account |
| [GetAccountIdFromLogin(string)](Atm.Dal.AccountDAL.GetAccountIdFromLogin(string).md 'Atm.Dal.AccountDAL.GetAccountIdFromLogin(string)') | Get account id associated with given login |
| [GetBalance(int)](Atm.Dal.AccountDAL.GetBalance(int).md 'Atm.Dal.AccountDAL.GetBalance(int)') | Returns the current balance |
| [GetPin(int)](Atm.Dal.AccountDAL.GetPin(int).md 'Atm.Dal.AccountDAL.GetPin(int)') | Get pin associated with an account |
| [GetRole(int)](Atm.Dal.AccountDAL.GetRole(int).md 'Atm.Dal.AccountDAL.GetRole(int)') | Get role associated with an account |
| [GetStatus(int)](Atm.Dal.AccountDAL.GetStatus(int).md 'Atm.Dal.AccountDAL.GetStatus(int)') | Get status associated with an account |
| [GetUserLogin(int)](Atm.Dal.AccountDAL.GetUserLogin(int).md 'Atm.Dal.AccountDAL.GetUserLogin(int)') | Get login associated with an account |
| [GetUserName(int)](Atm.Dal.AccountDAL.GetUserName(int).md 'Atm.Dal.AccountDAL.GetUserName(int)') | Get name associated with an account |
| [IsAdmin(int)](Atm.Dal.AccountDAL.IsAdmin(int).md 'Atm.Dal.AccountDAL.IsAdmin(int)') | Checks if the account associated with the given account id is an admin account |
| [IsValidAccount(int)](Atm.Dal.AccountDAL.IsValidAccount(int).md 'Atm.Dal.AccountDAL.IsValidAccount(int)') | Checks if the given accountId exists |
| [IsValidLogin(string)](Atm.Dal.AccountDAL.IsValidLogin(string).md 'Atm.Dal.AccountDAL.IsValidLogin(string)') | Checks if a given login exists |
| [IsValidPin(string, int)](Atm.Dal.AccountDAL.IsValidPin(string,int).md 'Atm.Dal.AccountDAL.IsValidPin(string, int)') | Checks if a given pin is correct for a given login |
| [UpdateBalance(int, int)](Atm.Dal.AccountDAL.UpdateBalance(int,int).md 'Atm.Dal.AccountDAL.UpdateBalance(int, int)') | Update balance for a given account |
| [UpdateUserLogin(int, string)](Atm.Dal.AccountDAL.UpdateUserLogin(int,string).md 'Atm.Dal.AccountDAL.UpdateUserLogin(int, string)') | Update login for a given account |
| [UpdateUserName(int, string)](Atm.Dal.AccountDAL.UpdateUserName(int,string).md 'Atm.Dal.AccountDAL.UpdateUserName(int, string)') | Update name for a given account |
| [UpdateUserPin(int, int)](Atm.Dal.AccountDAL.UpdateUserPin(int,int).md 'Atm.Dal.AccountDAL.UpdateUserPin(int, int)') | Update pin for a given account |
| [UpdateUserStatus(int, string)](Atm.Dal.AccountDAL.UpdateUserStatus(int,string).md 'Atm.Dal.AccountDAL.UpdateUserStatus(int, string)') | Update status for a given account |
