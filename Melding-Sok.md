# Søk
Meldingstype: `no.ks.fiks.arkiv.v1.innsyn.sok`

## Formål 
Søk i arkiv

## Skjema

[no.ks.fiks.arkiv.v1.innsyn.sok.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/no.ks.fiks.arkiv.v1.innsyn.sok.xsd)

### Bruk
Oppbyggingen av søket gjør at man kan lage et søk som spør om verdier på samme underobjekt.
I disse tilfellene blir søket et 'AND' søk (som i SQL).

Eksempelvis:

Hvis flere felt fra samme underobjekt er angitt, skal disse tilhøre samme objekt (d.v.s. at søk etter sak med klasse.klassifikasjonssystem/FE, klasse.klasseID/123 gir saker med klasse FE/123, men ikke saker med klassene FE/2 og FA/123).

## Model

Generert PlantUML model fra xsd skjema `no.ks.fiks.arkiv.v1.innsyn.sok.xsd`

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/no/ks/fiks/arkiv/v1/innsyn/sok.svg)

Generert PlantUML model fra xsd felles skjema [metadatakatalog.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/metadatakatalog.xsd) som er inkludert og brukes i `no.ks.fiks.arkiv.v1.innsyn.sok.xsd` for datatyper.

![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/metadatakatalog.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for metadatakatalog](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/metadatakatalog.svg)

Generert PlantUML model fra xsd felles skjema [arkivstruktur.xsd](https://github.com/ks-no/fiks-arkiv-specification/blob/main/Schema/V1/arkivstruktur.xsd) som er inkludert og brukes i `no.ks.fiks.arkiv.v1.innsyn.sok.xsd` for datatyper.
![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/arkivstruktur.svg)
For å se hele bildet i full størrelse gå direkte her til [SVG-filen for arkivstruktur](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/SchemaModels/arkivstruktur.svg)



