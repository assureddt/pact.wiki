#### [Pact.Web](Pact.Web-Index.md 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact.Web.Extensions.md 'Pact.Web.Extensions')

## SecurityHeaderExtensions Class

```csharp
public static class SecurityHeaderExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SecurityHeaderExtensions

| Methods | |
| :--- | :--- |
| [AddDefaultCsp(this CspBuilder, string)](Pact.Web.Extensions.SecurityHeaderExtensions.AddDefaultCsp(thisMicrosoft.AspNetCore.Builder.CspBuilder,string).md 'Pact.Web.Extensions.SecurityHeaderExtensions.AddDefaultCsp(this Microsoft.AspNetCore.Builder.CspBuilder, string)') | Adds just the basic Csp |
| [AddDefaultPermissionsPolicy(this PermissionsPolicyBuilder)](Pact.Web.Extensions.SecurityHeaderExtensions.AddDefaultPermissionsPolicy(thisMicrosoft.AspNetCore.Builder.PermissionsPolicyBuilder).md 'Pact.Web.Extensions.SecurityHeaderExtensions.AddDefaultPermissionsPolicy(this Microsoft.AspNetCore.Builder.PermissionsPolicyBuilder)') | Configures a restricted permissions policy for web apps that don't need any |
| [AddXR(this PermissionsPolicyBuilder)](Pact.Web.Extensions.SecurityHeaderExtensions.AddXR(thisMicrosoft.AspNetCore.Builder.PermissionsPolicyBuilder).md 'Pact.Web.Extensions.SecurityHeaderExtensions.AddXR(this Microsoft.AspNetCore.Builder.PermissionsPolicyBuilder)') | This replaces the deprecated VR Feature |
| [FromGoogleAnalytics&lt;T&gt;(this T)](Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleAnalytics_T_(thisT).md 'Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleAnalytics<T>(this T)') | Adds default CSP From urls for Google Analytics |
| [FromGoogleFonts&lt;T&gt;(this T)](Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleFonts_T_(thisT).md 'Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleFonts<T>(this T)') | Adds default CSP From urls for Google Fonts |
| [FromGoogleRecaptcha&lt;T&gt;(this T)](Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleRecaptcha_T_(thisT).md 'Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleRecaptcha<T>(this T)') | Adds default CSP From urls for Google Recaptcha |
| [UseCspWithFeaturePolicy(this IApplicationBuilder, bool, Action&lt;CspBuilder&gt;)](Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithFeaturePolicy(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,bool,System.Action_Microsoft.AspNetCore.Builder.CspBuilder_).md 'Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithFeaturePolicy(this Microsoft.AspNetCore.Builder.IApplicationBuilder, bool, System.Action<Microsoft.AspNetCore.Builder.CspBuilder>)') | Adds default CSP with Restrictive Feature Policy but control over the specifics of CSP |
| [UseCspWithPactDefaults(this IApplicationBuilder, bool, string)](Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaults(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,bool,string).md 'Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaults(this Microsoft.AspNetCore.Builder.IApplicationBuilder, bool, string)') | Adds CSP with:<br/>* Restrictive Feature Policy<br/>* Allowed Google services (Analytics, Fonts, Recaptcha)<br/>* No reporting<br/>* Script Nonces<br/>* Everything else sensibly restrictive<br/>Should be good for most simple-but-secure sites |
| [UseCspWithPactDefaultsNoGoogle(this IApplicationBuilder, bool, string)](Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(thisMicrosoft.AspNetCore.Builder.IApplicationBuilder,bool,string).md 'Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(this Microsoft.AspNetCore.Builder.IApplicationBuilder, bool, string)') | Adds CSP with:<br/>* Restrictive Feature Policy<br/>* No google resource allowance<br/>* No reporting<br/>* Script Nonces<br/>* No Frames<br/>* Everything else sensibly restrictive<br/>Should be good for most simple-but-secure sites (that don't use google resources) |
