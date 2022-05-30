#### [Pact.Web](Pact-Web-Index 'Pact.Web-Index')
### [Pact.Web.Extensions](Pact-Web-Extensions 'Pact.Web.Extensions')
## SecurityHeaderExtensions Class
```csharp
public static class SecurityHeaderExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SecurityHeaderExtensions  

| Methods | |
| :--- | :--- |
| [AddDefaultCsp(CspBuilder, string)](Pact-Web-Extensions-SecurityHeaderExtensions-AddDefaultCsp(Microsoft-AspNetCore-Builder-CspBuilder-string) 'Pact.Web.Extensions.SecurityHeaderExtensions.AddDefaultCsp(Microsoft.AspNetCore.Builder.CspBuilder, string)') | Adds just the basic Csp<br/> |
| [AddDefaultFeaturePolicy(FeaturePolicyBuilder)](Pact-Web-Extensions-SecurityHeaderExtensions-AddDefaultFeaturePolicy(Microsoft-AspNetCore-Builder-FeaturePolicyBuilder) 'Pact.Web.Extensions.SecurityHeaderExtensions.AddDefaultFeaturePolicy(Microsoft.AspNetCore.Builder.FeaturePolicyBuilder)') | Configures a restricted feature policy for web apps that don't need any<br/> |
| [AddXR(FeaturePolicyBuilder)](Pact-Web-Extensions-SecurityHeaderExtensions-AddXR(Microsoft-AspNetCore-Builder-FeaturePolicyBuilder) 'Pact.Web.Extensions.SecurityHeaderExtensions.AddXR(Microsoft.AspNetCore.Builder.FeaturePolicyBuilder)') | This replaces the deprecated VR Feature<br/> |
| [FromGoogleAnalytics&lt;T&gt;(T)](Pact-Web-Extensions-SecurityHeaderExtensions-FromGoogleAnalytics-T-(T) 'Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleAnalytics&lt;T&gt;(T)') | Adds default CSP From urls for Google Analytics<br/> |
| [FromGoogleFonts&lt;T&gt;(T)](Pact-Web-Extensions-SecurityHeaderExtensions-FromGoogleFonts-T-(T) 'Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleFonts&lt;T&gt;(T)') | Adds default CSP From urls for Google Fonts<br/> |
| [FromGoogleRecaptcha&lt;T&gt;(T)](Pact-Web-Extensions-SecurityHeaderExtensions-FromGoogleRecaptcha-T-(T) 'Pact.Web.Extensions.SecurityHeaderExtensions.FromGoogleRecaptcha&lt;T&gt;(T)') | Adds default CSP From urls for Google Recaptcha<br/> |
| [UseCspWithFeaturePolicy(IApplicationBuilder, bool, Action&lt;CspBuilder&gt;)](Pact-Web-Extensions-SecurityHeaderExtensions-UseCspWithFeaturePolicy(Microsoft-AspNetCore-Builder-IApplicationBuilder-bool-System-Action-Microsoft-AspNetCore-Builder-CspBuilder-) 'Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithFeaturePolicy(Microsoft.AspNetCore.Builder.IApplicationBuilder, bool, System.Action&lt;Microsoft.AspNetCore.Builder.CspBuilder&gt;)') | Adds default CSP with Restrictive Feature Policy but control over the specifics of CSP<br/> |
| [UseCspWithPactDefaults(IApplicationBuilder)](Pact-Web-Extensions-SecurityHeaderExtensions-UseCspWithPactDefaults(Microsoft-AspNetCore-Builder-IApplicationBuilder) 'Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaults(Microsoft.AspNetCore.Builder.IApplicationBuilder)') | Adds CSP with:<br/>* Restrictive Feature Policy<br/>* Allowed Google services (Analytics, Fonts, Recaptcha)<br/>* No reporting<br/>* Script Nonces<br/>* Everything else sensibly restrictive<br/>Should be good for most simple-but-secure sites<br/> |
| [UseCspWithPactDefaultsNoGoogle(IApplicationBuilder)](Pact-Web-Extensions-SecurityHeaderExtensions-UseCspWithPactDefaultsNoGoogle(Microsoft-AspNetCore-Builder-IApplicationBuilder) 'Pact.Web.Extensions.SecurityHeaderExtensions.UseCspWithPactDefaultsNoGoogle(Microsoft.AspNetCore.Builder.IApplicationBuilder)') | Adds CSP with:<br/>* Restrictive Feature Policy<br/>* No google resource allowance<br/>* No reporting<br/>* Script Nonces<br/>* No Frames<br/>* Everything else sensibly restrictive<br/>Should be good for most simple-but-secure sites (that don't use google resources)<br/> |
