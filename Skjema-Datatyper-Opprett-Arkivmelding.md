# Arkivmelding opprett

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd)

**Definisjon**

Brukes for arkivering når man skal opprette mappe, saksmappe, journalpost, dokument osv i et arkiv.
Den er basert på [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden) sin arkivmelding med tilpasninger og tillegg.
Oppdatering eller endring på et arkivert objekt gjøres ved egen meldingstype.

## Innhold

Dokumentasjonen her er gruppert på objekter (complexType) i arkivmeldingen som f.eks. arkivmelding, mappe, saksmappe, journalpost, osv.
Under hvert objekt (complexType) listes **Felter** under objektet. 
For utvidet informasjon om objekter/felter kan man se dokumentasjon for [Noark 5-standarden](https://www.arkivverket.no/forvaltning-og-utvikling/noark-standarden/noark-5/noark5-standarden) hos Arkivverket.

---
## arkivmelding 
arkivmelding er topp-objektet for arkivmelding meldingstypen og inneholder det som skal registreres av mapper og registreringer.

**Arv:** Nei

### Felter:

### `system`
#### Definisjon
Identifiserer avsender system. Vil kunne styre hvilke standardverdier som skal kunne settes sammen med feltet `regel`.

### `regel`
#### Definisjon
Hvis det er lagt til en verdi i feltet regel vil det bestemme hvilket regelsett som skal benyttes for å sette standardverdier. Feltet `system` bestemmer hvilke regelset som er tilgjengelig i arkivsystemet.
Regel er referanse til regelsettet med standardverdier ref gammelt skjemamottak.

### `tidspunkt`
#### Definisjon
Tidspunkt for opprettelsen av arkivmeldingen hos avsender system.

### `antallFiler`
#### Definisjon
Totalt antall filer som følger med i arkivmeldingen.
Dette feltet skal vise totalt antall vedlagte filer, ikke inklusiv arkivmelding.xml. 
Sender man bare en arkivmelding.xml uten hoveddoument eller vedlegg skal `antallFiler` være 0. 

### `mappe`
#### Definisjon
Liste med `mappe` objekter og typer som arver fra `mappe`. Kan inneholde 0 til mange. Se mer om `mappe` lenger nede.

### `registrering`
#### Definisjon
Liste med `registrering` objekter og typer som arver fra `registrering`. Kan inneholde 0 til mange. Se mer om `registrering` lenger nede.

---

## mappe

#### Definisjon
En mappe kan inneholde andre mapper eller registreringer.

**Arv:** Nei

### Felter: 

### `systemID`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `mappeID`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `referanseForelderMappe`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `tittel`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `offentligTittel`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `beskrivelse`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `noekkelord`
#### Definisjon
Liste med `noekkelord`. Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `dokumentmedium`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `oppbevaringssted`
#### Definisjon
Liste med `oppbevaringssted`. Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `opprettetDato`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `opprettetAv`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `avsluttetDato`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `avsluttetAv`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `arkivdel`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `virksomhetsspesifikkeMetadata`
#### Definisjon
Definert som xs:anyType og er ikke bundet til noen datatype. Åpent for virksomhet å sette metadata om mappe.

### `part`
#### Definisjon
Liste med parter. Se mer om datatypen [`part` her]() 

### `kryssreferanse`
#### Definisjon
Liste med kryssreferanser. Se mer om datatypen [`kryssreferanse` her]()

### `merknad`
#### Definisjon
Liste med merknader. Se mer om datatypen [`merknad` her]()

### `skjerming`
#### Definisjon
Se mer om datatypen [`skjerming` her]()

### `gradering`
#### Definisjon
Se mer om datatypen [`gradering` her]()

### `klassifikasjon`
#### Definisjon
Se mer om datatypen [`klassifikasjon` her]()

### `referanseEksternNoekkel`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `mappe`
#### Definisjon
Liste med mapper under denne mappen.

### `registrering`
#### Definisjon
Liste med registreringer under denne mappen.

### `mappetype`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

---
## saksmappe

#### Definisjon

Saksmappe er en spesialisering av mappe og arver dermed felter fra forelder typen `mappe`.
Saksmappe tilsvarer en ”sak” i Noark-4. Saksmappen skal inneholde metadata fra Mappe
i tillegg til egne metadata. En saksmappe er bakoverkompatibel med en sak i Noark-4, men har
en del nye metadata. For sakarkiver er det obligatorisk å bruke en saksmappe.

**Arv:** `mappe`

### Felter:

### `saksaar`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#saksaar)

### `sakssekvensnummer`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#sakssekvensnummer)

### `saksdato`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#saksdato)

### `administrativEnhet`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#administrativenhet)

### `saksansvarlig`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#saksansvarlig)

### `journalenhet`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#journalenhet)

### `saksstatus`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#saksstatus)

### `utlaantDato`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#utlaantdato)

### `presedens`
#### Definisjon
Liste med presedens. Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#presedens)

### `matrikkelnummer`
#### Definisjon
Liste med matrikkelnummer. Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog#matrikkelnummer)

--- 

## registrering
Her er feltene for objektet registrering. 

**Arv:** Nei

*felter kommer*

---

## journalpost
Her er feltene for objektet journalpost. Se også forelder typen `registrering` for arvet felter.

**Arv:** `registrering`

*felter kommer*

---

## korrespondansepart
Her er feltene for objektet korrespondansepart.

**Arv:** Nei

### Felter

### `korrespondansepartID`
#### Definisjon
Identifikator for korrespondansepart.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Datatyper-Metadatakatalog)

### `erBehandlingsansvarlig`
#### Definisjon
Definerer om korrespondansepart er behandlingsansvarlig. Valgfritt felt hvor default verdi skal være **false**.

#### Betingelser
Default verdi skal være **false**.

*Flere felter kommer*


