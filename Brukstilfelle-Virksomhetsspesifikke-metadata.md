# Virksomhetsspesifikke metadata


## Problemstilling

I noen tilfeller kan det være ønskelig å kunne sende metadata i arkivmelding som **ikke** er definert som en del av standard arkivmelding.

Virksomhetsspesifikke metadata kan benyttes for å arkivere fagdata som metadata. 
Et alternativ til virksomhetsspesifikke metadata er å arkivere et dokument med f.eks. xml eller json, men da vil man ikke kunne oppdatere dataene i etterkant.

## Elementet virksomhetsspesifikkeMetadata

Typene `mappe`, `registrering`, og `part` tillater elementet `virksomhetsspesifikkeMetadata` som er av typen `xs:anyType`.

Dette betyr at man kan legge til hva man ønsker av xml i elementet `virkshomhetsspesifikkeMetadata` uten at det bryter med xsd-skjema.

Siden det ikke er definert som standard arkvivmelding data, vil xml som legges til i `virksomhetsspesifikkeMetadata` ikke nødvendigvis kunne tolkes av noe annet system enn det som arkiverte det. 

Xml-innholdet i feltet `virksomhetsspesifikkeMetadata` bør allikevel inneholde xsd-referanse som kan benyttes av vilkårlige klienter som henter ut dataene. Da Noark krever at xsd-en skal avleveres samtidig med xml-en, bør arkivet gjøres oppmerksom på hvilke xsd-er som benyttes slik at disse kan tas vare på.

### Hent

Xml som er lagt til i `virksomhetsspesifikkeMetadata` vil følge med i data man henter med hent-meldinger.

### Oppdater
Man kan kun oppdatere innhold i `virksomhetsspesifikkeMetadata` ved å først slette innholdet og så legge til på nytt.  

### Søk
Man kan ikke gjøre søk basert på data lagt til i `virksomhetsspesifikkeMetadata.`

