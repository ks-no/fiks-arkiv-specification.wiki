# Virksomhetsspesifikke metadata


## Problemstilling

Det kan være i noen tilfeller ønskelig å kunne sende metadata i arkivmelding som **ikke** er definert som en del av standard arkivmelding.

## Elementet virksomhetsspesifikkeMetadata

Typene `mappe`, `registrering`, og `part` tillater elementet `virksomhetsspesifikkeMetadata` som er av typen `xs:anyType`.

Dette betyr at man kan legge til hva man ønsker av xml i elementet `virkshomhetsspesifikkeMetadata` uten at det bryter med xsd-skjema.

Men siden det ikke er definert som standard arkvivmelding data, vil xml som legges til i `virksomhetsspesifikkeMetadata` ikke nødvendigvis kunne tolkes av noe annet system enn det som arkiverte det. 

### Hent

Xml som er lagt til i `virksomhetsspesifikkeMetadata` vil følge med i data man henter med hent-meldinger.

### Oppdater
Man kan kun oppdatere innhold i `virksomhetsspesifikkeMetadata` ved å først slette innholdet og så legge til på nytt.  

### Søk
Man kan ikke gjøre søk basert på data lagt til i `virksomhetsspesifikkeMetadata.`

