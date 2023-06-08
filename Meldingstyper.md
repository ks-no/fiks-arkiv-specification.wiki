# Meldingstyper

Hver meldingstype som har innhold har et tilhørende skjema, med samme navn, som følger med i denne versjonen av protokollen.
Mottat-melding f.eks. har ikke noe skjema da den ikke har noe innhold.

## Kart over meldingstypene

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Schema/V1/meldingstyper/meldingstyper.svg)

## Meldingstypene som har tilhørende skjema

Oversikt over skjema og hvilke felles skjema som er inkludert hvor:
![skjema-oversikt](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)

Her er lenker til mer informasjon for meldingstypene som har payload og dermed tilhørende xsd skjema i protokollen

### Arkivering
 
#### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett](no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett)

#### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering](no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering)

#### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater.xsd)

#### [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett.xsd)

#### [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett.xsd)

#### [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.xsd)

#### [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering.xsd)


### Innsyn

#### [no.ks.fiks.arkiv.v1.innsyn.sok](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.mappe.hent](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.mappe.hent.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.registrering.hent](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.registrering.hent.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat.xsd)

#### [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent.xsd)

### Feilmelding

#### [no.ks.fiks.arkiv.v1.feilmelding.serverfeil](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.feilmelding.serverfeil.xsd)

#### [no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet.xsd)

#### [no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel.xsd)