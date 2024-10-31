# Arkivmelding opprett kvittering - skjema og objekter

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd)

**Definisjon**

Dette er en kvittering som sendes som svar på en opprett arkivmelding, `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett`. 
Kvitteringen inneholder da eventuelt id'er på det som er opprettet. 

**Diagram - objektene**

Generert PlantUML model fra xsd skjema `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering.xsd`

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/opprett/kvittering.svg)

**Diagram - objektene med relasjoner**

Dette diagrammet viser en oversikt over objektene i meldingstypen med relasjoner. Diagrammet er delvis generert fra xsd skjema og lagt på relasjoner.

Relasjoner vises som -- linjer, mens "extension" fra et objekt til et annet vises som hele linjer.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/opprett/kvittering-relations.svg)


[**Metadatakatalog**](Skjema-Metadatakatalog.md)

Skjema inkluderer og bruker objekter i  [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd).

Les mer og se diagram for metadatakatalog [her](Skjema-Metadatakatalog.md).


## Innhold

Dokumentasjonen her er gruppert på objekter (complexType) i kvitteringen som f.eks. arkivmelding, mappe, saksmappe, journalpost, osv.
Under hvert objekt (complexType) listes **Felter** under objektet.

---
## arkivmeldingKvittering 
arkivmeldingKvittering er topp-objektet 

**Arv:** Nei

### Felter:

### `mappeKvittering`
#### Definisjon
Liste med kvitteringer for mapper, hvis det var mappe(r) som ble arkivert i opprett arkivmelding  

### `registreringKvitteringer`
#### Definisjon
Liste med kvitteringer for registreringer, hvis det var registrering(er) som ble arkivert i opprett arkivmelding  
