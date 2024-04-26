#### [ATM](index.md 'index')
### [Atm.Dal](Atm.Dal.md 'Atm.Dal').[AccountDAL](Atm.Dal.AccountDAL.md 'Atm.Dal.AccountDAL')

## AccountDAL.CreateAccount(string, int, string, string, string, int) Method

Creates a new account

```csharp
public int CreateAccount(string login, int pin, string name, string role, string status, int balance);
```
#### Parameters

<a name='Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).login'></a>

`login` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

login for new account

<a name='Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).pin'></a>

`pin` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

pin for new account

<a name='Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).name'></a>

`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

name for new account

<a name='Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).role'></a>

`role` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

role for new account

<a name='Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).status'></a>

`status` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

status for new account

<a name='Atm.Dal.AccountDAL.CreateAccount(string,int,string,string,string,int).balance'></a>

`balance` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

starting balance for new account

Implements [CreateAccount(string, int, string, string, string, int)](Atm.Dal.IAccountDAL.CreateAccount(string,int,string,string,string,int).md 'Atm.Dal.IAccountDAL.CreateAccount(string, int, string, string, string, int)')

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')