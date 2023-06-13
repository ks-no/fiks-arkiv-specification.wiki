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
 
#### Opprett arkivmelding : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett](Melding_Opprett_arkivmelding)

#### Opprett arkivmelding kvittering : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.kvittering](Melding_Opprett_arkivmelding_kvittering)

#### Oppdater arkivmelding : [no.ks.fiks.arkiv.v1.arkivering.arkivmelding.oppdater](Melding_Oppdater_arkivmelding)

#### Opprett avskrivning : [no.ks.fiks.arkiv.v1.arkivering.avskrivning.opprett](Melding_Opprett_avskrivning)

#### Slett avskrivning : [no.ks.fiks.arkiv.v1.arkivering.avskrivning.slett](Melding_Slett_avskrivning)

#### Opprett dokumentobjekt : [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett](Melding_Opprett_dokumentobjekt)

#### Opprett dokumentobjekt kvittering : [no.ks.fiks.arkiv.v1.arkivering.dokumentobjekt.opprett.kvittering](Melding_Opprett_dokumentobjekt_kvittering)


### Innsyn

#### Søk : [no.ks.fiks.arkiv.v1.innsyn.sok](Melding_Sok)

#### Søk resultat utvidet : [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.utvidet](Melding_Sok_resultat_utvidet)

#### Søk resultat minimum : [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.minimum](Melding_Sok_resultat_minimum)

#### Søk resultat nøkler : [no.ks.fiks.arkiv.v1.innsyn.sok.resultat.noekler](Melding_Sok_resultat_noekler)

#### Hent mappe : [no.ks.fiks.arkiv.v1.innsyn.mappe.hent](Melding_Hent_mappe)

#### Hent mappe resultat : [no.ks.fiks.arkiv.v1.innsyn.mappe.hent.resultat](Melding_Hent_mappe_resultat)

#### Hent registrering : [no.ks.fiks.arkiv.v1.innsyn.registrering.hent](Melding_Hent_registrering)

#### Hent registrering resultat : [no.ks.fiks.arkiv.v1.innsyn.registrering.hent.resultat](Melding_Hent_registrering_resultat)

#### Hent dokumentfil : [no.ks.fiks.arkiv.v1.innsyn.dokumentfil.hent](Melding_Hent_dokumentfil)

### Feilmelding

#### Serverfeil : [no.ks.fiks.arkiv.v1.feilmelding.serverfeil](Melding_Feilmelding_serverfeil)

#### Ikkefunnet : [no.ks.fiks.arkiv.v1.feilmelding.ikkefunnet](Melding_Feilmelding_ikkefunnet)

#### Ugyldigforespørsel : [no.ks.fiks.arkiv.v1.feilmelding.ugyldigforespoersel](Melding_Feilmelding_ugyldigforespoersel)