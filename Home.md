
# ![](KSDigital25.png) Fiks Arkiv - v1

1. [Hva er Fiks Arkiv?](#hva-er-fiks-arkiv)
2. [Spesifikasjonen](#spesifikasjonen)
3. [Fiks Arkiv prinsipper](#fiks-arkiv-prinsipper)
4. [Dokumentasjon](#dokumentasjon)
5. [Hovedobjektene i Fiks Arkiv](#hovedobjektene-i-fiks-arkiv)
6. [Øvrige hovedobjekter i Noark5](#øvrige-hovedobjekter-i-noark-5)
7. [Asynkron meldingsutveksling](#asynkron-meldingsutveksling)
8. [Meldingstyper og skjema](#meldingstyper-og-skjema)
9. [Validator og test/eksempelkode](#meldingstyper-og-skjema)

## Hva er Fiks Arkiv?

Fiks Arkiv er en modernisering av GI Arkiv 1.1 og det nye grensesnittet som anbefales brukt når kommunen skal sette opp kommunikasjonen mellom et fagsystem og en arkivløsning.

Fiks Arkiv støtter meldinger for både arkivering og spørring mot arkivet. Grensesnittet er sentralt i forhold til å støtte opp under kravene i den nasjonale produktspesifikasjonen for plan- og byggesak. Grensesnittet tilrettelegger for at andre leverandører enn de tradisjonelle sak/arkivleverandørene kan tilby denne type fagsystem.

Grensesnittet støtter en rekke ulike behov som saksbehandler i et fagsystem vil ha, ikke bare fagsystem som eByggeSak og ePlanSak, men også andre fagsystem/klientløsninger på andre fagområder som har behov for å hente ut eller legge informasjon i kommunens arkiv.

Datamodellen for Fiks Arkiv baserer seg på Noark 5, men er en egen standard. Noark 5 er dokumentert her: [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden)

## Spesifikasjonen

Skjema-filene for denne protokollen ligger i github prosjektet [fiks-arkiv-specification]() som denne Wikien også henger sammen med.

### Distribuerte bibliotek for Fiks Arkiv V1

KS leverer også bibliotek for Java og .NET som inneholder skjemaene, meldingstyper.json filen, hjelpeklasser og genererte modeller fra skjema.

##### Java
Maven Central: https://central.sonatype.com/artifact/no.ks.fiks/fiks-arkiv

##### .NET
Nuget.org: https://www.nuget.org/packages/KS.Fiks.Arkiv.Models.V1

## Fiks Arkiv prinsipper

Her vises prinsippet for meldingsutveksling mellom fagsystem og arkiv. Merk at tegningen er forenklet mtp sending og mottak av meldinger, da sending av melding vil gå via et Fiks IO http api, mens mottak av meldinger gjøres via AMQP på en kø.

![](https://lucid.app/publicSegments/view/da22b28b-e77b-4086-9b1d-a76c2fc595b8/image.png)

Fiks Arkiv bruker en meldingstjeneste som [Fiks Protokoll](https://developers.fiks.ks.no/tjenester/fiksprotokoll/) (sammen med Fiks IO) til å sende meldinger asynkront mellom to systemer.

### Nettverk
Siden hver bruker av Fiks Protokoll kopler opp til Fiks Protokoll som står sentralt, vil det kun være nødvendig med åpning mot Fiks Protokoll for alle som bruker Fiks Arkiv.

### Tilgangskontroll
Hvert system må autentisere seg for å få tilgang til en konto i Fiks Protokoll. Dette gjelder både for å sende meldinger via API og subscribe på meldinger i sin kø.
Autentisering foregår med maskinporten og Fiks autentisering. se [developers.fiks.ks.no](https://developers.fiks.ks.no/) for mer detaljer.

### Validering
Hver konto kan velge hvilke andre kontoer den vil motta meldinger fra, eller sende en forespørsel fra forvaltningssidene om å få lov til å sende meldinger til en annen konto.
Mottakende konto av forespørsel kan da velge å godkjenne eller avvise forespørsel.
Hvis man ikke trenger godkjenning av avsendere kan man velge å ha en "åpen" konto som alle får lov å sende til.
Fiks Protokoll vil også bare godta meldingstyper innenfor protokollen kontoen er satt opp med. F.eks. vil en Fiks Arkiv protokoll konto bare kunne motta meldinger innenfor denne protokollen.
Unntaket er standard feilmeldingstyper fra Fiks Protokoll (Fiks IO).


### Asynkrone meldinger
Fiks Arkiv vil ha asynkrone meldinger, dette betyr at meldingene kan komme fram en tilfeldig tid i fremtiden.
En bør sette fornuftige Time to live verdier på meldinger. Hvis en søker etter data vil kanskje 10-30s være en fornuftig timeout, mens arkivering av f.eks en journalpost kan ta 3 dager. Hvis en setter Time to live høyt kan systemer gå ned og komme opp igjen før den utfører oppgaven.
Fiks Protokoll garanterer heller ikke at meldingen kommer fram eller at de kommer fram i den rekkefølgen de ble sendt, så klienten må da ha en egen sjekk på om det er kommet svar og eventuelt prøve på nytt hvis det er fornuftig.

### Meldingstyper og skjema

Protokollen Fiks Arkiv har et gitt antall meldingstyper som støttes.

Alle meldinger som har en xml-payload som er standardisert innenfor protokollen har et tilhørende skjema med eventuelle fellesskjema som inneholder felles datatyper.

[Les mer om meldingstypene her.](Meldingstyper)


Skjema som tilhører en meldingstype sin payload har tilsvarende navn som meldingstypen.
F.eks. har meldingstypen `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett` et tilhørende skjema med navn `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd` som inkluderer skjemaet `metadatakatalog.xsd` med felles datatyper.

Oversikt over skjema og hvilke felles skjema som er inkludert hvor:
![skjema-oversikt](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for alle skjema](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)

## Dokumentasjon

### [Brukstilfeller for protokollen](Brukstilfeller)
Les mer om forskjellige brukstilfeller for protokollen, som **Klassifikasjon**, **Skjerming** og defaultverdier ved hjelp av **"Regel"**.

### [Meldingstyper](Meldingstyper)
Les mer om meldingstypene innenfor Fiks Arkiv protokollen.

### [Xsd-skjema](Skjema)
Les mer dokumentasjon om skjemaene i protokollen.


### Fiks platformen

For mer dokumentasjon om Fiks Arkiv i sammenheng med Fiks-Protokoll og mer implementasjonsdetaljer anbefaler vi også å se på sidene for Fiks Arkiv protokollen og Fiks-Protokoll på [developers.fiks.ks.no](https://developers.fiks.ks.no)
Der finner man også flere lenker til Github prosjekter som kan være relevante.

- ### [Fiks Protokoll (developers.fiks.ks.no)](https://developers.fiks.ks.no/tjenester/fiksprotokoll/)
- ### [Fiks Arkiv (developers.fiks.ks.no)](https://developers.fiks.ks.no/tjenester/fiksprotokoll/arkiv/)

### Andre kilder til dokumentasjon

Hos arkivverket finner man også nyttige ressurser som dokumenterer f.eks. Noark standarden og forklaring på ord og begreper.

- ### [Ord og begreper](https://www.arkivverket.no/forvaltning-og-utvikling/ord-og-begreper)
- ### [Søk på informasjon om elementer](http://arkivverket.metakat.no/)
- ### [Dokumentasjon for Noark-5 og tidligere versjoner](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark5-standarden)


## Hovedobjektene i Fiks Arkiv

Datamodellen er som nevnt tidligere basert på [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden), med tilpasninger.

Her følger en kort forklaring på noen av hovedobjektene. For mer utdypende informasjon, se gjerne dokumentet ["Noark 5 v. 5.0 Standard for elektronisk arkiv"](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden) i pdf eller word format.


**Mappe** er det overordnede objektet for å samle saker i. Det er mulig å ha mapper i mapper.

**Saksmappe** er en spesialisering av mappe og er den som brukes i saksarkiver. Ved blanding av mapper og saksmapper må saksmappe være nederste nivå. Oftest vil det kun være saksmappe.

**Registrering** er det overordnede objektet for å samle et sett med dokumenter som hører sammen, eller for å angi en hendelse.

**Journalpost** er en spesialisering av registrering og brukes for hendelser som skal inn i journalen, en oversikt over all korrespondanse til og fra organisasjonen, samt interne notater og rapporter. Oftest vil det kun være journalposter registrert i saksmapper.

**Dokumentbeskrivelse** inneholder info om hoveddokument og vedlegg knyttet til registreringen/journalposten.

**Dokumentobjekt** inneholder info om "filer". En dokumentbeskrivelse kan ha mange dokumentobjekt: Utkast arkivert og versjonert, formatvarianter som formater for tekstbehandling og visning, sladdet versjon m.m.

## Øvrige hovedobjekter i Noark 5

Noarks datamodell er hierarkisk med fire nivåer over mappe. Disse inngår dels som referanser fra mappe/saksmappe i Fiks Arkiv:

**Arkiv** er øverste nivå og samler alt som en organisasjon arkiverer.

**Arkivdel** er en del av arkivet som er ordnet på samme måte (f.eks. etter gårds- og bruksnummer, eller etter en arkivkode). Det kan også lages arkivdeler for en tidsperiode. Det er vanlig at det emne-/funksjonsordnede arkivet har ny arkivdel for hver kommunestyreperiode i kommunene eller hvert 5. år for andre. Arkivdel er referert fra (saks-)mappen for å angi hvilken arkivdel denne ligger i.

**Klassifikasjonssystem** angir hvordan sakene i en arkivdel er ordnet, f.eks. om det er et objektarkiv/seriearkiv med gårds- og bruksnummer, lønnsnummer, klientnummer e.a., eller om det er et emnearkiv/funksjonsordnet arkiv etter en fast arkivnøkkel.

**Klasse** er selve arkivkoden som i et eiendomsarkiv normalt er gårdsnummer/bruksnummer, evt. kommunenummer-gårdsnummer/bruksnummer. I et emne-/funksjonsordnet arkiv kan det være en kode som A40, 001 eller 2.5.13. En saksmappe vil normalt ha en primær klasse som inngår i hierarkiet, men kan også ha sekundære klasser. I GeoIntegrasjon brukes objektet klasse knyttet til (saks-)mappe som inneholder informasjon om både klassifikasjonssystemet og klassen. Mappen kan ha flere klasser. Den første er da den primære og er den som styrer ordningen inn i arkivdelen, men de øvrige er tilleggsinformasjon.

## Asynkron meldingsutveksling

Fiks Arkiv baserer seg på asynkron meldingsutveksling via Fiks Protokoll plattformen. Dette vil si at avsender ikke kan forvente at det vil utføres en handling på bakgrunn av sendt melding med det samme, men at handlingen vil skje en gang i fremtiden.

Fiks Protokoll plattformen er et sett med tjenester, hvor Fiks IO er tjenesten som sørger for den asynkrone maskin-til-maskin meldingsutvekslingen. 
I tillegg til meldingsutveksling via Fiks IO sørger Fiks Protokoll for validering av meldingstyper innenfor protokollen, godkjenning av avsender-system osv. Se mer om dette lenger nede eller les dokumentasjonen for Fiks Protkoll [her](https://developers.fiks.ks.no/tjenester/fiksprotokoll/).

Asynkron meldingsutveksling medfører at avsender må håndtere at sendte meldinger ikke nødvendigvis blir utført med en gang, men at man får svar på meldingen på et senere tidspunkt. Det vil være 4 mulige utfall av en melding:
- Svar som bekrefter at handlingen meldingen skulle utføre var vellykket
- Svar som inneholder en feilmelding
- Meldingens levetid utløper (TTL). Avsender må avgjøre om dette håndteres med re-sending eller på annen måte
- Du får svar som sier at meldingen er mottatt, men mangler bekreftelse på at handlingen ble utført. Gitt at mottaker har bekreftet å mottatt meldingen er ansvaret for handling nå overført til mottaker. 

![](https://ezzwuq.am.files.1drv.com/y4mWyYWe79WHYpmhLHSejZtLOgZq1lDBse8H4kuOjnLAln9j76KQ55KacJGaIWhAwcaBBv6m0xg-Fo4kqpr6GQFi2Vh17vZoqYVewDSE99DNJCtZ7eqzfGTex-a0I1VxmklYABdeA7Z8sjLjlq7C_yvYzsT9fOUUtNOkRSv7gt8iKl3459cR0F7qSeZAOoNdASyEm1lo1qbp007okgZ6j7ZMw)

Fiks Arkiv vil ha meldinger både for arkivering og spørring mot arkivet. For avsendersystem som ikke har behov for å sende all informasjon en komplett arkivmelding inneholder vil det utvikles forenklede klienter som fyller ut nødvendige felter for å skape en gyldig arkivmelding. 

## Validator og test/eksempelkode

### [Integrasjonstester (.NET)](https://github.com/ks-no/fiks-arkiv-integration-tests-dotnet)
Det er laget noen sett med integrasjonstester som oppretter meldinger til arkiv og validerer at man får tilbake riktig svar fra arkivet.
Disse kan brukes for å validere arkivsystem og som eksempel på hvordan man bygger opp en melding.

### [Validator](https://forvaltning.fiks.test.ks.no/fiks-validator/NewTestSession)
Det er laget en validator som kan brukes for å sende relativt enkle meldinger til arkiv og teste svaret som kommer tilbake.
Dette kan brukes for å validere arkivsystem og som eksmpel på xml for divserse meldingstyper.