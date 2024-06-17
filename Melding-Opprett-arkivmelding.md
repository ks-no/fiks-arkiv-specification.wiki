# Opprett arkivmelding
Meldingstype: `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett`

## Formål 
Opprette objekter i arkivet som mappe, saksmappe, journalpost, dokumentobjekt m/ dokumentfil (vedlegg) osv. 

## Skjema

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd)

### Datatyper i skjema

Dokumentasjon for datatypene som brukes i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd` og det inkluderte skjemaet `metadatakatalog.xsd` finnes på følgende sider:

#### [Opprett Arkivmelding - no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](Skjema-Datatyper-Opprett-Arkivmelding)

#### [Metadatakatalog - metadatakatalog.xsd](Skjema-Datatyper-Metadatakatalog)


## Model

Her vises en generert PlantUML datamodel fra xsd skjema `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/opprett.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for arkivmelding-opprett](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/opprett.svg)


Under vises en generert PlantUML model fra xsd felles skjema [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd) som er inkludert og brukes i `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd` for datatyper.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/metadatakatalog.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for metadatakatalog](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/metadatakatalog.svg)

## Meldingsflyt

Her er noen sekvensdiagram som viser meldingsflyten for `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett` og tilhørende meldingstyper for mottatt-melding, kvittering-melding og feilmeldinger.

Vær obs på at i tillegg til disse meldingstypene beskrevet her kan man også motta standard feilmeldinger fra Fiks-Protokoll, f.eks. hvis mottaker av melding har forsøkt å hente melding flere ganger og feilet, eller glemt å 'acke' meldingen.

### Arkivering

Sending av arkivmelding fra fagsystem til arkivsystem som blir arkivert uten problemer og arkivsystem svarer med mottatt- og kvitteringsmelding.

![arkivmelding-opprett-ok](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett/arkivmelding-opprett-ok.svg)

### Arkivering feiler - ugyldig forespørsel

Sending av arkivmelding fra fagsystem til arkivsystem som inneholder feil og fører til en ugyldig forespørsel feilmelding.

![arkivmelding-feilmelding-ugyldigforespoersel](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett/arkivmelding-opprett-feilmelding-ugyldigforespoersel.svg)

### Arkivering feiler - serverfeil

Sending av arkivmelding fra fagsystem til arkivsystem hvor det oppstår en feil i arkivsystem og fører til at arkivsystem sender en serverfeil feilmelding (eksempel 1).
Men det er ikke sikkert at alle feil hos mottakende system klarer kontrollert å bli fanget opp slik at det da sendes en serverfeil melding tilbake. Det kan like godt være at fagsystem stort sett bare ikke får svar og eventuelt til slutt får en feilmelding fra Fiks Protokoll om at melding har blitt forsøkt hentet 3 ganger og feilet. Se eksempel nr 2

#### Eksempel 1 - kontrollert serverfeil feilmelding
![arkivmelding-feilmelding-serverfeil](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett/arkivmelding-opprett-feilmelding-serverfeil.svg)

#### Eksempel 2 - feil ved henting av melding

Viser her et eksempel på generelt grunnlag for hvilken som helst meldingstype som mottaker ikke klarer å hente og 'acke'

![arkivmelding-feilmelding-serverfeil](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/scenarioer/fiksprotokoll-serverfeil.svg)