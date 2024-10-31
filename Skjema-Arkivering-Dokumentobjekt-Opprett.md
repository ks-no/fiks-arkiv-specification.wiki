# Dokumentobjekt opprett

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.xsd)

**Definisjon**

Denne meldinstypen brukes når man skal opprette et dokumentobjekt på en eksisterende `journalpost`.
Man kan her legge til et dokumentobjekt f.eks. for å legge til en offentlig variant av et dokument, en arkiv versjon osv,
men ikke noe som ikke var med i den opprinnelige journalposten.
Dette er fordi en `journalpost` skal være ferdig før man arkiverer og dermed også alle dokumenter.

Meldingen vil da også inneholde "vedlegg" som er filen Dokumentobjektet refererer til.

**Diagram - objektene**

Generert PlantUML model fra xsd skjema `no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.xsd`

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/dokumentobjekt/opprett.svg)

**Diagram - objektene med relasjoner**

Dette diagrammet viser en oversikt over objektene i meldingstypen med relasjoner. Diagrammet er delvis generert fra xsd skjema og lagt på relasjoner.

Relasjoner vises som -- linjer, mens "extension" fra et objekt til et annet vises som hele linjer.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/dokumentobjekt/opprett-relations.svg)


[**Arkivmelding**](Skjema-Arkivering-Arkivmelding-Opprett.md)

Skjema inkluderer og bruker objektet `dokumentobjekt` i  [no.ks.fiks.arkiv.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd).

Les mer og se diagram for opprett arkivmelding [her](Skjema-Arkivering-Arkivmelding-Opprett.md).


[**Metadatakatalog**](Skjema-Metadatakatalog.md)

Skjema inkluderer og bruker objekter i  [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd).

Les mer og se diagram for metadatakatalog [her](Skjema-Metadatakatalog.md).


## Innhold


_Dokumentasjon under arbeid. Innhold kommer_