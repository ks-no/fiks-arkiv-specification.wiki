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
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for alle skjema](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/xsd-schemas-overview.svg)

Her er lenker til mer informasjon med generert UML for meldingstypene som har payload og dermed tilhørende xsd skjema i protokollen

### Arkivering
 
#### Opprett arkivmelding : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett](Melding:-Opprett-arkivmelding)

#### Opprett akrivmelding kvittering : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering](Melding:-Opprett-arkivmelding-kvittering)

#### Oppdater arkivmelding : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater](Melding:-Oppdater-arkivmelding)

#### Opprett avskrivning : [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett](Melding:-Opprett-avskrivning)

#### Slett avskrivning : [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett](Melding:-Slett-avskrivning)

#### Opprett dokumentobjekt : [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett](Melding:-Opprett-dokumentobjekt)

#### Opprett dokumentobjekt kvittering : [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering](Melding:-Opprett-dokumentobjekt-kvittering)


### Innsyn

#### Søk : [no.ks.fiks.arkiv.v1.innsyn.sok](Melding:-Sok)

#### Søk resultat utvidet : [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet](Melding:-Sok-resultat-utvidet)

#### Søk resultat minimum : [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum](Melding:-Sok-resultat-minimum)

#### Søk resultat nøkler : [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler](Melding:-Sok-resultat-noekler)

#### Hent mappe : [no.ks.fiks.arkiv.v1.innsyn.mappe.hent](Melding:-Hent-mappe)

#### Hent mappe resultat : [no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat](Melding:-Hent-mappe-resultat)

#### Hent registrering : [no.ks.fiks.arkiv.v1.innsyn.registrering.hent](Melding:-Hent-registrering)

#### Hent registrering resultat : [no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat](Melding:-Hent-registrering-resultat)

#### Hent dokumentfil : [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent](Melding:-Hent-dokumentfil)

### Feilmelding

#### Serverfeil : [no.ks.fiks.arkiv.v1.feilmelding.serverfeil](Melding:-Feilmelding-serverfeil)

#### Ikkefunnet : [no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet](Melding:-Feilmelding-ikkefunnet)

#### Ugyldigforespørsel : [no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel](Melding:-Feilmelding-ugyldigforespoersel)