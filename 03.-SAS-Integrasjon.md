Alle URL'er listet i denne seksjonen er relative til en base basert på hvilket miljø som benyttes.
Se [miljøoversikten] (https://github.com/Utdanningsdirektoratet/PAS2-Public/wiki/04.-Milj%C3%B8oversikt) for disse baseadressene. Det er satt opp et dedikert miljø for SAS og det anbefales at man benytter dette miljøet fremfor andre når det er snakk om testing av API'et som tilbys mot SAS'ene.

Med unntak av domenespesifikke ord (f.eks eksamen, eksamensdel m.m.) vil vi som hovedregel benytte engelsk språk.

API **krever XML** på payload som skal sendes **inn**, men tilbyr både JSON og XML på responser fra API'et. Standard format på payload som returneres er JSON, dersom man ønsker XML spesifiseres det med header:<br/><br/>
**Accept: application/xml**<br/><br/>

Oppdaterte XSD for produksjonsmiljøet kan alltid lastes ned fra:<br/> https://eksamen.udir.no/api/ekstern/skjema <br/><br/>
Oppdaterte XSD for testmiljøet kan alltid lastes ned fra: <br/> https://eksamen-sas.udir.no/api/ekstern/skjema

## API

#### Ressurs: ~/api/ekstern/skjema
##### Verb: GET
All input fra SAS vil bli validert mot et sett med xsd skjemaer. Resursen returnerer en ZIP-fil med valideringsskjemaene som benyttes til å validere payload sendt inn til API'et på de ulike ressursene.<br/>
Returnerer 200 OK <br/>
Krever ikke autentisering.

#### Ressurs: ~/api/ekstern/innlogging 
##### Verb: POST 
Pålogging til API'et gjøres ved å gjøre en POST mot denne ressursen. Payloaden som skal være med er definert i XSD'ene LogInPasApp.xsd og DigitalSignature.xsd som er tilgjengelig ved ~/api/ekstern/skjemaer.<br/><br/>
En viktig ting å merke seg ved pålogging er at man må oppgi et tidspunkt, dette tidspunktet skal følge ISO 8601 som i tillegg til å ha dato og tid også vil inneholde tidssone informasjon. Mer informasjon om dette formatet kan dere se her under seksjonen The Round-trip ("O", "o") Format spesifier:

https://msdn.microsoft.com/en-us/library/az4se3k1%28v=vs.110%29.aspx

Bakgrunnen for dette er at vi forholder oss til UTC tid i applikasjonen og krever derfor at tidspunkter som kommer inn spesifiserer hvilken tidssone de er i.

Alle tidspunkt som kommer ut av applikasjonen vil returneres i europeisk tidssone.<br/>
Returnerer 200 OK og en cookie som er gyldig i 120 minutter. Denne cookien benyttes for å få tilgang til andre ressurser som krever autentisering.<br/>
Krever ikke autentisering.

#### Ressurs: ~/api/ekstern/eksamensplan
##### Verb: GET 
Returnerer eksamensplanen for inneværende periode. Datamodellen for dataene som returneres i payload på respons på tjenesten finnes [her] (https://www.lucidchart.com/publicSegments/view/54f03dde-4c10-4b6e-b9f7-2d600a004554/image.png). Standard format på payload som returneres er JSON, dersom man ønsker XML spesifiseres det med _Accept: application/xml_<br/><br/>

_eksamensperiode_ kan settes til enten H-2015 eller V-2016 for hhv høst 2015 og vår 2016<br/>
_opplaeringsniva_ kan settes til enten VGS eller GS for hhv videregående og grunnskole<br/>
_skoleorgno_ kan settes til organisasjonsnummer for en gitt skole. Dette er for å få ut eksamener (varianter) som er tilgjengelig for et begrenset antall skoler.<br/><br/>
Returnerer 200 OK <br/>
Krever ikke autentisering.

#### Ressurs: ~/api/ekstern/kandidatpamelding 
##### Verb: POST 
Foreta påmelding med XML payload som beskriver kandidatene som skal meldes på. I responsen vil det returneres en guid som igjen kan benyttes for å hente status på en gitt påmelding. Datamodellen som skal benyttes ifm påmelding er illustrert [her] (https://www.lucidchart.com/publicSegments/view/5507f1c6-5a88-48ab-8737-6be80a00c57e/image.png).<br/><br/>
**Spesielle fagkoder**<br/>
_NOR0214/NOR0215_<br/>
Påmelding til disse fagkodene krever at påmeldingen man sender inn inneholder påmelding til _både_ NOR0214 og NOR0215 for en gitt kandidat.<br/><br/>
_NOR1415_<br/>
Påmelding til denne fagkoden krever at påmeldingen man sender inn ikke inneholder påmelding til NOR0214 eller NOR0215 for en gitt kandidat man ønsker å melde på til NOR1415. <br/><br/> 
_REA3015_<br/>
Påmelding til denne fagkoden krever at man spesifiserer hvilken variant man ønsker å melde en kandidat på til. En kandidat kan bare meldes på i èn av variantene. Variantene som er tilgjengelig er følgende:
- JAV, som representerer Informasjonsteknologi 2 Java
- AS, som representerer Informasjonsteknologi 2 Action Script
- CS, som representerer Informasjonsteknologi 2 C Sharp
- DIV, som representerer Informasjonsteknologi 2 diverse språk<br/><br/>
Returnerer 202 Accepted <br/>
Krever autentisering.

#### Ressurs: ~/api/ekstern/kandidatpamelding/{guid} 
##### Verb: GET 
Med referansen fra ~/api/ekstern/kandidatpamelding kan man benytte denne ressursen for å hente ut en gitt status på en påmelding. Datamodellen som returneres som rapport er illustrert [her] (https://www.lucidchart.com/publicSegments/view/5507f1cc-5d00-41cc-b5b0-445c0a008bbf/image.png). Standard format på payload som returneres er JSON, dersom man ønsker XML spesifiseres det med Accept: application/xml.<br/>
Returnerer 200 OK <br/>
Krever autentisering.

#### Ressurs: ~/api/ekstern/kandidat?orgno={orgno}&periodekode={periodekode}
##### Verb: GET 
Mulighet for å hente ut liste over påmeldte kandidater på en gitt skole uavhengig av om de er meldt på via integrasjonen eller manuelt i grensesnittet i eksamenstjenesten. Man må oppgi organisasjonsnummeret til skolen (orgno) og eksamensperiodekode (periodekode). Periodekoden er typisk en sammensetning av semester og år, eksempel: H-2015. Periodekoden vil være den man får ut når man henter eksamensplanen. Datamodellen som returneres er illustrert [her] (https://www.lucidchart.com/publicSegments/view/552e238f-b7e0-49f1-88a9-57d00a008aca/image.png). Standard format på payload som returneres er JSON, dersom man ønsker XML spesifiseres det med Accept: application/xml.<br/>
Returnerer 200 OK <br/>
Krever autentisering.

####Ressurs: ~/api/ekstern/karakteroversikt?orgno={orgno}&periodekode={periodekode}&sasBrukerReferanse={sasBrukerReferanse}

#####Verb: GET
Mulighet for å hente ut liste over kandidatenes deltakelsesstatus og karakter på en gitt skole. Dersom det foreligger klagekarakter og -begrunnelse vil man også kunne hente ut det herifra.<br/> 

Man må oppgi følgende parametre:<br/>
* Organisasjonsnummeret til skolen (orgno) 
* Eksamensperiodekode (periodekode). Periodekoden er typisk en sammensetning av semester og år, eksempel: H-2015. Periodekoden vil være den man får ut når man henter eksamensplanen.
* SasBrukerReferanse (sasBrukerReferanse). SasBrukerReferanse settes til brukernavnet i PAS.

Datamodellen som returneres er illustrert [her](https://www.lucidchart.com/publicSegments/view/0b78aa10-386b-4699-b562-c3ef1c1d64ba/image.png). Standard format på payload som returneres er JSON, dersom man ønsker XML spesifiseres det med Accept: application/xml.<br/>
Returnerer 200 OK <br/>
Krever autentisering.

## Feilhåndtering
Feil forårsaket av regelbrudd ved for eksempel påmelding vil man kunne lese ut fra StatusMessage på en gitt kandidat.
Tjenerfeil returneres med statuskode 500 og en melding i payloaden av responsen. Meldingen vil se slik ut:
```xml
<ApiError>
<Message>Failed to process request. Exception logged on server with reference {guid}. Contact PAS system administrators.<Message/>
<ApiError/>
```
{guid} er her en unik referanse som vi legger på loggen på serveren slik at vi skal finne tilbake til feilen som skjedde.

## Validering
Når man sender inn en påmelding til eksamenssystemet vil det foretas en validering av denne forespørselen før man gir en kvittering tilbake på at påmeldingen er mottatt og vil bli prossesert. Følgende områder vil bli validert og gi en umiddelbar tilbakemelding som en _ApiError_ og HTTP status kode 400:
- eksamensperiodekoden må være gyldig
- dersom man har spesifisert en epostadresse for eventuelle feil må det være en gyldig adresse
- alle fødselsnummer for kandidater må være gyldige
- fagkoder spesifisert for påmeldingen må være gyldige i den aktive eksamensplanen (~api/ekstern/eksamensplan)
- navn på kandidatgruppe må være unikt innenfor en gitt fagkode på en skole