# Arkivmelding oppdater

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.xsd)

**Definisjon**

Brukes når man skal oppdatere `mappe`, `saksmappe`, journalpost, eller dokumentbeskrivelser i et arkiv.
Det er også mulig å oppdatere underobjekter som `kryssreferanse`, `punkt` og `part` med egne oppdateringsobjekter. 

## Innhold

Dokumentasjonen her er gruppert på objekter (complexType) i arkivmeldingen som f.eks. arkivmelding, mappe, saksmappe, journalpost, osv.
Under hvert objekt (complexType) listes **Felter** under objektet.

---
## arkivmeldingOppdatering
ArkivmeldingOppdatering er topp-objektet for arkivmelding oppdatering meldingstypen og inneholder det som skal oppdateres.

**Arv:** Nei

### Felter:

### `mappeOppdateringer`
#### Definisjon
Liste med mapper som skal oppdateres, som typen 'mappeOppdatering'. Se mer om 'mappeOppdatering' lenger nede i denne dokumentasjonen.

### `registreringOppdateringer`
#### Definisjon
Liste med registreringer som skal oppdateres, som typen 'registreringOppdatering'. Se mer om 'registreringOppdatering' lenger nede i denne dokumentasjonen.


### `dokumentbeskrivelseOppdateringer`
#### Definisjon
Liste med dokumentbeskrivelser som skal oppdateres, som typen 'dokumentbeksrivelseOppdatering'. Se mer om 'dokumentbeskrivelseOppdatering' lenger nede i denne dokumentasjonen.

---

## `mappeOppdatering`
Dette er referansen til mappen som skal oppdateres, samt hva som skal oppdateres i mappen.
Mappen blir identifisert ved `referanseTilMappe`.

**Arv:** Nei

### Felter:

### `referanseTilMappe`
#### Definisjon
Identifiserer hvilken `mappe` som skal oppdateres. Består av forskjellige type identifikatorer for en `mappe`.
 Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilMappe)


### `referanseEksternNoekkel`
#### Definisjon
Ny `referanseEkstenNoekkel` for mappen. Dette feltet kan også være en av identifikatorene i `referanseTilMappe`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseEksternNoekkel)


### `tittel`
#### Definisjon
Ny `tittel` for mappen. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#tittel)

### `skjerming`
#### Definisjon
Ny `skjerming` for mappen. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#skjerming)

### `gradering`
#### Definisjon
Ny `gradering` for mappen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#gradering)

### `offentligTittel`
#### Definisjon
Ny `offentligTittel` for mappen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#offentligTittel)

### `beskrivelse`
#### Definisjon
Ny `beskrivelse` for mappen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#offentligTittel)

### `virksomhetsspesifikkeMetadata`
#### Definisjon
Oppdatering av `virksomhetsspesifikkeMetadata` for parten.
Virksomhetsspesifikke metadata (VSM) benyttes for å arkivere data som det ikke er Noark-felt for.
Det anbefales å legge fagspesifikke data i felt for VSM, f.eks. data som spesifiserer saksbehandlingen eller søknadsdata som ikke arkiveres som dokumenter.
VSM skal være strukturerte data slik at de kan benyttes senere, fortrinnsvis i XML.

### `partOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `partOppdateringer` som består av lister med parter som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `partOppdateringer` lenger nede.

### `kryssreferanseOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `kryssreferanseOppdateringer` som består av lister med kryssreferanser som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `kryssreferanseOppdateringer` lenger nede.

### `merknadOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `merknadOppdateringer` som består av lister med merknader som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `merknadOppdateringer` lenger nede.

### `klassifikasjonOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `klassifikasjonOppdateringer` som består av lister med klassifikasjoner som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `klassifikasjonOppdateringer` lenger nede.

---

## `saksmappeOppdatering`
Dette er referansen til saksmappen som skal oppdateres, samt hva som skal oppdateres i saksmappen.
Mappen blir identifisert ved `referanseTilMappe`, arvet fra `mappe`.

**Arv:** Arver fra `mappe`

### Felter:

### `administrativEnhet`
#### Definisjon
Ny `administrativEnhet` for saksmappen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#administrativEnhet)

### `saksansvarlig`
#### Definisjon
Ny `saksansvarlig` for mappen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#saksansvarlig)

### `saksstatus`
#### Definisjon
Ny `saksstatus` for mappen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#saksstatus)

### `matrikkelnummerOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `matrikkelnummerOppdateringer` som består av lister med matrikkelnummer som skal eventuelt slettes eller legges til. Man kan ikke oppdatere, bare slette og legge til.
Se mer om objektet `matrikkelnummerOppdateringer` lenger nede.

### `byggidentOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `byggidentOppdateringer` som består av lister med byggident som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `byggidentOppdateringer` lenger nede.

### `planidentOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `planidentOppdateringer` som består av lister med planident som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `planidentOppdateringer` lenger nede.

### `punktOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `punktOppdateringer` som består av lister med punkter som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `klassifikasjonOppdateringer` lenger nede.

---
## `dokumentbeskrivelseOppdatering`
Dette er referansen til dokumentbeskrivelsen som skal oppdateres via `systemID`, samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `systemID`
#### Definisjon
Identifiserer hvilken `dokumentbeskrivelse` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#systemid)

### `tittel`
#### Definisjon
Ny `tittel` for dokumentbeskrivelsen. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#tittel)

### `beskrivelse`
#### Definisjon
Ny `beskrivelse` for dokumentbeskrivelsen. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#beskrivelse)

### `skjerming`
#### Definisjon
Ny `skjerming` for dokumentbeskrivelsen. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#skjerming)

### `gradering`
#### Definisjon
Ny `gradering` for dokumentbeskrivelsen. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#gradering)

---
## `kryssreferanseOppdateringer`
Inneholder lister med kryssreferanser som skal oppdateres, slettes eller legges til som nye kryssreferanser.

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `kryssreferanseOppdatering` som identifiserer kryssreferansen som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `kryssreferanseOppdatering` lenger nede.

### `slett`
#### Definisjon
Liste med objekter av typen `kryssreferanseSlett` som identifiserer kryssreferansen som skal slettes.
Se mer om objektet `kryssreferanseSlett` lenger nede.

### `ny`
#### Definisjon
Liste med objekter av typen `kryssreferanse`, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#kryssreferanse)


---
## `kryssreferanseOppdatering`
Identifiserer kryssreferansen som skal oppdateres samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `kryssreferanseID`
#### Definisjon
Identifiserer hvilken `kryssreferanse` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#kryssreferanseID)

### `referanseTilKlasse`
#### Definisjon
Oppdatering av `referanseTilKlasse` for kryssreferanse.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilKlasse)


### `referanseTilMappe`
#### Definisjon
Oppdatering av `referanseTilMappe` for kryssreferanse.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilMappe)


### `referanseTilRegistrering`
#### Definisjon
Oppdatering av `referanseTilRegistrering` for kryssreferanse.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilRegistrering)


### `referanseTilDokumentbeskrivelse`
#### Definisjon
Oppdatering av `referanseTilDokumentbeskrivelse` for kryssreferanse.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilDokumentbeskrivelse)


---
## `kryssreferanseSlett`
Identifiserer kryssreferansen som skal slettes.

**Arv:** Nei

### Felter:

### `kryssreferanseID`
#### Definisjon
Identifiserer hvilken `kryssreferanse` som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#kryssreferanseID)

---
## `punktOppdateringer`
Inneholder lister med punkter som skal oppdateres, slettes eller legges til som nye punkter.

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `punktOppdatering` som identifiserer punktet som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `punktOppdatering` lenger nede.

### `slett`
#### Definisjon
Liste med objekter av typen `punktSlett` som identifiserer punktet som skal slettes.
Se mer om objektet `punktSlett` lenger nede.

### `ny`
#### Definisjon
Liste med objekter av typen `punkt`, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#punkt)

---
## `punktOppdatering`
Identifiserer punktet som skal oppdateres samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `punktID`
#### Definisjon
Identifiserer hvilket `punkt` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#punktID)

### `koordinatsystem`
#### Definisjon
Oppdatering av `koordinatsystem` for punktet.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#koordinatsystem)

### `x`
#### Definisjon
Oppdatering av `x` for punktet.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#x)

### `y`
#### Definisjon
Oppdatering av `y` for punktet.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#y)

### `z`
#### Definisjon
Oppdatering av `z` for punktet.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#z)

---
## `punktSlett`
Identifiserer punktet som skal slettes.

**Arv:** Nei

### Felter:

### `punktID`
#### Definisjon
Identifiserer hvilket `punkt` som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#punktID)


---
## `partOppdateringer`
Inneholder lister med parter som skal oppdateres, slettes eller legges til som nye punkter.

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `partOppdatering` som identifiserer parten som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `partOppdatering` lenger nede.

### `slett`
#### Definisjon
Liste med objekter av typen `partSlett` som identifiserer parten som skal slettes.
Se mer om objektet `partSlett` lenger nede.

### `ny`
#### Definisjon
Liste med objekter av typen `part`, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#part)


---
## `partOppdatering`
Identifiserer parten som skal oppdateres samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `partID`
#### Definisjon
Identifiserer hvilken `part` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#partID)

### `partNavn`
#### Definisjon
Oppdatering av `partNavn` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#partNavn)

### `partRolle`
#### Definisjon
Oppdatering av `partRolle` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#partRolle)

### `organisasjonid`
#### Definisjon
Oppdatering av `organisasjonid` for parten. 
Merk at `partOppdatering` kan enten inneholde `organisasjonid` eller `personid`, ikke begge deler. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#oranisasjonid)

### `personid`
#### Definisjon
Oppdatering av `personid` for parten.
Merk at `partOppdatering` kan enten inneholde `organisasjonid` eller `personid`, ikke begge deler.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#personid)

### `postadresse`
#### Definisjon
Oppdatering av `postadresse` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#postadresse)

### `postnummer`
#### Definisjon
Oppdatering av `postnummer` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#postnummer)

### `poststed`
#### Definisjon
Oppdatering av `poststed` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#poststed)

### `land`
#### Definisjon
Oppdatering av `land` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#land)

### `epostadresse`
#### Definisjon
Oppdatering av `epostadresse` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#epostadresse)

### `telefonnummer`
#### Definisjon
Oppdatering av `telefonnummer` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#telefonnummer)

### `kontaktperson`
#### Definisjon
Oppdatering av `kontaktperson` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#kontaktperson)

### `virksomhetsspesifikkeMetadata`
#### Definisjon
Oppdatering av `virksomhetsspesifikkeMetadata` for parten.
Virksomhetsspesifikke metadata (VSM) benyttes for å arkivere data som det ikke er Noark-felt for. 
Det anbefales å legge fagspesifikke data i felt for VSM, f.eks. data som spesifiserer saksbehandlingen eller søknadsdata som ikke arkiveres som dokumenter. 
VSM skal være strukturerte data slik at de kan benyttes senere, fortrinnsvis i XML.

### `erSkjermet`
#### Definisjon
Oppdatering av `erSkjermet` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#erskjermet)

### `erPersonnavn`
#### Definisjon
Oppdatering av `erPersonnavn` for parten.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#erpersonnavn)

---
## `partlett`
Identifiserer parten som skal slettes.

**Arv:** Nei

### Felter:

### `partID`
#### Definisjon
Identifiserer hvilken `part` som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#partID)

---
## `registreringOppdatering`
Identifiserer registrering som skal oppdateres samt hva som skal oppdateres, medregnet eventuelt lister med under objekter som skal oppdateres.
For eksempel lister med merknader, korrespondanseparter og klassifikasjoner som skal oppdateres under registreringen. 

**Arv:** Nei

### Felter:

### `referanseTilRegistrering`
#### Definisjon
Identifiserer hvilken `registrering` som skal oppdateres. Består av forskjellige type identifikatorer for en `registrering`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilRegistrering)

### `referanseEksternNoekkel`
#### Definisjon
Ny `referanseEkstenNoekkel` for registreringen. Dette feltet kan også være en av identifikatorene i `referanseTilRegistrering`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseEksternNoekkel)

### `partOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `partOppdateringer` som består av lister med parter som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `partOppdateringer` på denne siden.

### `skjerming`
#### Definisjon
Oppdatering av `skjerming` for registreringen. 
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#skjerming)

### `gradering`
#### Definisjon
Oppdatering av `gradering` for registreringen.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#gradering)

### `tittel`
#### Definisjon
Oppdatering av `tittel` for registreringen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#tittel)

### `offentligTittel`
#### Definisjon
Oppdatering av `offentligTittel` for registreringen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#offentligtittel)

### `beskrivelse`
#### Definisjon
Oppdatering av `beskrivelse` for registreringen.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#beskrivelse)

### `virksomhetsspesifikkeMetadata`
#### Definisjon
Oppdatering av `virksomhetsspesifikkeMetadata` for parten.
Virksomhetsspesifikke metadata (VSM) benyttes for å arkivere data som det ikke er Noark-felt for.
Det anbefales å legge fagspesifikke data i felt for VSM, f.eks. data som spesifiserer saksbehandlingen eller søknadsdata som ikke arkiveres som dokumenter.
VSM skal være.

### `merknadOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `merknadOppdateringer` som består av lister med merknader som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `merknadOppdateringer` på denne siden.

### `korrespondansepartOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `korrespondansepartOppdateringer` som består av lister med korrespondanseparter som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `korrespondansepartOppdateringer` på denne siden.

### `klassifikasjonOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `klassifikasjonOppdateringer` som består av lister med klassifikasjoner som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `klassifikasjonOppdateringer` på denne siden. Les gjerne mer om klassifikasjon her hos [arkivverket](https://www.arkivverket.no/for-arkiveiere/klassifikasjon/klassifikasjon-copy)
