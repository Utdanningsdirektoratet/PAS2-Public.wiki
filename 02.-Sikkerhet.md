### Autentisering
- All kommunikasjon skjer over TLS.<br/>
(SSL 3.0 og eldre støttes ikke)
- Autentisering av server (PAS) ved hjelp av TLS<br/>
Klienten anbefales å bruke «certificate pinning», p.t. benyttes sertifikater fra «COMODO High-assurance Secure Server CA»
- Klienten autentiserer seg ved et X509-sertifikat<br/>
Virksomhetssertifikat utstedt av én av de godkjente utstederne (p.t. Buypass, BankID, Commfides)<br/>
Se «sesjonshåndtering» for hvordan klienten autentiserer seg<br/>
Tjenesten vil validere sertifikatet mot sertifikatkjede og CRL.

### Sesjonshåndtering
- For tilgang til API-ene opprettes en sesjon <br/>
Sesjonen kommuniseres mellom klient og tjener via en informasjonskapsel (cookie)
- Sesjon opprettes ved at klienten sender en POST-forespørsel til       http://eksamen.udir.no/api/ekstern/innlogging, som inneholder: <br/>
En XML-formattert melding bestående av:<br/>
Organisasjonsnummer for klienten<br/>
Sluttbruker i klientsystemet hvis dette er relevant for logging / sporbarhet<br/>
Påloggingstidspunkt (format som definert i kapittel 5.6 i RFC3339)<br/>
Tilfeldig tall (32-bit nonce)<br/>
XML-signatur av meldingen signert med klientens virksomhetssertifikat<br/>
- Hvis sesjonen er utløpt vil server sende <br/>
Status: 419 Authentication Timeout<br/>
Location: /api/ekstern/innlogging

### Krav til organisasjonsnummer
Klientens organisasjonsnummer (og tilhørende     virksomhetssertifikat) må tilhøre en enhet som er ett av følgende:
- En enhet som fins i Nasjonalt skoleregister (typisk for skoler, kommuner og fylkeskommuner)
- En enhet som er meldt inn på forhånd til Utdanningsdirektoratet (typisk SAS-leverandører)
