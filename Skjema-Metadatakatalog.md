# Metadatakatalog

**Meldingstype**

Metadatakatalog er ikke en egen meldingstype, men den er importert og brukt i de fleste skjema for meldingstypene i denne protokollen.


**Skjema**

[metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd)

**Definisjon**

Inneholder datatyper brukt i de fleste meldingstypene og xsd-skjema for protokollen.
Den er basert på [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden) sin metadatakatalog med tilpasninger og tillegg.

## Innhold

Dokumentasjonen her inneholder både tekst og innhold hentet fra Noark-5 dokumentasjonen samt ny tekst og dokumentasjon for nye felter

## metadatakatalog

### Felter:

---
### `ID` 
###### M001-a
#### Definisjon
Base for ID'er som skal være på formatet for UID.

#### Arkivenhet
Brukes som base flere steder hvor det er en ID og som skal følge UID formatet. F.eks. `systemID` og `feilId`

#### Kilde


#### Arv
Nei

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Dette er en base for ID'er som skal være på formatet for UID.

---
### `systemID`
###### M001
#### Definisjon
Globalt unik identifikasjon av arkivenheten (UID).

#### Arkivenhet
_arkiv, arkivdel, klassifikasjonssystem, klasse, mappe, registrering, dokumentbeskrivelse, dokumentobjekt_

#### Kilde
Registreres automatisk av systemet

#### Arv
Nei

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Alle referanser fra en arkivenhet til en annen skal peke til arkivenhetens systemidentifikasjon. Dette gjelder også referanser fra en arkivdel til en annen, f.eks. mellom to arkivperioder som avleveres på forskjellig tidspunkt.

---
### `klasseID`
###### M002
#### Definisjon
Entydig identifikasjon av klassen innenfor klassifikasjonssystemet.

#### Arkivenhet
_klasse_

#### Kilde
Alle klasser i et klassifikasjonssystem opprettes vanligvis når et arkivsystem tas i bruk. Men enkelte løsninger kan tillate at det opprettes nye klasser ved behov (mest aktuelt ved objektbasert klassifikasjon).

#### Arv
I hierarkiske klassifikasjonssystemer (f.eks. statens arkivnøkkel) skal en underordnet klasse arve og aggregere (slå sammen) identifikasjonen fra alle overordnede klasser, se kommentar nedenfor.

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Ulike klassifikasjonssystemer innenfor samme arkivsystem kan inneholde en eller flere av de samme identifikasjonene. Identifikasjonen kan være rent nummerisk, men kan også være alfanumerisk og ha et logisk meningsinnhold. Merk at klasseID er identisk med begrepene ordningsverdi og arkivkode i Noark 4.

---
### `mappeID`
###### M003
#### Definisjon
Entydig identifikasjon av mappen innenfor det arkivet mappen tilhører. Andre arkiver innenfor samme arkivsystem, kan inneholde en eller flere av de samme kodene. Koden kan være rent nummerisk, men kan også ha en logisk oppbygning. Merk at mappeID er identisk med kombinasjonen saksår og sekvensnummer (oftest bare kalt "saksnummer") i Noark 4, se kommentarfeltet.
#### Arkivenhet
_mappe_

#### Kilde
Registreres automatisk av systemet etter interne regler

#### Arv
Ja til registrering og aggregeres i M004 registreringsID

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Saksår og sekvensnummer er ikke lenger obligatorisk identifikasjon i Noark 5, men det anbefales at dette mønsteret fremdeles brukes i sakarkiver. I slike tilfeller skal verdien i mappeID også kopieres til de to metadataelementene M011 saksaar og M012 sakssekvensnummer i saksmappen. Grunnen til dette er at det i noen tilfeller er nødvendig å skille de to elementene i saksnummeret, f.eks. ved sortering og i tjenestegrensesnittet.

---
### `registreringsID`
###### M004
#### Definisjon
Entydig identifikasjon av registreringen innenfor arkivet. Andre arkiver innenfor samme system kan inneholde den samme koden. Koden kan være rent nummerisk, men kan også ha en logisk oppbygging. Merk at registreringsID er identisk med saksår og sekvensnummer (oftest bare kalt "saksnummer") i kombinasjon med "dokumentnummer" i Noark 4, se kommentar.

#### Arkivenhet
_basisregistrering_

#### Kilde
Registreres automatisk av systemet etter interne regler

#### Arv
Kan arve M003 mappeID fra mappe og kombinere det med dokumentnummer

#### Betingelser
Skal normalt ikke kunne endres. Ved flytting til en annen mappe, kan endring av `registreringsID` forekomme.

#### Kommentarer
Saksnummer og dokumentnummer (f.eks. 2011/3869-8, dvs. dokumentnummer 8 i saksnummer 2011/3869) er ikke lenger obligatorisk identifikasjon i Noark 5, men det anbefales at dette mønsteret fremdeles brukes i sakarkiver. I slike tilfeller skal verdien for "dokumentnummer" kopieres til M015 journalpostnummer i journalposten.

---
### `versjonsnummer`
###### M005
#### Definisjon
Identifikasjon av versjoner innenfor ett og samme dokument.

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk når en ny versjon arkiveres

#### Arv
Nei

#### Betingelser
Skal ikke endres. Den eldste versjonen skal ha det laveste nummeret. Dersom arkiverte versjoner er slettet (gjelder ikke siste versjon), vil dette skape "huller" i nummerrekkefølgen.

#### Kommentarer
Versjonsnummer gjelder bare arkiverte versjoner. Annen versjons- håndtering ligger i komplett Noark, og genererer ikke metadata skal følge med i et arkivuttrekk.

---
### `arkivskaperID`
###### M006
#### Definisjon
Unik ID for arkivskaperen

#### Arkivenhet
_arkiv_

#### Kilde
Registreres manuelt ved opprettelsen av arkivet

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan være organisasjonsnummer (Brønnøysundregistrene) eller annen identifikasjon avtalt med arkivdepotet

---
### `dokumentnummer`
###### M007
#### Definisjon
Identifikasjon av dokumentene innenfor en registrering

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Registreres automatisk av systemet

#### Arv
Nei

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Dokumentnummeret avgjør i hvilken rekkefølge dokumentene vises i brukergrensesnittet. Normalt skal hoveddokument vises før vedleggene.

---
### `moetenummer`
###### M008
#### Definisjon
Identifikasjon av møter som et utvalg har avholdt, viser rekkefølgene på møtene

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres automatisk av systemet, eventuelt også manuelt

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `sakspartID`
###### M010
#### Definisjon
Unik ID for en sakspart

#### Arkivenhet
_sakspart_

#### Kilde
Registreres manuelt når sakspart opprettes

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan være personnummer eller annen identifikasjon

---
### `saksaar`
###### M011
#### Definisjon
Inngår i M003 mappeID. Viser året saksmappen ble opprettet.

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres automatisk når saksmappen opprettes

#### Arv
Kopieres fra M003 mappeID

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Se kommentar under M012 sakssekvensnummer

---
### `sakssekvensnummer`
###### M012
#### Definisjon
Inngår i M003 mappeID. Viser rekkefølgen når saksmappen ble opprettet innenfor året.

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres automatisk når saksmappen opprettes

#### Arv
Kopieres fra M003 mappeID

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Kombinasjonen saksår og sakssekvensnummer er ikke obligatorisk, men anbefales brukt i sakarkiver.

---
### `journalaar`
###### M013
#### Definisjon
Viser året journalposten ble opprettet

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk når journalposten opprettes

#### Arv
Kombineres med M014 journalsekvensnummer, se kommentar under denne

#### Betingelser
Skal ikke kunne endres

#### Kommentarer

---
### `journalsekvensnummer`
###### M014
#### Definisjon
Viser rekkefølgen når journalposten ble opprettet under året

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk når journalposten opprettes

#### Arv
Kombineres med M013 journalaar

#### Betingelser
Skal ikke kunne endres

#### Kommentarer
Kombinasjonen journalår og sekvensnummer er ikke obligatorisk, men anbefales brukt i sakarkiver. Noen rapporter er sortert på denne kombinasjonen, f.eks. løpende- og offentlig journal. Dersom journalår og sekvensnummer ikke brukes, må kronologiske utskrifter sorteres etter andre kriterier (f.eks. journalpostens opprettetDato). I Noark 4 skal sekvensnummeret vises før journalåret (f.eks. 25367/2011) for at det ikke skal blandes sammen med saksnummeret som har året først.

---
### `journalpostnummer`
###### M015
#### Definisjon
Inngår i M004 journalpostID. Viser rekkefølgen journalpostene ble opprettet innenfor saksmappen, f.eks. 2011/3869-8 (dokument nr. 8 i sak 2011/3869).

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk når journalposten opprettes

#### Arv
Kombineres med M003 mappeID

#### Betingelser
Skal normalt ikke endres, men ved flytting til en annen saksmappe kan journalposten få et nytt nummer (fordi det inngår i en annen nummerrekkefølge i denne mappen).

#### Kommentarer
Er ikke obligatorisk, men anbefales brukt i sakarkiver. Dersom journalpostnummer ikke brukes, må andre kriterier kunne identifisere journalpostenes rekkefølge innenfor saksmappen.

---
### `tittel`
###### M020
#### Definisjon
Tittel eller navn på arkivenheten

#### Arkivenhet
_arkiv_, _arkivdel_, _klassifikasjonssystem_, _klasse_, _mappe_, _basisregistrering_, _dokumentbeskrivelse_ (ikke _registrering_ og _dokumentobjekt_), forekommer også i _presedens_

#### Kilde
Registreres manuelt eller hentes automatisk fra innholdet i arkivdokumentet. Ja fra klassetittel dersom alle mapper skal ha samme tittel som klassen. Kan også hentes automatisk fra et fagsystem.

#### Arv
Kan eventuelt arves fra klasse, se ovenfor

#### Betingelser
Skal normalt ikke kunne endres etter at enheten er lukket, eller dokumentene arkivert

#### Kommentarer
For saksmappe og journalpost vil dette tilsvare "Sakstittel" og "Dokumentbeskrivelse". Disse navnene kan beholdes i grensesnittet.

---
### `beskrivelse`
###### M021
#### Definisjon
Tekstlig beskrivelse av arkivenheten

#### Arkivenhet
_arkiv_, _arkivdel_, _klassifikasjonssystem_, _klasse_, _mappe_, _basisregistrering_, _dokumentbeskrivelse_ (ikke _registrering_ og _dokumentobjekt_), forekommer også i arkivskaper og _presedens_

#### Kilde
Registreres manuelt 

#### Arv
Nei

#### Betingelser

#### Kommentarer
Tilsvarende attributt finnes ikke i Noark 4 (men noen tabeller hadde egne attributter for merknad som kunne brukes som et beskrivelsesfelt)

---
### `noekkelord`
###### M022
#### Definisjon
Nøkkeord eller stikkord som beskriver innholdet i enheten

#### Arkivenhet
_klasse_, _mappe_, _basisregistrering_

#### Kilde
Registreres vanligvis ved oppslag fra liste (f.eks. en tesaurus). Kan også registreres automatisk på grunnlag av dokumentinnhold eller integrering med fagsystem.

#### Arv
Nei

#### Betingelser

#### Kommentarer
Nøkkelord kan brukes for å forbedre mulighetene for søking og gjenfinning. Nøkkelord skal ikke erstatte klassifikasjon.

---
### `arkivskaperNavn`
###### M023
#### Definisjon
Navn på organisasjonen som har skapt arkivet

#### Arkivenhet
_arkiv_

#### Kilde
Registreres manuelt ved opprettelsen av arkivet.

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `forfatter`
###### M024
#### Definisjon
Navn på person (eller eventuelt organisasjon) som har forfattet eller skapt dokumentet.

#### Arkivenhet
_basisregistrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk av systemet, automatisk fra innholdet i dokumentet eller manuelt

#### Arv
Nei

#### Betingelser

#### Kommentarer
Sakarkiver har tradisjonelt ikke noen forfatter på journalposten, men kan eventuelt ha det på dokumentbeskrivelsen. I en journalpost vil derfor forfatter vanligvis være forstått som M307 saksbehandler (utgående og organinterne dokumenter) eller eventuelt M400 korrespondansepartNavn (ved inngående dokumenter). Fagsystemer uten korrespondansedokumenter bør normal ha en forfatter. Her kan personnavn eventuelt erstattes med en kilde (f.eks. et system).

---
### `offentligTittel`
###### M025
#### Definisjon
Offentlig tittel på arkivenheten, ord som skal skjermes er fjernet fra innholdet i tittelen (erstattet med ******)

#### Arkivenhet
_mappe_, _basisregistrering_

#### Kilde

#### Arv

#### Betingelser
Obligatorisk i arkivuttrekk dersom tittelen inneholder ord som skal skjermes, jf. M504 skjermingMetadata.

#### Kommentarer
I løpende og offentlig journaler skal også offentligTittel være med dersom ord i tittelfeltet skal skjermes.

---
### `arkivstatus`
###### M050
#### Definisjon
Status til arkivet

#### Arkivenhet
_arkiv_

#### Kilde
Registreres manuelt når arkivet opprettes eller ved skifte av status.

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier: 
- "Opprettet"
- "Avsluttet"

Skifte av status kan bare utføres av autoriserte personer.

#### Kommentarer
I løpende og offentlig journaler skal også offentligTittel være med dersom ord i tittelfeltet skal skjermes.

---
### `arkivdelstatus`
###### M051
#### Definisjon
Status til den arkivperioden som arkivdelen omfatter

#### Arkivenhet
_arkivdel_

#### Kilde
Registreres manuelt når arkivet opprettes eller ved skifte av status.

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Aktiv periode"
- "Overlappingsperiode"
- "Avsluttet periode"
- "Uaktuelle mapper"
  Skifte av status kan bare utføres av autoriserte personer.

Kodeliste eksempel:

| kode | beskrivelse         |
|------|---------------------|
| A    | Aktiv periode       |
| O    | Overlappingsperiode |
| P    | Avsluttet periode   |
| U    | Uaktuelle mapper    |

#### Kommentarer
Arkivdeler som avleveres skal ha status "Avsluttet periode".

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `saksstatus`
###### M052
#### Definisjon
Status til saksmappen, dvs. hvor langt saksbehandlingen har kommet.

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres automatisk gjennom forskjellig saksbehandlings- funksjonalitet, eller overstyres manuelt.

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Under behandling"
- "Avsluttet"
- "Utgår"
  Skifte av status kan bare utføres av autoriserte personer.

Kodeliste eksempel:

| kode | beskrivelse                |
|------|----------------------------|
| B    | Under behandling           |
| A    | Avsluttet                  |
| U    | Utgår                      |
| R    | Opprettet av saksbehandler |
| S    | Avsluttet av saksbehandler |
| P    | Unntatt prosesstyring      |
| F    | Ferdig fra saksbehandler   |

#### Kommentarer
Saksmapper som avleveres skal ha status "Avsluttet" eller "Utgår".

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `journalstatus`
###### M053
#### Definisjon
Status til journalposten, dvs. om dokumentet er registrert, under behandling eller endelig arkivert.

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk gjennom forskjellig saksbehandlings- funksjonalitet, eller overstyres manuelt.

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier: 
- "Journalført"
- "Ferdigstilt fra saksbehandler" 
- "Godkjent av leder"
- "Ekspedert"
- "Arkivert"
- "Utgår"
- "Midlertidig registrering av innkommende dokument"
- "Saksbehandler har registrert innkommende dokument"
- "Reservert dokument"

Skifte av status kan bare utføres av autoriserte personer.

Kodeliste eksempel:

| kode | beskrivelse                                       |
|------|---------------------------------------------------|
| J    | Journalført                                       |
| F    | Ferdigstilt fra saksbehandler                     |
| G    | Godkjent av leder                                 |
| E    | Ekspedert                                         |
| A    | Arkivert                                          |
| U    | Utgår                                             |
| M    | Midlertidig registrering av innkommende dokument  |
| S    | Saksbehandler har registrert innkommende dokument |
| R    | Reservert dokument                                |

#### Kommentarer
Journalposter som avleveres skal ha status "Arkivert" eller "Utgår".

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `dokumentstatus`
###### M054
#### Definisjon
Status til dokumentet

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Kan endres automatisk ved endring i saksstatus eller journalstatus.

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Dokumentet er under redigering" 
- "Dokumentet er ferdigstilt"


Kodeliste eksempel:

| kode | beskrivelse                                       |
|------|---------------------------------------------------|
| B    | Dokumentet er under redigering                    |
| F    | Dokumentet er ferdigstilt                         |

#### Kommentarer
Dokumentbeskrivelser som avlevers skal ha status "Dokumentet er ferdigstilt".

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `moeteregistreringsstatus`
###### M055
#### Definisjon
Status til møteregistreringen

#### Arkivenhet
_moeteregistrering_

#### Kilde

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Valgfrie verdier, eksempler:
- "Ferdig behandlet av utvalget"
- "Utsatt til nytt møte i samme utvalg"
- "Sendt tilbake til foregående utvalg"

#### Kommentarer


---
### `presedensstatus`
###### M056
#### Definisjon
Informasjon om presedensen er gjeldende eller foreldet

#### Arkivenhet
_saksmappe_ eller _journalpost_

#### Kilde
Registreres manuelt ved foreldelse

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Gjeldende"
- "Foreldet"

Kodeliste eksempel:

| kode | beskrivelse |
|------|-------------|
| G    | Gjeldende   |
| F    | Foreldet    |

#### Kommentarer

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `journalposttype`
###### M082
#### Definisjon
Navn på type journalpost

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk av systemet eller manuelt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Inngående dokument"
- "Utgående dokument"
- "Organinternt dokument for oppfølging"
- "Organinternt dokument uten oppfølging"
- "Saksframlegg"

Kodeliste eksempel:

| kode         | beskrivelse                           |
|--------------|---------------------------------------|
| I            | Inngående dokument                    |
| U            | Utgående dokument                     |
| N            | Organinternt dokument for oppfølging  |
| X            | Organinternt dokument uten oppfølging |
| S            | Saksframlegg                          |

#### Kommentarer
Tilsvarer "Noark dokumenttype" i Noark 4

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `dokumenttype`
###### M083
#### Definisjon
Navn på type dokument

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Registreres automatisk av systemet eller manuelt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Ingen obligatoriske typer. Aktuelle kode/beskrivelser kan f.eks. være:

| kode         | beskrivelse        |
|--------------|--------------------|
| SØKNAD       | Søknad             |
| MELDING      | Melding            |
| KORR         | Korrespondanse     |
| KART         | Kart               |
| FOTO         | Foto               |
| TEGNING      | Tegning            |
| ANSVKONTO    | Ansvar og kontroll |
| TILSYN       | Tilsyn             |
| AVTALE       | Avtale             |
| VEDTAK       | Vedtak             |
| FERDIGATTEST | Ferdigattest       |


#### Kommentarer
Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `merknadstype`
###### M084
#### Definisjon
Navn på type merknad

#### Arkivenhet
_mappe_, _basisregistrering_ og _dokumentbeskrivelse_

#### Kilde
Registreres automatisk av systemet eller manuelt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Ingen obligatoriske typer. Aktuelle verdier kan f.eks. være: 
- "Merknad fra saksbehandler"
- "Merknad fra leder"
- "Arkivmerknad"

Kodeliste eksempel:

| kode         | beskrivelse               |
|--------------|---------------------------|
| MS           | Merknad fra saksbehandler |
| ML           | Merknad fra leder         |
| MA           | Arkivmerknad              |


#### Kommentarer
Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `moeteregistreringstype`
###### M085
#### Definisjon
Navn på type møteregistrering

#### Arkivenhet
_moeteregistrering_

#### Kilde

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Ingen obligatoriske typer. Aktuelle verdier kan f.eks. være: 
- "Møteinnkalling"
- "Saksframlegg"
- "Saksprotokoll"
- "Møteprotokoll"
- "Saksliste"
- "Offentlig saksliste"
- "Vedlegg til møtesak"

Kodeliste eksempel:

| kode | beskrivelse          |
|------|----------------------|
| MI   | Møteinnkalling       |
| SF   | Saksframlegg         |
| SP   | Saksprotokoll        |
| MP   | Møteprotokoll        |
| SL   | Saksliste            |
| OL   | Offentlig saksliste  |
| VL   | Vedlegg til møtesak  |

---
### `klassifikasjonstype`
###### M086
#### Definisjon
Type klassifikasjonssystem

#### Arkivenhet
_klassifikasjonssystem_

#### Kilde
Registreres manuelt ved opprettelse av klassifikasjonssystem

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Ingen obligatoriske typer. Aktuelle verdier kan f.eks. være: 
- "Gårds- og bruksnummer"
- "Funksjonsbasert, hierarkisk"
- "Emnebasert, hierarkisk arkivnøkkel"
- "Emnebasert, ett nivå"
- "K-koder"
- "Mangefasettert, ikke hierarki"
- "Objektbasert" 
- "Fødselsnummer"

Kodeliste eksempel:

| kode | beskrivelse                        |
|------|------------------------------------|
| GBN  | Gårds- og bruksnummer              |
| FH   | Funksjonsbasert, hierarkisk        |
| EH   | Emnebasert, hierarkisk arkivnøkkel |
| E1   | Emnebasert, ett nivå               |
| KK   | K-koder                            |
| MF   | Mangefasettert, ikke hierarki      |
| UO   | Objektbasert                       |
| PNR  | Fødselsnummer                      |


#### Kommentarer
Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `korrespondanseparttype` - M087
#### Definisjon
Type korrespondansepart

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk knyttet til funksjonalitet i forbindelse med opprettelse av journalpost, kan også registreres manuelt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier: 
- "Avsender"
- "Mottaker"
- "Kopimottaker"
- "Gruppemottaker"
- "Intern avsender"
- "Intern mottaker"
- "Intern kopimottaker"

Kodeliste eksempel:

| kode | beskrivelse         |
|------|---------------------|
| EA   | Avsender            |
| EM   | Mottaker            |
| EK   | Kopimottaker        |
| GM   | Gruppemottaker      |
| IA   | Intern avsender     |
| IM   | Intern mottaker     |
| IK   | Intern kopimottaker |


#### Kommentarer
Korrespondansetype forekommer én gang innenfor objektet korrespondansepart, men denne kan forekomme flere ganger innenfor en journalpost.

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `moetesakstype`
###### M088
#### Definisjon
Navn på type møtesak

#### Arkivenhet
_moeteregistrering_

#### Kilde
Registreres automatisk knyttet til funksjonalitet i forbindelse med opprettelse av journalpost, kan også registreres manuelt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Foreslåtte verdier: 
- "Politisk sak"
- "Delegert møtesak"
- "Referatsak" 
- "Interpellasjon"
- "Annet"

Kodeliste eksempel:

| kode | beskrivelse                  |
|------|------------------------------|
| PS   | Politisk sak                 |
| DS   | Delegert møtesak             |
| RS   | Referatsak                   |
| FO   | Forespørsel (interpellasjon) |
| AN   | Annet                        |


#### Kommentarer
Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `slettingstype` 
###### M089
#### Definisjon
Navn på hvilken type objekt som er slettet

#### Arkivenhet
_arkivdel_, _dokumentbeskrivelse_

#### Kilde

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Sletting av produksjonsformat"
- "Sletting av tidligere versjon"
- "Sletting av variant med sladdet informasjon" 
- "Sletting av hele innholdet i arkivdelen"

Kodeliste eksempel:

| kode | beskrivelse                                 |
|------|---------------------------------------------|
| SP   | Sletting av produksjonsformat               |
| SV   | Sletting av tidligere versjon               |
| SS   | Sletting av variant med sladdet informasjon |
| SA   | Sletting av hele innholdet i arkivdelen     |


#### Kommentarer
Siste versjon av et dokument skal vanligvis ikke kunne slettes. Sletting av innholdet i en arkivdel skal bare kunne utføres av autorisert personale.

Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `saksdato` 
###### M100
#### Definisjon
Datoen saken er opprettet

#### Arkivenhet
_saksmappe_

#### Kilde
Settes automatisk til samme dato som _M600 opprettetDato_

#### Arv
Nei

#### Betingelser
Skal kunne endres manuelt inntil saksmappen avsluttes

#### Kommentarer

---
### `journaldato` 
###### M101
#### Definisjon
Datoen journalposten er opprettet/arkivert

#### Arkivenhet
_journalpost_

#### Kilde
Settes automatisk til samme dato som _M600 opprettetDato_. Oppdateres til _M604 arkivertDato_ når dokumentene som tilhørere journalposten arkiveres.

#### Arv
Nei

#### Betingelser
Skal kunne endres manuelt inntil arkivering

#### Kommentarer

---
### `moetedato` 
###### M102
#### Definisjon
Datoen når et utvalgsmøte blir avholdt

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres manuelt ved opprettelsen av en møtemappe

#### Arv
Nei

#### Betingelser
Skal kunne endres manuelt inntil arkivering

#### Kommentarer

---
### `dokumentetsDato` 
###### M103
#### Definisjon
Dato som er påført selve dokumentet

#### Arkivenhet
_journalpost_

#### Kilde
Datoen hentes automatisk fra dokumentet, eller registreres manuelt

#### Arv
Nei

#### Betingelser
Skal kunne endres manuelt inntil arkivering

#### Kommentarer
Kan brukes både for inngående, utgående og organinterne dokumenter

---
### `mottattDato` 
###### M104
#### Definisjon
Dato et eksternt dokument ble mottatt

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt eller automatisk av systemet ved elektronisk kommunikasjon

#### Arv
Nei

#### Betingelser
Skal ikke kunne endres ved automatisk registrering, dato for mottak av fysiske dokumenter skal kunne endres inntil arkivering

#### Kommentarer
Merk at mottattDato ikke behøver å være identisk med _M600 opprettetDato_

---
### `sendtDato` 
###### M105
#### Definisjon
Dato et internt produsert dokument ble sendt/ekspedert

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt eller automatisk av systemet ved elektronisk kommunikasjon

#### Arv
Nei

#### Betingelser
Skal ikke kunne endres ved automatisk registrering, dato for forsendelse av fysiske dokumenter skal kunne endres inntil arkivering

#### Kommentarer

---
### `utlaantDato` 
###### M106
#### Definisjon
Dato når en fysisk saksmappe eller journalpost ble utlånt

#### Arkivenhet
_saksmappe_, _journalpost_

#### Kilde
Registreres manuelt ved utlån

#### Arv
Nei

#### Betingelser
Utlån skal også kunne registreres etter at en saksmappe er avsluttet, eller etter at dokumentene i en journalpost ble arkivert.

#### Kommentarer
Det er ikke spesifisert noen dato for tilbakelevering. Tilbakelevering kan markeres ved at _M106 utlaantDato_ slettes. Det er ingen krav om obligatorisk logging av utlån av fysiske dokumenter.

---
### `arkivperiodeStartDato` 
###### M107
#### Definisjon
Dato for starten av en arkivperiode

#### Arkivenhet
_arkivdel_

#### Kilde
Settes automatisk til samme dato som M600 opprettetDato

#### Arv
Nei

#### Betingelser
Skal kunne endres manuelt

#### Kommentarer
Det kan tenkes tilfeller hvor startdatoen ikke er identisk med datoen arkivdelen ble opprettet

---
### `arkivperiodeSluttDato` 
###### M108
#### Definisjon
Dato for slutten av en arkivperiode

#### Arkivenhet
_arkivdel_

#### Kilde
Settes automatisk til samme dato som _M602 avsluttetDato_

#### Arv
Nei

#### Betingelser
Skal kunne endres manuelt

#### Kommentarer
Det kan forekomme tilfeller hvor sluttdatoen ikke er identisk med datoen arkivdelen ble avsluttet.

---
### `forfallsdato` 
###### M109
#### Definisjon
Dato som angir fristen for når et inngående dokument må være besvart

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt

#### Arv
Nei

#### Betingelser

#### Kommentarer
Forfallsdato kan være angitt som en betingelse i det inngående dokumentet

---
### `offentlighetsvurdertDato` 
###### M110
#### Definisjon
Datoen da offentlighetsvurdering ble foretatt

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk knyttet til funksjonalitet for skjerming

#### Arv
Nei

#### Betingelser

#### Kommentarer
Dato for offentlighetsvurdering kan brukes dersom inngående dokumenter automatisk blir midlertidig skjermet ved mottak, og offentlighetsvurderingen skjer på et litt senere tidspunkt.

---
### `presedensDato` 
###### M111
#### Definisjon
Datoen på presedensen

#### Arkivenhet
_saksmappe_ eller _journalpost_

#### Kilde
Registreres manuelt ved opprettelse av presedens, men bør også kunne hentes automatisk fra M103 dokumentetsDato på journalposten presedensen opprettes på.

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `journalStartDato` 
###### M112
#### Definisjon
Startdato for journalutskriftene som inngår i avleveringspakken.

#### Arkivenhet
Egne filer med journalutskrift for løpende og offentlig journal:
loependeJournal.xml og offentligJournal.xml.

#### Kilde
Registreres når avleveringspakken produseres

#### Arv
Nei

#### Betingelser
Startdato skal selekteres på M101 journaldato

#### Kommentarer
Startdatoen vil vanligvis være identisk med M107 arkivperiodeStartdato

---
### `journalSluttDato` 
###### M113
#### Definisjon
Sluttdato for journalutskriftene som inngår i avleveringspakken.

#### Arkivenhet
Egne filer med journalutskrift for løpende og offentlig journal:
loependeJournal.xml og offentligJournal.xml.

#### Kilde
Registreres når avleveringspakken produseres

#### Arv
Nei

#### Betingelser
Sluttdato skal selekteres på M101 journaldato

#### Kommentarer
Sluttdatoen vil vanligvis være identisk med M108 arkivperiodeSluttdato

---
### `referanseForloeper` 
###### M202
#### Definisjon
Referanse til den arkivdelen som er forløper for denne arkivdelen, dvs. inneholder forrige arkivperiode.

#### Arkivenhet
_arkivdel_

#### Kilde
Registreres automatisk når arkivdelen som er arvtaker opprettes

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `referanseArvtaker` 
###### M203
#### Definisjon
Referanse til den arkivdelen som er arvtaker for denne arkivdelen, dvs.
inneholder neste arkivperiode.

#### Arkivenhet
_arkivdel_

#### Kilde
Registreres automatisk når det opprettes en arkivdel som defineres som arvtaker til en eksisterende arkivdel

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `referanseArkivdel` 
###### M208
#### Definisjon
Referanse til arkivdelen som denne arkivenheten er tilknyttet

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk, kan overstyres manuelt

#### Arv
Nei

#### Betingelser

#### Kommentarer
Alle mapper skal ha referanse til arkivdel (selv om tilhørigheten til arkivdel også kan finnes via klasse og klassifikasjonssystem). En mappe, registrering eller en dokumentbeskrivelse som har en annen skjerming, kassasjonsbestemmelse eller dokumentmedium (fysisk/elektronisk) enn resten av dokumentene som tilhører arkivdelen, kan ha referanse til en annen arkivdel som inneholder informasjon om disse "unntakene". Slike arkivdeler vil ikke ha egne barn (dvs. underordnede arkivenheter). Merk at selv om disse arkivenhetene har referanse til en "tom" arkivdel, tilhører de indirekte også den arkivdelen som er utgangspunktet for den hierarkiske arkivstrukturen. Opplysninger om skjerming, kassasjonsbestemmelse og dokumentmedium skal arves fra arkivenheten det refereres til. Slik arv skal da overstyre arven gjennom selve arkivstrukturen. Et eksempel: Alle saksmapper som tilhører en bestemt klasse skal kasseres etter 10 år, unntatt de organinterne dokumentene som skal bevares. Disse dokumentene kan da automatisk tilordnes en annen arkivdel når journalposter med organinterne dokumenter opprettes.

---
### `referanseSekundaerKlassifikasjon` 
###### M209
#### Definisjon
Referanse til sekundærklassifikasjon. Kan også referere til flere enn én sekundær klassifikasjon (tertiærklassifikasjon osv.)

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres automatisk ved klassifikasjon

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan også brukes for å bygge opp mangefasettert klassifikasjon og kommunenes klassifikasjonssystem "K-kodene".

---
### `referanseTilMappe` 
###### M210
#### Definisjon
Kryssreferanse til en _mappe_ fra en annen _mappe_ eller _basisregistrering_

#### Arkivenhet
_mappe_, _basisregistrering_

#### Kilde
Registreres automatisk når kryssreferanse opprettes

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `referanseTilRegistrering` 
###### M212
#### Definisjon
Kryssreferanse til en _basisregistrering_ fra en annen _basisregistrering_ eller _mappe_

#### Arkivenhet
_mappe_, _basisregistrering_

#### Kilde
Registreres automatisk når kryssreferanse opprettes

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `referanseAvskrivesAvJournalpost` 
###### M215
#### Definisjon
Referanse til en eller flere journalposter som avskriver denne journalposten

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt eller automatisk ved avskrivning

#### Arv
Nei

#### Betingelser

#### Kommentarer

---
### `referanseDokumentfil` 
###### M218
#### Definisjon
Referanse til filen som inneholder det elektroniske dokumentet som dokumentobjektet beskriver

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk når et dokument tilknyttes en registrering, når det arkiveres flere versjoner av et dokument, når det lages en egen variant av dokumentet og når dokumentet konverteres til nye formater

#### Arv
Nei

#### Betingelser

#### Kommentarer
Referansen skal være en "sti" (dvs. også inneholde katalogstrukturen) til filnavnet som gjør det mulig å identifisere riktig fil i et arkivuttrekk. Stien skal angis relativt i forhold til filen arkivstruktur.xml.

---
### `referanseForrigeMoete` 
###### M221
#### Definisjon
Referanse til forrige utvalgsmøte

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres manuelt

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan brukes dersom et møte går over flere dager

---
### `referanseNesteMoete` 
###### M222
#### Definisjon
Referanse til neste utvalgsmøte

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres manuelt

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan brukes dersom et møte går over flere dager

---
### `referanseTilMoeteregistrering` 
###### M223
#### Definisjon
Referanse til en annen møteregistrering

#### Arkivenhet
_moeteregistrering_

#### Kilde

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan brukes for å knytte sammen dokumenter som tilhører samme "møtesak" (Møtemappen har ikke noe eget nivå for møtesaker.)

---
### `referanseFraMoeteregistrering` 
###### M224
#### Definisjon
Referanse fra en annen møteregistrering

#### Arkivenhet
_moeteregistrering_

#### Kilde

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kan brukes for å knytte sammen dokumenter som tilhører samme "møtesak"

---
### `dokumentmedium` 
###### M300
#### Definisjon
Angivelse av om arkivenheten inneholder fysiske dokumenter, elektroniske dokumenter eller en blanding av fysiske og elektroniske dokumenter

#### Arkivenhet
_arkiv_, _arkivdel_, _mappe_, _basisregistrering_, _dokumentbeskrivelse_

#### Kilde
Arves fra overordnet nivå, kan overstyres manuelt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Fysisk medium"
- "Elektronisk arkiv"
- "Blandet fysisk og elektronisk arkiv"

Kodeliste eksempel:

| kode | beskrivelse                         |
|------|-------------------------------------|
| F    | Fysisk medium                       |
| E    | Elektronisk arkiv                   |
| B    | Blandet fysisk og elektronisk arkiv |

#### Kommentarer
Obligatorisk ved blanding av fysisk og elektronisk arkiv. Er hele arkivet enten fysisk eller elektronisk, er det tilstrekkelig med verdi på arkivnivå. Er en hel arkivdel enten fysisk eller elektronisk, er det tilstrekkelig å angi det på arkivdelnivå. Dersom underordnede arkivdeler inneholder både fysiske og elektroniske dokumenter, må informasjon om dette arves nedover i hierarkiet. Se også kommentar til M208 _referanseArkivdel_.

---
### `oppbevaringssted` 
###### M301
#### Definisjon
Stedet hvor de fysiske dokumentene oppbevares. Kan være angivelse av rom, hylle, skap osv. Overordnede arkivdeler (f.eks. en arkivdel) kan oppbevares på flere steder.

#### Arkivenhet
_arkiv_, _arkivdel_, _mappe_, _basisregistrering_, _dokumentbeskrivelse_

#### Kilde
Arves fra overordnet nivå, kan overstyres manuelt

#### Arv

#### Betingelser

#### Kommentarer
Fysiske dokumenters plassering skal ellers gå fram av arkivstrukturen. Fysiske dokumenter i et sakarkiv skal i utgangspunktet være ordnet i overordnede omslag (f.eks. hengemapper) etter stigende klasseID. Innenfor hver av disse skal omslagene skal dokumentene ligge i fysiske saksmapper som er ordnet etter stigende mappeID. Innenfor saksmappene skal dokumentene være ordnet etter stigende journalpostnummer ("dokumentnummer"). Vedlegg skal legges sammen med tilhørende hoveddokument.

---
### `partNavn` 
###### M302
#### Definisjon
Navn på virksomhet eller person som er part

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres manuelt eller automatisk fra fagsystem

#### Arv

#### Betingelser

#### Kommentarer

---
### `partRolle` 
###### M303
#### Definisjon
Angivelse av rollen til parten

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres manuelt eller automatisk fra fagsystem

#### Arv
[_kode_](#kode---fiks-arkiv-001)


#### Betingelser
Her er det mange tenkelige roller avhengig av type sak, f.eks. 
- Klient
- Pårørende 
- Formynder
- Advokat

Kodeliste eksempel:

| kode | beskrivelse     |
|------|-----------------|
| K    | Klient          |
| P    | Pårørende arkiv |
| F    | Formynder       |
| A    | Advokat         |

#### Kommentarer

---
### `antallVedlegg` 
###### M304
#### Definisjon
Antall fysiske vedlegg til et fysisk hoveddokument

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt

#### Arv

#### Betingelser

#### Kommentarer

---
### `administrativEnhet` 
###### M305
#### Definisjon
Identifikator til avdeling, kontor eller annen administrativ enhet som har ansvaret for saksbehandlingen

#### Arkivenhet
_saksmappe_, _journalpost_, _moeteregistrering_

#### Kilde
Registreres automatisk f.eks. på grunnlag av innlogget bruker, kan overstyres

#### Arv
[_identifikatorer_](#identifikatorer---fiks-arkiv-002)

#### Betingelser

#### Kommentarer
Merk at på journalpostnivå grupperes administrativEnhet sammen med M307 saksbehandler inn i korrespondansepart. Dette muliggjør individuell behandling når det er flere mottakere, noe som er særlig aktuelt ved organinterne dokumenter som skal følges opp.


---
### `saksansvarlig`
###### M306
#### Definisjon
Identifikator til saksansvarlig

#### Arkivenhet
_saksmappe_

#### Kilde
Registreres automatisk på grunnlag av innlogget bruker eller annen saksbehandlingsfunksjonalitet (f.eks. saksfordeling), kan overstyres manuelt

#### Arv
[_identifikatorer_](#identifikatorer---fiks-arkiv-002)

#### Betingelser

#### Kommentarer

---
### `saksbehandler`
###### M307
#### Definisjon
Identifikator til saksbehandler

#### Arkivenhet
_journalpost_, _moeteregistrering_

#### Kilde
Registreres automatisk på grunnlag av innlogget bruker eller annen saksbehandlingsfunksjonalitet (f.eks. saksfordeling), kan overstyres manuelt.

#### Arv
[_identifikatorer_](#identifikatorer---fiks-arkiv-002)

#### Betingelser

#### Kommentarer
Merk at saksbehandler grupperes inn i korrespondansepart på journalpostnivå. Se kommentar til M305 _administrativEnhet_.

---
### `journalenhet`
###### M308
#### Definisjon
Navn på enhet som har det arkivmessige ansvaret for kvalitetssikring av arkivdanningen, og eventuelt registrering (journalføring) og arkivering av fysiske dokumenter

#### Arkivenhet
_saksmappe_, _journalpost_

#### Kilde
Registreres automatisk på grunnlag av innlogget bruker, kan overstyres manuelt

#### Arv
Ja fra _saksmappe_ til _journalpost_

#### Betingelser
Er ikke lenger obligatorisk i Noark 5. Journalenhet er helt uavhengig av administrativ enhet. Kan f.eks. brukes som seleksjonskriterium ved produksjon av rapporter. Det anbefales ikke å knytte tilgangsrettigheter til journalenhet.

#### Kommentarer

---
### `utlaantTil` 
###### M309
#### Definisjon
Navnet på person som har lånt en fysisk saksmappe

#### Arkivenhet
_saksmappe_, _journalpost_

#### Kilde
Registreres manuelt ved utlån

#### Arv

#### Betingelser
Utlån skal også kunne registreres etter at en saksmappe er avsluttet, eller at dokumentene i en journalpost ble arkivert

#### Kommentarer

---
### `merknadstekst` 
###### M310
#### Definisjon
Merknad fra saksbehandler, leder eller arkivpersonale.

#### Arkivenhet
_mappe_, _basisregistrering_ og _dokumentbeskrivelse_

#### Kilde
Registreres manuelt

#### Arv

#### Betingelser

#### Kommentarer
Merknaden bør gjelde selve saksbehandlingen eller forhold rundt arkiveringen av dokumentene som tilhører arkivenheten.

---
### `presedensHjemmel` 
###### M311
#### Definisjon
Lovparagrafen som saken eller journalposten danner presedens for

#### Arkivenhet
_saksmappe_ eller _journalpost_

#### Kilde
Registreres manuelt ved opprettelse av presedens

#### Arv

#### Betingelser

#### Kommentarer

---
### `rettskildefaktor` 
###### M312
#### Definisjon
En argumentkilde som brukes til å løse rettslige problemer. En retts- anvender som skal ta stilling til et juridisk spørsmål, vil ta utgangspunkt i en rettskildefaktor.

#### Arkivenhet
_saksmappe_ eller _journalpost_

#### Kilde
Registreres manuelt ved opprettelse av presedens

#### Arv

#### Betingelser

#### Kommentarer
En rettskildefaktor kan være en lov- eller forskriftstekst, lovforarbeider, domstolspraksis, andre myndigheters praksis, privates praksis (kontraktspraksis), rettsoppfatninger, reelle hensyn, folkerett, EU-/ EØS- rett mv.

---
### `seleksjon`
###### M313
#### Definisjon
Beskrivelse av kriteriene som er brukt ved seleksjon av journalrapportenes innhold.

#### Arkivenhet
Egne filer med journalutskrift for løpende og offentlig journal:
loependeJournal.xml og offentligJournal.xml

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Både løpende og offentlig journal er i utgangspunktet selektert etter journaldato. Andre kriterier kan eventuelt brukes i tillegg.

---
### `utvalg` 
###### M370
#### Definisjon
Navn på utvalget som avholdt møte

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres manuelt ved opprettelsen av møtemappen

#### Arv

#### Betingelser

#### Kommentarer

---
### `moetested` 
###### M371
#### Definisjon
Sted hvor møtet ble avholdt

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres manuelt ved opprettelsen av møtemappen

#### Arv

#### Betingelser

#### Kommentarer

---
### `moetedeltakerNavn` 
###### M372
#### Definisjon
Navn på person som var til stedet på møtet

#### Arkivenhet
_moetemappe_

#### Kilde
Registreres manuelt ved opprettelsen av møtemappen, kan eventuelt også hentes automatisk fra f.eks. møteinnkalling

#### Arv

#### Betingelser

#### Kommentarer

---
### `moetedeltakerFunksjon` 
###### M373
#### Definisjon
Funksjon eller rolle til personen som deltok på møtet

#### Arkivenhet
_moetemappe_

#### Kilde

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Ingen obligatoriske typer. Aktuelle verdier kan f.eks. være: 
- "Møteleder"
- "Referent"

Kodeliste eksempel:

| kode | beskrivelse |
|------|-------------|
| M    | Møteleder   |
| R    | Referent    |

#### Kommentarer

---
### `korrespondansepartNavn` 
###### M400
#### Definisjon
Navn på person eller organisasjon som er avsender eller mottaker av dokumentet

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer
Navn på korrespondansepart forekommer én gang innenfor objektet korrespondansepart, men denne kan forekomme flere ganger innenfor en journalpost. De samme gjelder alle elementene nedenfor.

---
### `postadresse` 
###### M406
#### Definisjon
Postadressen til en avsender/mottaker eller sakspart

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer
Navn på korrespondansepart forekommer én gang innenfor objektet korrespondansepart, men denne kan forekomme flere ganger innenfor en journalpost. De samme gjelder alle elementene nedenfor.

---
### `postnummer` 
###### M407
#### Definisjon
Postnummeret til en avsender/mottaker eller sakspart

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer

---
### `poststed` 
###### M408
#### Definisjon
Poststedet til en avsender/mottaker eller sakspart

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer

---
### `land` 
###### M409
#### Definisjon
Land dersom adressen er i utlandet

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer

---
### `epostadresse` 
###### M410
#### Definisjon
E-postadressen til en avsender/mottaker eller sakspart

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer

---
### `telefonnummer` 
###### M411
#### Definisjon
Telefonnummeret til en avsender/mottaker eller sakspart

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer

---
### `kontaktperson` 
###### M412
#### Definisjon
Kontaktperson hos en organisasjon som er avsender eller mottaker, eller sakspart

#### Arkivenhet
_journalpost_, _sakspart_

#### Kilde
Registreres manuelt eller automatisk fra dokumentet

#### Arv

#### Betingelser

#### Kommentarer

---
### `kassasjonsvedtak` 
###### M450
#### Definisjon
Handling som skal utføres ved bevaringstidens slutt.

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved opprettelse av arkivdel eller klasse. Arves til underliggende enheter, men kan endres manuelt.

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Bevares"
- "Kasseres"
- "Vurderes senere"

Kodeliste eksempel:

| kode | beskrivelse     |
|------|-----------------|
| B    | Bevares         |
| K    | Kasseres        |
| G    | Vurderes senere |
| U    | Utført          |

#### Kommentarer

---
### `bevaringstid` 
###### M451
#### Definisjon
Antall år dokumentene som tilhører denne arkivdelen skal bevares.

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved opprettelse av arkivdel eller klasse. Arves til underliggende enheter, men kan endres manuelt.

#### Arv

#### Betingelser

#### Kommentarer
Tidspunktet for når bevaringstiden starter å løpe, vil vanligvis være når en mappe avsluttes. Men andre regler kan være aktuelle.

---
### `kassasjonsdato` 
###### M452
#### Definisjon
Dato for når dokumentene som tilhører denne arkivenheten skal kunne kasseres, eller vurderes for bevaring og kassasjon på ny

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Datoen beregnes automatisk på grunnlag av _M451 Bevaringstid_, eller registreres manuelt

#### Arv

#### Betingelser

#### Kommentarer

---
### `kassasjonshjemmel` 
###### M453
#### Definisjon
Angivelse av hjemmel for kassasjon

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved opprettelse av arkivdel eller klasse. Arves til underliggende enheter, men kan endres manuelt

#### Arv

#### Betingelser

#### Kommentarer
Hjemmel kan f.eks. være Riksarkivarens bevarings- og kassasjons- vedtak.

---
### `tilgangsrestriksjon` 
###### M500
#### Definisjon
Angivelse av at dokumentene som tilhører arkivenheten ikke er offentlig tilgjengelig i henhold til offentlighetsloven eller av en annen grunn

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved valg fra liste, kan også registres automatisk

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatorisk verdier er de som er av typen "Unntatt etter offentlighetsloven ...". Resten er valgfrie verdier

Kodeliste:

| kode | beskrivelse                                  |
|------|----------------------------------------------|
| B    | Begrenset etter sikkerhetsinstruksen         |
| K    | Konfidensielt etter sikkerhetsinstruksen     |
| H    | Hemmeling etter sikkerhetsinstruksen         |
| F    | Fortrolig etter sikkerhetsinstruksen         |
| SF   | Strengt fortrolig etter sikkerhetsinstruksen |
| 5    | Unntatt etter offentlighetsloven § 5         |
| 5a   | Unntatt etter offentlighetsloven § 5a        |
| 6    | Unntatt etter offentlighetsloven § 6         |
| 11   | Unntatt etter offentlighetsloven § 11        |
| XX   | Midlertidig sperret                          |

#### Kommentarer

---
### `skjermingshjemmel` 
###### M501
#### Definisjon
Henvisning til hjemmel (paragraf) i offentlighetsloven, sikkerhetsloven eller beskyttelsesinstruksen

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk på grunnlag av valgt tilgangskode, kan overstyres manuelt

#### Arv

#### Betingelser

#### Kommentarer

---
### `skjermingMetadata` 
###### M502
#### Definisjon
Angivelse av hvilke metadataelementer som skal skjermes.

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved valg fra liste eller annen funksjonalitet, kan også registreres automatisk

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser

Obligatoriske verdier:
- "Skjerming klasseID"
- "Skjerming tittel klasse"
- "Skjerming tittel mappe - unntatt første linje" 
- "Skjerming tittel mappe - utvalgte ord" 
- "Skjerming navn part i sak"
- "Skjerming tittel registrering - unntatt første linje" 
- "Skjerming tittel registrering - utvalgte ord" 
- "Skjerming navn avsender"
- "Skjerming navn mottaker"
- "Skjerming tittel dokumentbeskrivelse" 
- "Skjerming merknadstekst"
- "Midlertidig skjerming"

Kodeliste:

| kode | beskrivelse                                          |
|------|------------------------------------------------------|
| KID  | Skjerming klasseID                                   |
| TKL  | Skjerming tittel klasse                              |
| TM1  | Skjerming tittel mappe - unntatt første linje        |
| TMO  | Skjerming tittel mappe - utvalgte ord                |
| NPS  | Skjerming navn part i sak                            |
| TR1  | Skjerming tittel registrering - unntatt første linje |
| TRO  | Skjerming tittel registrering - utvalgte ord         |
| NA   | Skjerming navn avsender                              |
| NM   | Skjerming navn mottaker                              |
| TD   | Skjerming tittel dokumentbeskrivelse                 |
| MT   | Skjerming merknadstekst                              |
| M    | Midlertidig skjerming                                |

#### Kommentarer
Skjerming av klasseID (arkivnøkkel, arkivkode) er f.eks. aktuelt når identifikasjonen er et fødselsnummer. Dersom utvalgte ord fra tittel skjermes, er metadataelementet M025 offentligTittel obligatorisk. Skjerming av navn på part i sak angis for saksmappe, skjerming av navn på avsender og mottaker angis for journalpost, skjerming av merknader angis for saksmappe og journalpost. Ved midlertidig skjerming skal alle metadata ovenfor skjermes, må bare brukes inntil skjermingsbehovet er vurdert.

---
### `skjermingDokument` 
###### M503
#### Definisjon
Angivelse av at hele dokumentet eller deler av det må skjermes.

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved valg fra liste eller annen funksjonalitet, kan også registreres automatisk

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser

Obligatoriske verdier:
- "Skjerming av hele dokumentet"
- "Skjerming av deler av dokumentet"

Kodeliste:

| kode | beskrivelse                      |
|------|----------------------------------|
| H    | Skjerming av hele dokumentet     |
| D    | Skjerming av deler av dokumentet |


#### Kommentarer
Dersom deler av dokumentet skal skjermes, må dokumentet også finnes i en variant. Her må all informasjon som skal skjermes, være "sladdet".

---
### `skjermingsvarighet`
###### M504
#### Definisjon
Antall år skjermingen skal opprettholdes.

#### Arkivenhet
_arkivdel_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk knyttet til valg av tilgangskode, kan registreres manuelt.

#### Arv

#### Betingelser

#### Kommentarer
Tidspunktet for når skjermingsvarigheten starter å løpe, vil vanligvis være når journalposten ble registrert, men det skal være mulig med andre regler.

---
### `skjermingOpphoererDato`
###### M505
#### Definisjon
Datoen skjermingen skal oppheves.

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Datoen beregnes automatisk på grunnlag av _M504 skjermingsvarighet_

#### Arv

#### Betingelser

#### Kommentarer

---
### `grad` - M506
#### Definisjon
Angivelse av at dokumentene er gradert i henhold til sikkerhetsloven eller beskyttelsesinstruksen.

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres manuelt ved valg fra liste, kan også registres automatisk

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Strengt hemmelig (sikkerhetsgrad)" 
- "Hemmelig (sikkerhetsgrad)"
- "Konfidensielt (sikkerhetsgrad)" 
- "Begrenset (sikkerhetsgrad)" 
- "Fortrolig (beskyttelsesgrad)" 
- "Strengt fortrolig (beskyttelsesgrad)"

 Disse verdiene har et hierarkisk forhold seg i mellom

Kodeliste:

| kode | beskrivelse                          |
|------|--------------------------------------|
| SH   | Strengt hemmelig (sikkerhetsgrad)    |
| H    | Hemmelig (sikkerhetsgrad)            |
| K    | Konfidensielt (sikkerhetsgrad)       |
| B    | Begrenset (sikkerhetsgrad)           |
| F    | Fortrolig (beskyttelsesgrad)         |
| SF   | Strengt fortrolig (beskyttelsesgrad) |

#### Kommentarer
Dokumenter gradert "Strengt hemmelig", "Hemmelig", "Konfidensielt" og "Strengt fortrolig" skal føres i en egen journal som i sin helhet er unntatt fra innsyn.

---
### `elektroniskSignaturSikkerhetsnivaa`
###### M507
#### Definisjon
Angivelse av hvilket sikkerhetsnivå som ble brukt ved forsendelse og mottak av elektroniske dokumenter

#### Arkivenhet
_journalpost_, _dokumentbeskrivelse_, _dokumentobjekt_

#### Kilde
Registreres automatisk knyttet til funksjonalitet for elektronisk signatur

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Aktuelle verdier:
- Symmetrisk kryptert
- Sendt med PKI/virksomhetssertifikat
- Sendt med PKI/"person standard"-sertifikat
- Sendt med PKI/"person høy"-sertifikat

Kodeliste:

| kode | beskrivelse                                |
|------|--------------------------------------------|
| SK   | Symmetrisk kryptert                        |
| V    | Sendt med PKI/virksomhetssertifikat        |
| PS   | Sendt med PKI/"person standard"-sertifikat |
| PH   | Sendt med PKI/"person høy"-sertifikat      |

#### Kommentarer

---
### `elektroniskSignaturVerifisert`
###### M508
#### Definisjon
Angivelse av om et dokument er mottatt med elektronisk signatur, og om signaturen er verifisert.

#### Arkivenhet
_journalpost_, _dokumentbeskrivelse_, _dokumentobjekt_

#### Kilde
Registreres automatisk knyttet til funksjonalitet for elektronisk signatur

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Signatur påført, ikke verifisert"
- "Signatur påført og verifisert"

Kodeliste:

| kode | beskrivelse                      |
|------|----------------------------------|
| I    | Signatur påført, ikke verifisert |
| V    | Signatur påført og verifisert    |

#### Kommentarer
Dersom signaturen er verifisert, skal det logges hvem som verifiserte den og når det skjedde

---
### `brukerNavn`
###### M580
#### Definisjon
Navn på bruker av en Noark 5-løsning

#### Arkivenhet
Brukeradministrasjon inngår ikke i arkivstrukturen

#### Kilde
Registreres manuelt av administrator

#### Arv

#### Betingelser

#### Kommentarer
Navn på bruker vil registreres mange steder i arkivstrukturen, f.eks. som saksansvarlig eller saksbehandler, og ved forskjellige typer logging.

---
### `brukerRolle` - M581
#### Definisjon
Rollen til en bruker av en Noark 5-løsning.

#### Arkivenhet
Brukeradministrasjon inngår ikke i arkivstrukturen

#### Kilde
Registreres manuelt av administrator

#### Arv

#### Betingelser
Ingen obligatoriske verdier. Aktuelle verdier kan være:
- "Arkivansvarlig" 
- "Arkivpersonale" 
- "Leder" 
- "Saksbehandler"

#### Kommentarer

---
### `brukerstatus`
###### M582
#### Definisjon
Status til en bruker av en Noark 5-løsning.

#### Arkivenhet
Brukeradministrasjon inngår ikke i arkivstrukturen

#### Kilde
Registreres manuelt av administrator

#### Arv

#### Betingelser
Ingen obligatoriske verdier. Aktuelle verdier kan være:
- "Ansatt"
- "Sluttet"

#### Kommentarer

---
### `administrativEnhetNavn`
###### M583
#### Definisjon
Navn på administrativ enhet

#### Arkivenhet
Administrasjonsstrukturen inngår ikke i arkivstrukturen

#### Kilde
Registreres manuelt av administrator

#### Arv

#### Betingelser

#### Kommentarer
Navn på administrativ enhet vil registreres flere steder i arkivstrukturen, f.eks. sammen med saksansvarlig eller saksbehandler på saksmappe eller journalpost.

---
### `administrativEnhetsstatus`
###### M584
#### Definisjon
Status til den administrative enheten

#### Arkivenhet
Administrasjonsstrukturen inngår ikke i arkivstrukturen

#### Kilde
Registreres manuelt av administrator

#### Arv

#### Betingelser
Ingen obligatoriske verdier. Aktuelle verdier kan være:
- "Aktiv enhet" 
- "Passiv enhet"

#### Kommentarer

---
### `referanseOverordnetEnhet`
###### M585
#### Definisjon
Referanse til enhet som er direkte overordnet denne enheten

#### Arkivenhet
Administrasjonsstrukturen inngår ikke i arkivstrukturen

#### Kilde
Registreres manuelt av administrator

#### Arv

#### Betingelser

#### Kommentarer

---
### `opprettetDato`
###### M600
#### Definisjon
Referanse til enhet som er direkte overordnet denne enheten

#### Arkivenhet
_arkiv_, _arkivdel_, _klassifikasjonssystem_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_, _dokumentobjekt_ også _presedens_

#### Kilde
Registreres automatisk av systemet ved opprettelse av enheten

#### Arv

#### Betingelser
Skal ikke kunne endres

#### Kommentarer

---
### `opprettetAv`
###### M601
#### Definisjon
Navn på person som opprettet/registrerte arkivenheten

#### Arkivenhet
_arkiv_, _arkivdel_, _klassifikasjonssystem_, _klasse_, _mappe_, _registrering_, _dokumentbeskrivelse_, _dokumentobjekt_

#### Kilde
Registreres automatisk av systemet ved opprettelse av enheten

#### Arv

#### Betingelser
Skal ikke kunne endres

#### Kommentarer

---
### `avsluttetDato`
###### M602
#### Definisjon
Dato og klokkeslett når arkivenheten ble avsluttet/lukket

#### Arkivenhet
_arkiv_, _arkivdel_, _klassifikasjonssystem_, _klasse_ og _mappe_

#### Kilde
Registreres automatisk av systemet når enheten avsluttes

#### Arv

#### Betingelser
Skal ikke kunne endres. Obligatorisk dersom arkivdelen er avsluttet.

#### Kommentarer

---
### `avsluttetAv`
###### M603
#### Definisjon
Navn på person som avsluttet/lukket arkivenheten

#### Arkivenhet
_arkiv_, _arkivdel_, _klassifikasjonssystem_, _klasse_ og _mappe_

#### Kilde
Registreres automatisk av systemet når enheten avsluttes

#### Arv

#### Betingelser
Skal ikke kunne endres. Obligatorisk dersom arkivdelen er avsluttet.

#### Kommentarer

---
### `arkivertDato`
###### M604
#### Definisjon
Dato og klokkeslett når alle dokumentene som er tilknyttet registreringen ble arkivert

#### Arkivenhet
_registrering_

#### Kilde
Registreres automatisk ved utførelse av en funksjon som markerer at dokumentene er arkivert. For journalposter kan dette knyttes til endring av journalstatus.

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer
Arkivering innebærer at dokumentene blir "frosset", dvs. sperret for all videre redigering/endring

---
### `arkivertAv`
###### M605
#### Definisjon
Navn på person som arkiverte dokumentet og frøs det for all videre redigering

#### Arkivenhet
_registrering_

#### Kilde
Registreres automatisk ved utførelse av en funksjon som markerer at dokumentene er arkivert. For journalposter kan dette knyttes til endring av journalstatus.

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `antallJournalposter`
###### M609
#### Definisjon
Antall journalposter i rapporten

#### Arkivenhet
Egne filer med journalutskrift for løpende og offentlig journal: loependeJournal.xml og offentligJournal.xml.

#### Kilde
Registreres automatisk ved produksjon av avleveringsuttrekk

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `merknadsdato`
###### M611
#### Definisjon
Dato og klokkeslett når merknaden ble registrert

#### Arkivenhet
_mappe_, _basisregistrering_ og _dokumentbeskrivelse_

#### Kilde
Registreres automatisk av systemet

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `merknadRegistrertAv`
###### M612
#### Definisjon
Navn på person som har registrert merknaden

#### Arkivenhet
_mappe_, _basisregistrering_ og _dokumentbeskrivelse_

#### Kilde
Registreres automatisk av systemet

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `slettetDato`
###### M613
#### Definisjon
Dato og klokkeslett når et dokument ble slettet

#### Arkivenhet
_arkivdel_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk når en tidligere versjon eller en variant av et dokument slettes.

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer
Informasjon om sletting av dokumenter i produksjonsformat skal ikke avleveres. Sletting må ikke blandes sammen med _kassasjon_.

---
### `slettetAv`
###### M614
#### Definisjon
Navn på person som har utført en kontrollert kassasjon av dokumenter, eller sletting av versjoner, formater og varianter.

#### Arkivenhet
_arkivdel_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk når et dokument blir slettet

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer
Sletting må ikke blandes sammen med _kassasjon_.

---
### `konvertertDato`
###### M615
#### Definisjon
Dato og klokkeslett for når et dokument ble konvertert fra et format til et annet

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk ved konvertering

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `konvertertAv`
###### M616
#### Definisjon
Person eller system som har foretatt konverteringen

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk ved konvertering

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `avskrivningsdato`
###### M617
#### Definisjon
Dato et dokument ble avskrevet

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk nå avskrivning foretas

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `avskrevetAv`
###### M618
#### Definisjon
Navn på person som har foretatt avskrivning

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk nå avskrivning foretas

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `avskrivningsmaate`
###### M619
#### Definisjon
Måten en journalpost har blitt avskrevet på

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk nå avskrivning foretas

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Besvart med brev" 
- "Besvart med e-post"
- "Besvart på telefon" 
- "Tatt til etterretning"
- "Tatt til orientering"

Kodeliste:

| kode | beskrivelse          |
|------|----------------------|
| BU   | Besvart med brev     |
| BE   | Besvart med e-post   |
| TLF  | Besvart på telefon   |
| TE   | Tatt til etteretning |
| TO   | Tatt til orientering |


#### Kommentarer

---
### `tilknyttetDato`
###### M620
#### Definisjon
Datoen et dokument ble knyttet til en registrering

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Registreres automatisk nå tilknytning foretas

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `tilknyttetAv`
###### M621
#### Definisjon
Navn på person som knyttet et dokument til en registrering

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Registreres automatisk nå tilknytning foretas

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `verifisertDato`
###### M622
#### Definisjon
Dato en elektronisk signatur ble verifisert

#### Arkivenhet
_journalpost_, _dokumentbeskrivelse_, _dokumentobjekt_

#### Kilde
Registreres automatisk når verifisering utføres

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `verifisertAv`
###### M623
#### Definisjon
Navn på person som har verifisert en elektronisk signatur

#### Arkivenhet
_journalpost_, _dokumentbeskrivelse_, _dokumentobjekt_

#### Kilde
Registreres automatisk når verifisering utføres

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `graderingsDato`
###### M624
#### Definisjon
Dato og klokkeslett når et dokument ble gradert

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk ved gradering

#### Arv

#### Betingelser

#### Kommentarer

---
### `gradertAv`
###### M625
#### Definisjon
Navn på person som foretok graderingen

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk ved gradering

#### Arv

#### Betingelser

#### Kommentarer

---
### `nedgraderingsdato`
###### M626
#### Definisjon
Dato og klokkeslett når et dokument ble nedgradert

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk ved nedgradering

#### Arv

#### Betingelser

#### Kommentarer

---
### `nedgradertAv`
###### M627
#### Definisjon
Navn på person som foretok nedgraderingen

#### Arkivenhet
_mappe_, _registrering_, _dokumentbeskrivelse_

#### Kilde
Registreres automatisk ved nedgradering

#### Arv

#### Betingelser

#### Kommentarer

---
### `presedensGodkjentDato`
###### M628
#### Definisjon
Dato og klokkeslett for når presedensen er godkjent

#### Arkivenhet
_saksmappe_, _journalpost_

#### Kilde
Registreres automatisk dersom det finnes funksjonalitet for å godkjenne presedenser

#### Arv

#### Betingelser

#### Kommentarer

---
### `presedensGodkjentAv`
###### M629
#### Definisjon
Navn på person som har godkjent presedensen

#### Arkivenhet
_saksmappe_, _journalpost_

#### Kilde
Registreres automatisk dersom det finnes funksjonalitet for å godkjenne presedenser

#### Arv

#### Betingelser

#### Kommentarer

---
### `kassertDato`
###### M630
#### Definisjon
Dato og klokkeslett når kassasjonen ble utført

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Registreres automatisk når kassasjon utføres

#### Arv

#### Betingelser
Skal ikke kunne endres

#### Kommentarer

---
### `kassertAv`
###### M631
#### Definisjon
Navn på person som har utført kassasjonen

#### Arkivenhet
_dokumentbeskrivelse_

#### Kilde
Registreres automatisk når kassasjon utføres

#### Arv

#### Betingelser
Skal ikke kunne endres

#### Kommentarer

---
### `flytTil`
###### M660
#### Definisjon
Person som har mottatt for godkjennelse et dokument som har vært sendt på flyt

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk av funksjonalitet knyttet til arbeidsflyt

#### Arv

#### Betingelser
Obligatorisk dersom dokumentet har blitt sendt på flyt. Skal ikke kunne endres

#### Kommentarer

---
### `flytMottattDato`
###### M661
#### Definisjon
Dato og klokkeslett et dokument på flyt ble mottatt

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk av funksjonalitet knyttet til arbeidsflyt

#### Arv

#### Betingelser
Obligatorisk dersom dokumentet har blitt sendt på flyt. Skal ikke kunne endres

#### Kommentarer

---
### `flytSendtDato`
###### M662
#### Definisjon
Dato og klokkeslett et dokument på flyt ble sendt videre

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk av funksjonalitet knyttet til arbeidsflyt

#### Arv

#### Betingelser
Obligatorisk dersom dokumentet har blitt sendt på flyt. Skal ikke kunne endres

#### Kommentarer

---
### `flytStatus`
###### M663
#### Definisjon
Godkjennelse/ikke godkjennelse av dokumentet som er sendt på flyt

#### Arkivenhet
_journalpost_

#### Kilde
Registreres automatisk av funksjonalitet knyttet til arbeidsflyt

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Anbefalte verdier:
- "Godkjent"
- "Ikke godkjent"
- "Sendt tilbake til saksbehandler med kommentarer"

Kodeliste:

| kode | beskrivelse                                     |
|------|-------------------------------------------------|
| G    | Godkjent                                        |
| I    | Ikke godkjent                                   |
| S    | Sendt tilbake til saksbehandler med kommentarer |

#### Kommentarer

---
### `flytMerknad`
###### M664
#### Definisjon
Merknad eller kommentar til et dokument som er sendt på flyt

#### Arkivenhet
_journalpost_

#### Kilde
Registreres manuelt

#### Arv

#### Betingelser

#### Kommentarer

---
### `flytFra`
###### M665
#### Definisjon
Person som har sendt et dokument på flyt

#### Arkivenhet
_journalpost_

#### Kilde
Obligatorisk dersom dokumentet har blitt sendt på flyt. Skal ikke kunne endres.

#### Arv

#### Betingelser

#### Kommentarer

---
### `referanseArkivenhet`
###### M680
#### Definisjon
Referanse til arkivenheten (systemID) som inneholder metadata-elementet som ble endret

#### Arkivenhet
Filen _endringslogg.xml_

#### Kilde
Registreres automatisk ved endring av metadata

#### Arv

#### Betingelser

#### Kommentarer

---
### `referanseMetadata`
###### M681
#### Definisjon
Navnet på metadataelementet som ble endret

#### Arkivenhet
Filen _endringslogg.xml_

#### Kilde
Registreres automatisk ved endring av metadata

#### Arv

#### Betingelser

#### Kommentarer

---
### `endretDato`
###### M682
#### Definisjon
Dato og klokkeslett når et metadataelement ble endret

#### Arkivenhet
Filen _endringslogg.xml_

#### Kilde
Registreres automatisk ved endring av metadata

#### Arv

#### Betingelser

#### Kommentarer

---
### `endretAv`
###### M683
#### Definisjon
Dato og klokkeslett når et metadataelement ble endret

#### Arkivenhet
Filen _endringslogg.xml_

#### Kilde
Registreres automatisk ved endring av metadata

#### Arv

#### Betingelser

#### Kommentarer

---
### `tidligereVerdi`
###### M684
#### Definisjon
Innholdet i metadataelementet før det ble endret

#### Arkivenhet
Filen _endringslogg.xml_

#### Kilde
Registreres automatisk ved endring av metadata

#### Arv

#### Betingelser

#### Kommentarer

---
### `nyVerdi`
###### M685
#### Definisjon
Det nye innholdet i metadataelementet

#### Arkivenhet
Filen _endringslogg.xml_

#### Kilde
Registreres automatisk ved endring av metadata

#### Arv

#### Betingelser

#### Kommentarer

---
### `variantformat`
###### M700
#### Definisjon
Angivelse av hvilken variant et dokument forekommer i

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk når dokumentet arkiveres

#### Arv
[_kode_](#kode---fiks-arkiv-001)

#### Betingelser
Obligatoriske verdier:
- "Produksjonsformat"
- "Arkivformat"
- "Dokument hvor deler av innholdet er skjermet"

Kan ikke endres

Kodeliste:

| kode | beskrivelse                                  |
|------|----------------------------------------------|
| P    | Produksjonsformat                            |
| A    | Arkivformat                                  |
| O    | Dokument hvor deler av innholdet er skjermet |
| S    | Digitalt signert dokument                    |


#### Kommentarer

---
### `format`
###### M701
#### Definisjon
Dokumentets format

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk når dokumentet arkiveres

#### Arv
[_kode_](#kode---fiks-arkiv-001)


#### Betingelser
Kan ikke endres

Kodeliste:

| kode      | beskrivelse              |
|-----------|--------------------------|
| RA-TEKST  | Ren tekst                |
| RA-TIFF6  | TIFF versjon 6           |
| RA-PDF    | PDF/A - ISO 19005-1:2005 |
| RA-XML    | XML                      |
| RA-JPEG   | JPEG                     |
| RA-MPEG-2 | MPEG-2                   |
| RA-MP3    | MP3                      |

#### Kommentarer

---
### `formatDetaljer`
###### M702
#### Definisjon
Nærmere spesifikasjon av dokuments format, f.eks. informasjon om komprimering

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk når dokumentet arkiveres

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer

---
### `sjekksum` - M705
#### Definisjon
En verdi som beregnes ut fra innholdet i dokumentet, og som dermed gir
integritetssikring til dokumentets innhold

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Påføres automatisk i forbindelse med eksport for avlevering

#### Arv

#### Betingelser
Kan ikke endres. Sjekksummen skal være heksadesimal uten noen formatteringstegn.

#### Kommentarer

---
### `sjekksumAlgoritme`
###### M706
#### Definisjon
Algoritmen som er brukt for å beregne sjekksummen

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Påføres automatisk i forbindelse med eksport for avlevering

#### Arv

#### Betingelser
Kan ikke endres. Algoritmen som skal brukes inntil videre er SHA256.

#### Kommentarer

---
### `filstoerrelse`
###### M707
#### Definisjon
Størrelsen på fila i antall bytes oppgitt med desimaltall

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Påføres automatisk i forbindelse med eksport for avlevering

#### Arv

#### Betingelser
Kan ikke endres.

#### Kommentarer

---
### `virksomhetsspesifikkeMetadata`
###### M711
#### Definisjon
Et overordnet metadataelement som kan inneholde egendefinerte metadata. Disse metadataene må da være spesifisert i et eller flere XML-skjema.

#### Arkivenhet
_mappe (med sakspart)_, _basisregistrering_

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer

---
### `konvertertFraFormat`
###### M712
#### Definisjon
Formatet dokumentet hadde før det ble konvertert

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk ved konvertering

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer
Dette vil vanligvis være produksjonsformatet, men kan også være et annet arkivformat. Faste verdier bestemmes senere.

---
### `konvertertTilFormat`
###### M713
#### Definisjon
Formatet dokumentet fikk etter konvertering

#### Arkivenhet
_dokumentobjekt_

#### Kilde
Registreres automatisk ved konvertering

#### Arv

#### Betingelser
Kan ikke endres

#### Kommentarer
Faste verdier bestemmes senere

---
### `konverteringsverktoey`
###### M714
#### Definisjon
Navn på det IT-verktøyet som ble brukt til å foreta konverteringen

#### Arkivenhet
_dokumentobjekt_

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer

---
### `konverteringskommentar`
###### M715
#### Definisjon
Kommentarer til konverteringen

#### Arkivenhet
_dokumentobjekt_

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer

---

## GI Arkiv 2.0 felter
Følgende felter kommer fra GI Arkiv 2.0 og mangler foreløpig utfyllende dokumentasjon.

---
### `fagsystem`
###### M016
#### Definisjon
Unikt navn på klientsystemet som kaller tjenesten. Fagsystem benyttes som del av eksternnoekkel for entydig identifisering av mapper og registreringer, for logging m.m. Sammen med regel brukes fagsystem for å angi standardverdier for tjenester som lager nye mapper, registreringer m.m. Fagsystem kan også (men anbefales ikke) benyttes for tilgangskontroll.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `noekkel`
###### M017
#### Definisjon
Fagsystemets entydige nøkkel til objektet. Fagsystemet kan angi sin nøkkel på objekter i arkivet og hente de ut igjen via denne nøkkelen. Feltet brukes sammen med Fagsystem for å angi en entydig nøkkel i arkivsystemet.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `referanseTilDokumentbeskrivelse`
###### M225
#### Definisjon
Referanse til en _dokumentbeskrivelse_.  Inneholder _systemID_ som i dag er eneste identifikator for en _dokumentbeskrivelse_  

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `referanseTilKlassifikasjon`
###### M226
#### Definisjon
Referanse til en _klassifikasjon_. Inneholder _klassifikasjonssystemID_ og _klasseID_ som til sammen er identifikatorene for en _klassifikasjon_
Brukes for å identifisere en klassifikasjon ved oppdatering.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `referanseTilJournalpost`
###### M227
#### Definisjon
Refererer til eller identifiserer en _journalpost_. Inneholder _systemID_, _registreringsID_, _journalnummer_, _saksJournalpostnummer_ og _referanseEksternNoekkel_ som hver for seg er tilgjengelige identifikatorer for en _journalpost_ 

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---

### `kommunenummer`
###### M314
#### Definisjon
Nummer til kommuner i Norge.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser
Det presiseres at kommunenummer alltid skal ha 4 sifre, dvs. eventuelt med ledende null. Kommunenummer benyttes for kopling mot en rekke andre registre som også benytter 4 sifre.

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0


---

### `gardsnummer`
###### M315

#### Definisjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `bruksnummer`
###### M316

#### Definisjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer

---

### `festenummer`
###### M317

#### Definisjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `seksjonsnummer`
###### M318

#### Definisjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0


---

### `bygningsnummer`
###### M319

#### Definisjon
Bygningsnummeret er et unikt nummer for alle bygninger i Norge og tildeles av Kartverket.

#### Arkivenhet

#### Kilde
Tildeles av Kartverket.

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `endringsloepenummer`
###### M320

#### Definisjon
Løpende versjonsnummer for et bygningsnummer.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `fylkesnummer`
###### M321

#### Definisjon
Fylkesnummeret er et tosifret nummer som angir et fylke i Norge.

#### Arkivenhet

#### Kilde
Numrene tildeles av Kartverket og gjenbrukes ikke.

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `landkode`
###### M322

#### Definisjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `planidentifikasjon`
###### M323

#### Definisjon
Identifikasjonen til en plan (f.eks. reguleringsplan). Sammen med kommunenummer, fylkesnummer eller landkoden gir planidentifikasjonen en plan en unik ID i Norge.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `x`
###### M324

#### Definisjon
X er som en del av kombinasjonen av x, y og z-koordinatene til et geografisk punkt gitt _koordinatsystem_.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `y`
###### M325

#### Definisjon
Y er som en del av kombinasjonen av x, y og z-koordinatene til et geografisk punkt gitt _koordinatsystem_.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `z`
###### M326

#### Definisjon
Z er som en del av kombinasjonen av x, y og z-koordinatene til et geografisk punkt gitt _koordinatsystem_.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `koordinatsystem`
###### M327

#### Definisjon
EPSG-beskrivelsen for et koordinatsystem

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Ref. https://register.geonorge.no/epsg-koder. Ref. GeoIntegrasjon Arkiv.

Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `forsendelsesmaate`
###### M413

#### Definisjon
Hvordan en korrespondanse er utført, f.eks. via SvarUt eller via fysisk brev

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Kodeliste er til dels fra Noark 4 som er foreldet. Forbedring kommer.

Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0


---

### `hendelsestype`
###### M4..

#### Definisjon
For logging

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `hendelsesdato`
###### M4..

#### Definisjon
For logging

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `personid`
###### M414

#### Definisjon
Unik id, f.eks. fødselsnummer til en person.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `organisasjonid`
###### M415

#### Definisjon
Unik id til en organisasjon, organisasjonsnummer fra enhetsregisteret.

#### Arkivenhet

#### Kilde
Enhetsregisteret

#### Arv

#### Betingelser

#### Kommentarer

---

### `utfortAv`
###### M4..

#### Definisjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0


---

### `erSkjermet`
###### M509

#### Definisjon
Boolean som sier om det er skjermet

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

### `erPersonnavn`
###### M586

#### Definisjon
Boolean som sier om brukernavn er et personnavn

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av GI Arkiv 2.0

---

## Fiks Arkiv felter
Følgende felter kommer fra arbeidet med Fiks Arkiv

---
### `kode`
###### M800
#### Definisjon
Kode er basen for felter som f.eks. dokumenttype som er av typen kode. Disse har da verdier fra kodelister.
Kode består av **kode** og **beskrivelse**.
Elementet **kode** er en kort identifkator mens **beskrivelse** kan være en lengre tekst som beskriver koden. F.eks. kode="R" og beskrivelse="Opprettet av saksbehandler"

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Elementet **kode** er den som er påkrevd og er typisk en forkortelse for hva den representerer. 

Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv


---
### `identifikatorer`
###### M801
#### Definisjon
Inneholder forskjellige identifikatorer som "navn", "identifikator" (kan være fra annet system som f.eks. AD), "epostadresse" og "initialer"

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `saksnummer`
###### M802
#### Definisjon
Saksnummer består av kombinasjonen saksaar og sakssekvensnummer som tilsammen blir et unikt saksnummer. 
Sikrer at saksnummer alltid er på denne formen. 

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `eksternNoekkel`
###### M803
#### Definisjon
EksternNoekkel er en nøkkel fra fagsystemet. Består av navn/id (fagsystem) for fagsystem og en nøkkel (noekkel) som er id fra fagsystemet.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `journalnummer`
###### M804
#### Definisjon
Journalnummer består av kombinasjonen journalaar og journalsekvensnummer som tilsammen blir et unikt journalnummer.
Sikrer at journalnummer alltid er på denne formen.

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `saksJournalpostnummer`
###### M805
#### Definisjon
SaksJournalpostnummer er en kombinasjon av saksnummer og journalpostnummer

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `klassifikasjonssystemID`
###### M806
#### Definisjon
Unik ID for et klassifikasjonssystem

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `korrespondansepartID`
###### M807
#### Definisjon
Unik ID for en korrespondansepart

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `merknadID`
###### M808
#### Definisjon
Unik ID for en merknad

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `punktID`
###### M809
#### Definisjon
Unik ID for et punkt

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `klassifikasjonID`
###### M810
#### Definisjon
Unik ID for en klassifikasjon

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv

---
### `kryssreferanseID`
###### M811
#### Definisjon
Unik ID for en kryssreferanse

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
Feltet ble opprettet i metadatakatalog som en del av Fiks Arkiv