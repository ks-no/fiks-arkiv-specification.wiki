# Meldingstyper

Hver meldingstype som har innhold har et tilhørende skjema, med samme navn, som følger med i denne versjonen av protokollen.
Mottat-melding f.eks. har ikke noe skjema da den ikke har noe innhold.

## Kart over meldingstypene

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML og viser hvilke meldingstyper som eksisterer i protokollen og hvordan meldingstypene henger sammen.

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Schema/V1/meldingstyper/meldingstyper.svg)

## Meldingstypene som har tilhørende skjema

Oversikt over skjema og hvilke felles xsd-skjema med felles datatyper som er inkludert hvor:
![skjema-oversikt](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)

Her er lenker til mer informasjon med generert UML for meldingstypene som har payload og dermed tilhørende xsd skjema i protokollen

### Arkivering
 
#### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett](no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett)

#### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering](no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering)

#### [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater](no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater)

#### [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett](no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett)

#### [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett](no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett)

#### [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett](no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett)

#### [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering](no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering)


### Innsyn

#### [no.ks.fiks.arkiv.v1.innsyn.sok](no.ks.fiks.arkiv.v1.innsyn.sok)

#### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet](no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet)

#### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum](no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum)

#### [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler](no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler)

#### [no.ks.fiks.arkiv.v1.innsyn.mappe.hent](no.ks.fiks.arkiv.v1.innsyn.mappe.hent)

#### [no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat](no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat)

#### [no.ks.fiks.arkiv.v1.innsyn.registrering.hent](no.ks.fiks.arkiv.v1.innsyn.registrering.hent)

#### [no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat](no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat)

#### [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent](no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent)

### Feilmelding

#### [no.ks.fiks.arkiv.v1.feilmelding.serverfeil](no.ks.fiks.arkiv.v1.feilmelding.serverfeil)

#### [no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet](no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet)

#### [no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel](no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel)