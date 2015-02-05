## Integrasjonsprinsipper
### HTTP-basert API
- Ressursbasert
- Maskin-til-maskin kommunikasjon
- Platformuavhengig
- "Pragmatisk" REST (Representational State Transfer) (Level 2 Richardson Maturity Model)
- Referanseimplementasjoner tilgjengelig [her] (https://github.com/Utdanningsdirektoratet/PAS2-Public/tree/master/ExampleClients)<br/>
<br/>
Eksempel: <br/>
GET http://eksamen.udir.no/api/ekstern/definisjoner <br/>
200 OK XML struktur i payload

### Versjonering
- Klienten kan velge hvilken versjon av API-et som benyttes ved å sette dette i en «Accept»-header i forespørselen
- Klienten må ta høyde for at endepunkter betjener flere versjoner av API-et
- Hvis klienten ikke spesifiserer versjonsnummer, forutsetter tjeneren til en hver tid siste versjon
<br/><br/>
Eksempel på verdi for «Accept»-headeren:<br/>
- application/vnd.pas.sas.v2+json (etterspør versjon 2 og json i retur)
- application/vnd.pas.sas.v2+xml (etterspør versjon 2 og xml i retur)

### Skjemavalidering av innkommende data
- XML Well-formedness
- XML Schema definition (XSD)
- Ressurser vil returnere statuskode 400 ved valideringsfeil og sende tilbake en JSON/XML med detaljer om hva som gjorde at valideringen feilet

### Asynkron prosessering
Større oppgaver, eksempelvis kandidatpåmeldinslister, prosseseres asynkront hvor klient kan etterspørre status ved hjelp av oppgavereferanse (task reference).<br/>
<br/>
POST http://eksamen.udir.no/api/ekstern/påmelding (XML påmelding payload)<br/>
202 Accepted TaskRef: xyzabc<br/>
<br/>
GET http://eksamen.udir.no/api/ekstern/påmelding/status/xyzabc <br/>
200 Ok Status: InProgress/Done/Error<br/>

