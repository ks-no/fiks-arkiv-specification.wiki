# Opprett arkivmelding
Meldingstype: `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett`

## Formål 
Opprette objekter i arkivet som mappe, saksmappe, journalpost, dokumentobjekt osv. 

## Skjema

[no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd)

### Datatyper i skjema

Dokumentasjon for datatypene som brukes i skjemaet `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd` og det inkluderte skjemaet `metadatakatalog.xsd` finnes på følgende sider:

#### [Opprett Arkivmelding](Skjema-datatyper:-Opprett-arkivmelding)

#### [Metadatakatalog](Skjema-datatyper:-Metadatakatalog)


## Model

Her vises en generert PlantUML datamodel fra xsd skjema `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd`

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/opprett.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for arkivmelding-opprett](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/arkivering/arkivmelding/opprett.svg)


Under vises en generert PlantUML model fra xsd felles skjema [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd) som er inkludert og brukes i `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett.xsd` for datatyper.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/metadatakatalog.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for metadatakatalog](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/metadatakatalog.svg)

## Meldingsflyt

Her er noen sekvensdiagram som viser meldingsflyten for `no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett` og tilhørende meldingstyper for mottatt-melding, kvittering-melding og feilmeldinger.

Vær obs på at i tillegg til disse meldingstypene beskrevet her kan man også motta meldinger fra Fiks-Protokoll, f.eks. hvis mottaker av melding har forsøkt å hente melding flere ganger og feilet, eller glemt å 'acke' meldingen.

### Arkivering
![arkivmelding-opprett-ok](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett/arkivmelding-opprett-ok.svg)

### Arkivering feiler - ugyldig forespørsel
![arkivmelding-feilmelding-ugyldigforespoersel](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett/arkivmelding-opprett-feilmelding-ugyldigforespoersel.svg)

### Arkivering feiler - serverfeil
![arkivmelding-feilmelding-serverfeil](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/Meldinger/no.ks.fiks.arkiv.v1.arkivering.arkivmelding.opprett/arkivmelding-opprett-feilmelding-serverfeil.svg)