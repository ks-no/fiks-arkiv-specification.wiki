# Avskrivning opprett

_Dokumentasjonen er under arbeid_

**Meldingstype**

`no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett`

Meldinger sendt med den meldingstypen skal være i henhold til dette skjema

**Skjema**

[no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.xsd)

**Definisjon**

Brukes når man skal opprette en avksrivning.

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
Er av datatypen `korrespondansepartID`. Id til korrespondansepart.

---
## avskrivning
Avskrivningen 

**Arv:** Nei

### Felter:

### `avskrivningsdato`
#### Definisjon

### `avskrevetAv`
#### Definisjon

### `avskrivningsmaate`
#### Definisjon

### `referanseAvskrivesAvJournalpost`
#### Definisjon
Hvis en journalposten som avskrives blir besvart av en annen, skal referanseAvskrivesAvJournalpost referere til den journalposten.


### `referanseAvskriverJournalpost`
#### Definisjon
Hvis journalpost som avskrives besvarer en annen, skal referanseAvskriverJournalpost referere til den journalposten.
