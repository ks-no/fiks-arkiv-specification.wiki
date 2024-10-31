# Avskrivning opprett

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.xsd)

**Definisjon**

Brukes når man skal opprette en avskrivning.

**Diagram - objektene**

Generert PlantUML model fra xsd skjema `no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.xsd`

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/avskrivning/opprett.svg)

**Diagram - objektene med relasjoner**

Dette diagrammet viser en oversikt over objektene i meldingstypen med relasjoner. Diagrammet er delvis generert fra xsd skjema og lagt på relasjoner.

Relasjoner vises som -- linjer, mens "extension" fra et objekt til et annet vises som hele linjer.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/avskrivning/opprett-relations.svg)


[**Metadatakatalog**](Skjema-Metadatakatalog.md)

Skjema inkluderer og bruker objekter i  [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd).

Les mer og se diagram for metadatakatalog [her](Skjema-Metadatakatalog.md).



## Innhold

---
## nyAvskrivning
nyAvskrivning er topp-objektet for opprett avskrivning. Inneholder selve avskrivningen som skal opprettes og identifikator/referanse til hvor den skal opprettes.

**Arv:** Nei

### Felter:

### `avskrivning`
#### Definisjon
Inneholder objektet som er avskrivningen som skal opprettes. Se definisjonen for `avskrivning` lenger nede.

### `referanseTilJournalpost`
#### Definisjon
Er av datatypen `referanseTilJournalpost`.
Referer til journalposten som avskrivningen gjelder.

### `korrespondansepartID`
#### Definisjon
Er av datatypen `korrespondansepartID`. Id til korrespondansepart som har avskrevet.

---
## avskrivning
Avskrivningen 

**Arv:** Nei

### Felter:

### `avskrivningsdato`
#### Definisjon
Datoen avskrivningen ble foretatt.

### `avskrevetAv`
#### Definisjon
Den personen som har foretatt avskrivningen.

### `avskrivningsmaate`
#### Definisjon
Type avskrivning. Ref. kodeliste [no.ks.fiks.arkiv.v1.kodelister.avskrivningsmaate](https://github.com/ks-no/fiks-arkiv-specification/tree/main/Schema/V1/kodelister/no.ks.fiks.arkiv.v1.kodelister.avskrivningsmaate). Typiske koder er `BU` for Brev ut (besvart med utgående brev), `NN` for Nytt notat (besvart med nytt internt notat) og `TE`/`TO` (tatt til etterretning/orientering). `BU` og `NN` må angi referanse til en eller flere journalposter (se under). `TE` og `TO` har ingen referanse til andre journalposter.

### `referanseAvskrivesAvJournalpost`
#### Definisjon
Hvis journalposten angitt i `referanseTilJournalpost` blir avskrevet (besvart) av en annen journalpost, skal `referanseAvskrivesAvJournalpost` referere til den journalposten.

### `referanseAvskriverJournalpost`
#### Definisjon
Hvis journalposten angitt i `referanseTilJournalpost` avskriver (besvarer) en eller flere andre, skal `referanseAvskriverJournalpost` referere til disse journalpostene.
