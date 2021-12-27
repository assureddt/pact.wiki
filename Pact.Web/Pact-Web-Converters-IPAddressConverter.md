#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Converters](Pact-Web-Converters 'Pact.Web.Converters')
## IPAddressConverter Class
Provides a direct means of converting a string to an IPAddress  
```csharp
public class IPAddressConverter : System.ComponentModel.TypeConverter
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.ComponentModel.TypeConverter](https://docs.microsoft.com/en-us/dotnet/api/System.ComponentModel.TypeConverter 'System.ComponentModel.TypeConverter') &#129106; IPAddressConverter  
### Remarks
Primary intention here is to enable us to hold IPAddresses in appsettings.json and have them deserialized without effort  

| Methods | |
| :--- | :--- |
| [Register()](Pact-Web-Converters-IPAddressConverter-Register() 'Pact.Web.Converters.IPAddressConverter.Register()') | Register the IPAddressConverter to be used for future conversions<br/> |
