# Elevmappe

*Dette er et foreløpig utkast*

Kommunikasjon mellom fagysystem og arkiv vha Fiks Arkiv protokollen.

Merk at Fiks-Protokoll/Fiks-IO er utelatt i modellen for å forenkle den. Den er meldingssystem som ligger mellom søknadssystem og arkivsystem.
Alle meldinger vil gå via Fiks-Protokoll.

## Meldingsutveksling

### Alternativ 1 - Hent og opprett

Man har ikke referanse til elevmappe i fagsystem. 

I dette tilfellet bruker man hent-melding for å se om saksmappen (elevmappen) eksisterer

![meldingsuveksling1](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/HentMappeOgOpprett/meldingsutveksling.png)

### Alternativ 2 - Søk og opprett

Man har ikke referanse til elevmappe i fagsystem.

I dette tilfellet bruker man søk-melding for å se om saksmappen (elevmappen) eksisterer.
Det kan være man kan også bruke søk med søkeresultat nøkler?

![meldingsuveksling2](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/SokOgOpprett/meldingsutveksling.png)


### Alternativ 3 - Opprett

Man **har** referanse til elevmappe i fagsystem.

I dette tilfellet trenger man ikke gjøre noe søk eller hent på mappe, da man allerede har korrekt referanse til elevmappen.

![meldingsuveksling3](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/Opprett/meldingsutveksling.png)



## Meldingsdetaljer


