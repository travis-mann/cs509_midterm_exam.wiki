#### [ATM](index.md 'index')
### [Atm.Common](Atm.Common.md 'Atm.Common').[IInputGetter](Atm.Common.IInputGetter.md 'Atm.Common.IInputGetter')

## IInputGetter.GetInput(Func<string,bool>, string, string) Method

Gather and validate user input

```csharp
string GetInput(System.Func<string,bool> isValid, string fieldName, string errorMessage="ERROR: Invalid value, Try again: ");
```
#### Parameters

<a name='Atm.Common.IInputGetter.GetInput(System.Func_string,bool_,string,string).isValid'></a>

`isValid` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

function to determine if a given input is valid

<a name='Atm.Common.IInputGetter.GetInput(System.Func_string,bool_,string,string).fieldName'></a>

`fieldName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

user prompt

<a name='Atm.Common.IInputGetter.GetInput(System.Func_string,bool_,string,string).errorMessage'></a>

`errorMessage` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

message displayed for invalid input

#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')