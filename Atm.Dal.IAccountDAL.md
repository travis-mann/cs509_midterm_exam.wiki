#### [ATM](index.md 'index')
### [Atm.Dal](Atm.Dal.md 'Atm.Dal')

## IAccountDAL Interface

Data Access Layer control for interacting with persistant data storage

```csharp
public interface IAccountDAL
```

Derived  
&#8627; [AccountDAL](Atm.Dal.AccountDAL.md 'Atm.Dal.AccountDAL')

| Methods | |
| :--- | :--- |
| [CreateAccount(string, int, string, string, string, int)](Atm.Dal.IAccountDAL.CreateAccount(string,int,string,string,string,int).md 'Atm.Dal.IAccountDAL.CreateAccount(string, int, string, string, string, int)') | Creates a new account |
| [DeleteAccount(int)](Atm.Dal.IAccountDAL.DeleteAccount(int).md 'Atm.Dal.IAccountDAL.DeleteAccount(int)') | Deletes an existing account |
| [GetAccountIdFromLogin(string)](Atm.Dal.IAccountDAL.GetAccountIdFromLogin(string).md 'Atm.Dal.IAccountDAL.GetAccountIdFromLogin(string)') | Get account id associated with given login |
| [GetBalance(int)](Atm.Dal.IAccountDAL.GetBalance(int).md 'Atm.Dal.IAccountDAL.GetBalance(int)') | Returns the current balance |
| [GetPin(int)](Atm.Dal.IAccountDAL.GetPin(int).md 'Atm.Dal.IAccountDAL.GetPin(int)') | Get pin associated with an account |
| [GetRole(int)](Atm.Dal.IAccountDAL.GetRole(int).md 'Atm.Dal.IAccountDAL.GetRole(int)') | Get role associated with an account |
| [GetStatus(int)](Atm.Dal.IAccountDAL.GetStatus(int).md 'Atm.Dal.IAccountDAL.GetStatus(int)') | Get status associated with an account |
| [GetUserLogin(int)](Atm.Dal.IAccountDAL.GetUserLogin(int).md 'Atm.Dal.IAccountDAL.GetUserLogin(int)') | Get login associated with an account |
| [GetUserName(int)](Atm.Dal.IAccountDAL.GetUserName(int).md 'Atm.Dal.IAccountDAL.GetUserName(int)') | Get name associated with an account |
| [IsAdmin(int)](Atm.Dal.IAccountDAL.IsAdmin(int).md 'Atm.Dal.IAccountDAL.IsAdmin(int)') | Checks if the account associated with the given account id is an admin account |
| [IsValidAccount(int)](Atm.Dal.IAccountDAL.IsValidAccount(int).md 'Atm.Dal.IAccountDAL.IsValidAccount(int)') | Checks if the given accountId exists |
| [IsValidLogin(string)](Atm.Dal.IAccountDAL.IsValidLogin(string).md 'Atm.Dal.IAccountDAL.IsValidLogin(string)') | Checks if a given login exists |
| [IsValidPin(string, int)](Atm.Dal.IAccountDAL.IsValidPin(string,int).md 'Atm.Dal.IAccountDAL.IsValidPin(string, int)') | Checks if a given pin is correct for a given login |
| [UpdateBalance(int, int)](Atm.Dal.IAccountDAL.UpdateBalance(int,int).md 'Atm.Dal.IAccountDAL.UpdateBalance(int, int)') | Update balance for a given account |
| [UpdateUserLogin(int, string)](Atm.Dal.IAccountDAL.UpdateUserLogin(int,string).md 'Atm.Dal.IAccountDAL.UpdateUserLogin(int, string)') | Update login for a given account |
| [UpdateUserName(int, string)](Atm.Dal.IAccountDAL.UpdateUserName(int,string).md 'Atm.Dal.IAccountDAL.UpdateUserName(int, string)') | Update name for a given account |
| [UpdateUserPin(int, int)](Atm.Dal.IAccountDAL.UpdateUserPin(int,int).md 'Atm.Dal.IAccountDAL.UpdateUserPin(int, int)') | Update pin for a given account |
| [UpdateUserStatus(int, string)](Atm.Dal.IAccountDAL.UpdateUserStatus(int,string).md 'Atm.Dal.IAccountDAL.UpdateUserStatus(int, string)') | Update status for a given account |
