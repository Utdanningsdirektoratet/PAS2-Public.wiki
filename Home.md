Her vil du finne informasjon relatert til integrasjon mot de nye administrasjonssystemene for eksamen og prøver fra Utdanningsdirektoratet.
Bruk menyen til venstre for å navigere i de forskjellige delene av Wiki'en.<br/>
<br/>
Ofte stilte spørsmål vil bli besvart under issues. Det finnes [her](https://github.com/Utdanningsdirektoratet/PAS2-Public/issues?q=is%3Aquestion+is%3Aissue).

## Autentisering med OpenID Connect

Du kan lese mer om OpenID [her](https://openid.net/developers/how-connect-works/)  
[Her](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-oidc-web-authentication) kan du lære mer om implementering i C#
og implementering i Java kan du lese mer om [her PS! finn en bra lenke!!](https://java.com/openid).

OpenID Connect (OIDC) er en standard protokoll for autentisering som bygger på OAuth 2.0. Den gir en enkel og sikker måte å autentisere brukere ved hjelp av en Identity Provider (IdP) som kan være Azure AD, Google, eller andre OIDC-kompatible tjenester. Denne protokollen er ofte brukt i moderne applikasjoner for å gi Single Sign-On (SSO) og bedre sikkerhet.

### Hvordan fungerer OpenID Connect?
1. **Autentisering:** Brukeren omdirigeres til Identity Provider (IdP) for å logge inn.
2. **Token-utveksling:** Etter vellykket innlogging mottar applikasjonen et ID-token og/eller Access-token fra IdP.
3. **Validering:** ID-tokenet valideres av applikasjonen for å bekrefte brukerens identitet.