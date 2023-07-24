# Metadatakatalog

**Meldingstype**

Er ikke en egen meldingstype. Importert og brukt i de fleste skjema for meldingstypene i denne protokollen.

**Skjema**

[metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd)

**Definisjon**

Inneholder datatyper brukt i de fleste meldingstypene og xsd-skjema for protokollen.
Kopiert fra Noark-5 Metadatakatalog og utvidet med flere datatyper.

## Innhold

Dokumentasjonen her inneholder både tekst og innhold hentet fra Noark-5 dokumentasjonen samt ny tekst og dokumentasjon for nye felter

## metadatakatalog

### Felter:

---
### `ID` - M001-a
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
### `systemID` - M001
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
### `klasseID` - M002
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
### `mappeID` - M003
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
### `registreringsID` - M004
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
### `versjonsnummer` - M005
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
### `arkivskaperID` - M006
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
### `dokumentnummer` - M007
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
### `moetenummer` - M008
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
### `sakspartID` - M010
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
### `saksaar` - M011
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
### `sakssekvensnummer` - M012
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
### `journalaar` - M013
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
### `journalsekvensnummer` - M014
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
### `journalpostnummer` - M015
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
### `tittel` - M020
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
### `beskrivelse` - M021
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
### `noekkelord` - M022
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
### `arkivskaperNavn` - M023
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
### `forfatter` - M024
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
### `offentligTittel` - M025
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
### `arkivstatus` - M050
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
### `arkivdelstatus` - M051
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
### `saksstatus` - M052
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
### `journalstatus` - M053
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
### `dokumentstatus` - M054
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
### `moeteregistreringsstatus` - M055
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
### `presedensstatus` - M056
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
### `journalposttype` - M082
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
### `dokumenttype` - M083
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
### `merknadstype` - M084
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
- "Merknad fra arkivansvarlig"

Kodeliste eksempel:

| kode         | beskrivelse                |
|--------------|----------------------------|
| MS           | Merknad fra saksbehandler  |
| ML           | Merknad fra leder          |
| MA           | Merknad fra arkivansvarlig |


#### Kommentarer
Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `moeteregistreringstype` - M085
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
### `klassifikasjonstype` - M086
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
### `moetesakstype` - M088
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

Kodeliste eksempel:

| kode | beskrivelse                  |
|------|------------------------------|
| PS   | Politisk sak                 |
| SD   | Delegert møtesak             |
| RS   | Referatsak                   |
| FO   | Forespørsel (interpellasjon) |


#### Kommentarer
Se gjerne kodelister fra GI-standarden [her](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/kodelister/gi-kodelister.png).
Noe avvik vil det være fra GI-standarden til Fiks-Arkiv standarden

---
### `slettingstype` - M089
#### Definisjon
Navn på hvilket objekt som er slettet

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
### `saksdato` - M100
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
### `journaldato` - M101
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
### `moetedato` - M102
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
### `dokumentetsDato` - M103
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
### `mottattDato` - M104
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
### `sendtDato` - M105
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
### `utlaantDato` - M106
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
### `arkivperiodeStartDato` - M107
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
### `arkivperiodeSluttDato` - M108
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
### `forfallsdato` - M109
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
### `offentlighetsvurdertDato` - M110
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
### `presedensDato` - M111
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
### `journalStartDato` - M112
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
### `journalSluttDato` - M113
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
### `referanseForloeper` - M202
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
### `referanseArvtaker` - M203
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
### `referanseArkivdel` - M208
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
### `referanseSekundaerKlassifikasjon` - M209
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
### `referanseTilMappe` - M210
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
### `referanseTilRegistrering` - M212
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
### `referanseAvskrivesAvJournalpost` - M215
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
### `referanseDokumentfil` - M218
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
### `referanseTilKlasse` - M219
#### Definisjon
Referanse til en annen klasse

#### Arkivenhet
_klasse_

#### Kilde
Registreres vanligvis manuelt når klassifikasjonssystemet opprettes

#### Arv
Nei

#### Betingelser

#### Kommentarer
Kryssreferansen kan gå til en eller flere klasser innenfor samme klassifikasjonssystem, og til en eller flere klasser i andre klassifika- sjonssystem. Kan brukes for å knytte sammen beslektede klasser som ikke kan utledes fra det hierarkiske klassifikasjonssystemet.

---
### `referanseForrigeMoete` - M221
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
### `referanseNesteMoete` - M222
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
### `referanseTilMoeteregistrering` - M223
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
### `referanseFraMoeteregistrering` - M224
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
### `dokumentmedium` - M300
#### Definisjon
Angivelse av om arkivenheten inneholder fysiske dokumenter, elektroniske dokumenter eller en blanding av fysiske og elektroniske dokumenter

#### Arkivenhet
_arkiv_, _arkivdel_, _mappe_, _basisregistrering_, _dokumentbeskrivelse_

#### Kilde
Arves fra overordnet nivå, kan overstyres manuelt

#### Arv
Nei

#### Betingelser
Obligatoriske verdier:
- "Fysisk arkiv"
- "Elektronisk arkiv"
- "Blandet fysisk og elektronisk arkiv"

#### Kommentarer
Obligatorisk ved blanding av fysisk og elektronisk arkiv. Er hele arkivet enten fysisk eller elektronisk, er det tilstrekkelig med verdi på arkivnivå. Er en hel arkivdel enten fysisk eller elektronisk, er det tilstrekkelig å angi det på arkivdelnivå. Dersom underordnede arkivdeler inneholder både fysiske og elektroniske dokumenter, må informasjon om dette arves nedover i hierarkiet. Se også kommentar til M208 referanseArkivdel.

---
### `dokumentmedium` - M300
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

| kode | beskrivelse                          |
|------|--------------------------------------|
| F    | Fysisk medium                        |
| E    | Elektronisk arkiv                    |
| B    | Blandet fysisk og elektronisk arkiv" |

#### Kommentarer
Obligatorisk ved blanding av fysisk og elektronisk arkiv. Er hele arkivet enten fysisk eller elektronisk, er det tilstrekkelig med verdi på arkivnivå. Er en hel arkivdel enten fysisk eller elektronisk, er det tilstrekkelig å angi det på arkivdelnivå. Dersom underordnede arkivdeler inneholder både fysiske og elektroniske dokumenter, må informasjon om dette arves nedover i hierarkiet. Se også kommentar til M208 _referanseArkivdel_.

---
### `oppbevaringssted` - M301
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
### `partNavn` - M302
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
### `partRolle` - M303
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
### `antallVedlegg` - M304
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
### `administrativEnhet` - M305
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
### `saksansvarlig` - M306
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
### `saksbehandler` - M307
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
### `journalenhet` - M308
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
### `kode` - FIKS-ARKIV-001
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

---
### `identifikatorer` - FIKS-ARKIV-002
#### Definisjon
Inneholder forskjellige identifikatorer som "navn", "identifikator" (kan være fra annet system som f.eks. AD), "epostadresse" og "initialer"

#### Arkivenhet

#### Kilde

#### Arv

#### Betingelser

#### Kommentarer
