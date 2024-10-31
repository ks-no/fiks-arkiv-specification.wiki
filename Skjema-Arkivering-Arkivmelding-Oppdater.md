# Arkivmelding oppdater

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.xsd)

**Definisjon**

Denne meldingstypen brukes når man skal oppdatere `mappe`, `saksmappe`, `journalpost`, `registrering` eller `dokumentbeskrivelser` i et arkiv.
Det er også mulig å oppdatere underobjekter som `kryssreferanse`, `punkt` og `part` med egne oppdateringsobjekter. 

**Annen dokumentasjon**

Se gjerne også oppslag på datatyper og objekter arvet fra Noark hos Arkivverket [her](http://arkivverket.metakat.no/) eller forklaringer for ["ord og begreper"](https://www.arkivverket.no/forvaltning-og-utvikling/ord-og-begreper).

**Diagram - objektene**

Dette diagrammet viser en oversikt over objektene i meldingstypen og er generert til PlantUML fra xsd skjema.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/oppdater.svg)

**Diagram - objektene med releasjoner**

Dette diagrammet viser en oversikt over objektene i meldingstypen med relasjoner. Diagrammet er delvis generert fra xsd skjema og lagt på relasjoner.

Relasjoner vises som -- linjer, mens "extension" fra et objekt til et annet vises som hele linjer.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/oppdater-relations.svg)

[**Metadatakatalog**](Skjema-Metadatakatalog.md)

Skjema inkluderer og bruker objekter i  [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd).

Les mer og se diagram for metadatakatalog [her](Skjema-Metadatakatalog.md).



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
Liste med dokumentbeskrivelser som skal oppdateres, som typen 'dokumentbeskrivelseOppdatering'. Se mer om 'dokumentbeskrivelseOppdatering' lenger nede i denne dokumentasjonen.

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
Se mer om objektet `punktOppdateringer` lenger nede.

---
## `dokumentbeskrivelseOppdatering`

Det er kun mulig å oppdatere en eksisterende `dokumentbeskrivelse` via denne tjenesten. 
Det er ikke mulig å slette eller legge til nye da en journalpost med alle dokumentbeskrivelser og dokumentobjekter skal være ferdig før den arkiveres. 
Man kan legge til et dokumentobjekt via `no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett` meldingstypen, f.eks. for å legge til en offentlig variant av et dokument, 
men ikke et dokument som ikke var med i den opprinnelige journalposten.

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
Ny `skjerming` for dokumentbeskrivelsen. Datatypen er definert i arkivmelding og
detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivering-Arkivmelding-Opprett)

### `gradering`
#### Definisjon
Ny `gradering` for dokumentbeskrivelsen. Datatypen er definert i arkivmelding og
detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivering-Arkivmelding-Opprett)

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

_Datatypen punkt  er under oppdatering og endringer vil komme_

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
## `partSlett`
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
VSM skal være strukturerte data slik at de kan benyttes senere, fortrinnsvis i XM.

### `merknadOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `merknadOppdateringer` som består av lister med merknader som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `merknadOppdateringer` på denne siden.
Detaljer om datatypen `merknad` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#merknad)

### `korrespondansepartOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `korrespondansepartOppdateringer` som består av lister med korrespondanseparter som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `korrespondansepartOppdateringer` på denne siden.
Detaljer om datatypen `korrespondansepart` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#korrespondansepart)

### `klassifikasjonOppdateringer`
#### Definisjon
Dette feltet er et objekt av typen `klassifikasjonOppdateringer` som består av lister med klassifikasjoner som skal eventuelt oppdateres, slettes eller legges til.
Se mer om objektet `klassifikasjonOppdateringer` på denne siden. Les gjerne mer om klassifikasjon her hos [arkivverket](https://www.arkivverket.no/for-arkiveiere/klassifikasjon/klassifikasjon-copy)

---
## `journalpostOppdatering`
Identifiserer journalpost som skal oppdateres samt hva som skal oppdateres, medregnet eventuelt lister med under objekter som skal oppdateres.
For eksempel lister med merknader, korrespondanseparter og klassifikasjoner som skal oppdateres under journalposten.

**Arv:** `registreringOppdatering`

### Felter:
Har ingen egne felter.

---
## `korrespondansepartOppdateringer`
Inneholder lister med korrespondanseparter som skal oppdateres, slettes eller legges til som nye korrespondanseparter.
Detaljer om datatypen `korrespondansepart` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#korrespondansepart)

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `korrespondansepartOppdatering` som identifiserer korrespondanseparten som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `korrespondansepartOppdatering` på denne siden.

### `slett`
#### Definisjon
Liste med objekter av typen `korrespondansepartSlett` som identifiserer parten som skal slettes.
Se mer om objektet `korrespondansepartSlett` på denne siden.

### `ny`
#### Definisjon
Liste med objekter av typen `korrespondansepart` som skal opprettes, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#korrespondansepart)

---
## `korrespondansepartOppdatering`
Identifiserer korrespondanseparten som skal oppdateres samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `korrespondansepartID`
#### Definisjon
Identifiserer hvilken `korrespondansepart` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#korrespondansepart)

### `korrespondanseparttype`
#### Definisjon
Oppdatering av `korrespondanseparttype`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#korrespondanseparttype)

### `korrespondansepartNavn`
#### Definisjon
Oppdatering av `korrespondansepartNavn`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#korrespondansepartnavn)

### `organisasjonid`
#### Definisjon
Oppdatering av `organisasjonid`.
Merk at `korrespondansepartOppdatering` kan enten inneholde `organisasjonid` eller `personid`, ikke begge deler.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#oranisasjonid)

### `personid`
#### Definisjon
Oppdatering av `personid`.
Merk at `korrespondansepartOppdatering` kan enten inneholde `organisasjonid` eller `personid`, ikke begge deler.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#personid)

### `postadresse`
#### Definisjon
Oppdatering av `postadresse`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#postadresse)

### `postnummer`
#### Definisjon
Oppdatering av `postnummer`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#postnummer)

### `poststed`
#### Definisjon
Oppdatering av `poststed`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#poststed)

### `land`
#### Definisjon
Oppdatering av `land`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#land)

### `epostadresse`
#### Definisjon
Oppdatering av `epostadresse`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#epostadresse)

### `telefonnummer`
#### Definisjon
Oppdatering av `telefonnummer`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#telefonnummer)

### `kontaktperson`
#### Definisjon
Oppdatering av `kontaktperson`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#kontaktperson)

### `administrativEnhet`
#### Definisjon
Oppdatering av `administrativEnhet`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#administrativenhet)

### `saksbehandler`
#### Definisjon
Oppdatering av `saksbehandler`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#saksbehandler)

### `erSkjermet`
#### Definisjon
Oppdatering av `erSkjermet`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#erskjermet)

### `erPersonnavn`
#### Definisjon
Oppdatering av `erPersonnavn`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#erpersonnavn)

### `forsendelsesmaate`
#### Definisjon
Oppdatering av `forsendelsesmaate`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#forsendelsesmaate)

### `deresReferanse`
#### Definisjon
Oppdatering av `deresReferanse`. Definert som en xs:string. 

---
## `korrespondansepartSlett`
Identifiserer parten som skal slettes.

**Arv:** Nei

### Felter:

### `korrespondansepartID`
#### Definisjon
Identifiserer hvilken `korrespondansepart` som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#korrespondansepartID)

---
## `merknadOppdateringer`
Inneholder lister med merknader som skal oppdateres, slettes eller legges til som nye merknader.
Detaljer om datatypen `merknad` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#merknad)

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `merknadOppdatering` som identifiserer merknaden som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `merknadOppdatering` på denne siden.

### `slett`
#### Definisjon
Liste med objekter av typen `merknadSlett` som identifiserer parten som skal slettes.
Se mer om objektet `merknadSlett` på denne siden.

### `ny`
#### Definisjon
Liste med objekter av typen `merknad` som skal opprettes, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#korrespondansepart)

---
## `merknadOppdatering`
Identifiserer merknaden som skal oppdateres samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `merknadID`
#### Definisjon
Identifiserer hvilken `merknad` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#merknadid)

### `merknadstekst`
#### Definisjon
Oppdatering av `merknadstekst`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#merknadstekst)

### `merknadstype`
#### Definisjon
Oppdatering av `merknadstype`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#merknadstype)

### `merknadsdato`
#### Definisjon
Oppdatering av `merknadsdato`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#merknadsdato)

### `merknadRegistrertAv`
#### Definisjon
Oppdatering av `merknadRegistrertAv`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#merknadregistrertav)

### `erSkjermet`
#### Definisjon
Oppdatering av `erSkjermet`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatkatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#erskjermet)

---
## `merknadSlett`
Identifiserer merknad som skal slettes.

**Arv:** Nei

### Felter:

### `merknadID`
#### Definisjon
Identifiserer hvilken `merknad` som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#merknadid)

---
## `klassifikasjonOppdateringer`

#### Definisjon
Inneholder lister med klassifikasjoner som skal oppdateres, slettes eller legges til som nye klassifikasjoner.
Detaljer om datatypen `klassifikasjon` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#klassifikasjon)

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `klassifikasjonOppdatering` som identifiserer klassifikasjon som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `klassifikasjonOppdatering` på denne siden.

### `slett`
#### Definisjon
Liste med objekter av typen `klassifikasjonSlett` som identifiserer klassifikasjonen som skal slettes.
Se mer om objektet `klassifikasjonSlett` på denne siden.

### `ny`
#### Definisjon
Liste med objekter av typen `klassifikasjon` som skal opprettes, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#klassifikasjon)

---
## `klassifikasjonOppdatering`
Identifiserer [`klassifikasjon`](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#klassifikasjon) som skal oppdateres samt hva som skal oppdateres. 

**Arv:** Nei

### Felter:

### `referanseTilKlassifikasjon`
#### Definisjon
Identifiserer hvilken `klassifikasjon` som skal oppdateres. Identifikator som består av både  `klassifikasjonssystemID` og `klasseID`.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#referanseTilKlassifikasjon)

### `tittel`
#### Definisjon
Oppdatere med ny tittel.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#tittel)

### `erSkjermet`
#### Definisjon
Oppdatere boolean som viser om denne er skjermet.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#erskjermet)


--
## `klassifikasjonSlett`
Identifiserer [`klassifikasjon`](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#klassifikasjon) som skal slettes.

**Arv:** Nei

### Felter:

### `klassifikasjonssystemID`
#### Definisjon
Identifiserer hvilken `klassifikasjon` som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#klassifikasjonssystemid)

---
## `matrikkelnummerOppdateringer`

#### Definisjon
Inneholder lister med matrikkelnummer som skal slettes eller legges til som nye.
Detaljer om datatypen `matrikkelnummer` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#matrikkelnummer)

**Arv:** Nei

### Felter:

### `slett`
#### Definisjon
Liste med objekter av typen `matrikkelnummerSlett` som identifiserer matrikkelnummer som skal slettes.
Se mer om objektet `matrikkelnummerSlett` på denne siden.

### `ny`
#### Definisjon
Liste med objekter av typen `matrikkelnummer` som skal opprettes, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#matrikkelnummer)

---
## `matrikkelnummerSlett`

#### Definisjon
Alle feltene er identifikatorer som til sammen er et matrikkelnummer og må dermed brukes for å kunne slette korrekt matrikkelnummer.

**Arv:** Nei

### Felter

### `kommunenummer`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#kommunenummer)

### `gardsnummer`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#gardsnummer)

### `bruksnummer`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#bruksnummer)

### `festenummer`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#festenummer)

### `seksjonsnummer`
#### Definisjon
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#seksjonsnummer)

---
## `byggidentOppdateringer`

#### Definisjon
Inneholder lister med byggidenter som skal oppdateres, slettes eller legges til.
Detaljer om datatypen `byggident` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#byggident)

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `byggidentOppdatering` som identifiserer byggident som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `byggidentOppdatering` på denne siden.

### `slett`
#### Definisjon
Liste med objekter av typen `byggidentSlett` som identifiserer byggident som skal slettes.
Se mer om objektet `byggidentSlett` på denne siden.

### `ny`
#### Definisjon
Liste med objekter av typen `byggident` som skal opprettes, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#byggident)

---
## `byggidentOppdatering`
Identifiserer [`byggident`](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#klassifikasjon) som skal oppdateres samt hva som skal oppdateres.

**Arv:** Nei

### Felter:

### `opprinneligBygningsnummer`
#### Definisjon
Identifiserer hvilken `byggident` som skal oppdateres med et `bygningsnummer` slik det er registrert i arkivet.
Detaljer om datatypen `bygningsnummer` er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#bygningsnummer)

### `bygningsnummer`
#### Definisjon
Det nye bygningsnummeret man ønsker å oppdatere til.
Detaljer om datatypen `bygningsnummer` er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#bygningsnummer)

### `endringsloepenummer`
#### Definisjon
Det nye endringsløpenummeret for denne byggident. Skal inkrementeres med 1 for hver endring. 
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#endringsloepenummer)

---
## `byggidentSlett`

**Arv:** Nei

### Felter

### `bygningsnummer`
#### Definisjon
Identifiserer hvilken byggident som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#bygningsnummer)

---
## `planidentOppdateringer`

#### Definisjon
Inneholder lister med planidenter som skal oppdateres, slettes eller legges til.
Detaljer om datatypen `planident` er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#planident)

**Arv:** Nei

### Felter:

### `oppdatering`
#### Definisjon
Liste med objekter av typen `planidentOppdatering` som identifiserer planident som skal oppdateres og hva som skal oppdateres.
Se mer om objektet `planidentOppdatering` på denne siden.

### `slett`
#### Definisjon
Liste med objekter av typen `planidentSlett` som identifiserer planident som skal slettes.
Se mer om objektet `planidentSlett` på denne siden.

### `ny`
#### Definisjon
Liste med objekter av typen `planident` som skal opprettes, definert i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`.
Detaljer om datatypen er definert i dokumentasjonen for [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#planident)

---
## `planidentOppdatering`
Identifiserer [`planident`](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Arkivmelding-Opprett#planident) som skal oppdateres samt hva som skal oppdateres.
Det er et valg mellom å oppdatere med nytt `kommunenummer`, `fylkesnummer` eller `landkode`.

**Arv:** Nei

### Felter:

### `planidentifikasjon`
#### Definisjon
Identifiserer hvilken `planident` som skal oppdateres.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#planidentifikasjon)

### `kommunenummer`
#### Definisjon
Oppdatere med nytt `kommunenummer`
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#kommunenummer)

### `fylkesnummer`
#### Definisjon
Oppdatere med nytt `fylkesnummer`
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#fylkesnummer)

### `landkode`
#### Definisjon
Oppdatere med nytt `fylkesnummer`
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#fylkesnummer)

---
## `planidentSlett`

**Arv:** Nei

### Felter

### `planidentifikasjon`
#### Definisjon
Identifiserer hvilken planident som skal slettes.
Detaljer om datatypen er definert i dokumentasjonen for [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/wiki/Skjema-Metadatakatalog#planidentifikasjon)
