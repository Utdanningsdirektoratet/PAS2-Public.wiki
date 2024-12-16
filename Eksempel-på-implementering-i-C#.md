Under er et eksempel på hvordan man kan implementere autentisering med OpenID Connect i en ASP.NET Core-applikasjon ved hjelp av standard funksjonalitet:

#### Oppsett av `appsettings.json`
```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "Domain": "dittdomene.onmicrosoft.com",
    "TenantId": "ditt-tenant-id",
    "ClientId": "din-klient-id",
    "CallbackPath": "/signin-oidc"
  }
}
```

#### Konfigurasjon i `Program.cs`
```csharp
var builder = WebApplication.CreateBuilder(args);

// Legg til autentisering
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(options =>
{
    builder.Configuration.Bind("AzureAd", options);
    options.ResponseType = "id_token";
    options.SaveTokens = true;
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true
    };
});

var app = builder.Build();

// Bruk autentisering og autorisasjon
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();
```

#### Beskyttelse av endepunkter
For å beskytte spesifikke endepunkter, kan du bruke attributtet `[Authorize]`:

```csharp
[ApiController]
[Route("api/[controller]")]
public class SecureController : ControllerBase
{
    [HttpGet]
    [Authorize]
    public IActionResult Get()
    {
        return Ok(new { message = "Dette er et sikkert endepunkt!" });
    }
}
```

### Testing
Etter å ha satt opp konfigurasjonen, kan du navigere til applikasjonen i en nettleser. Du vil bli omdirigert til Identity Provider for innlogging. Etter vellykket autentisering vil du bli returnert til applikasjonen.
