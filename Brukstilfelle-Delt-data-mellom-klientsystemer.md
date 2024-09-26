# Delt data mellom klientsystemer

Det vil være scenarioer hvor flere klientsystemer, gjerne fra forskjellige leverandører, trenger tilgang til samme data i arkivet.
F.eks. et journalsystem og et fagsystem arkivererer og henter samme data fra samme arkiv, via Fiks Arkiv.

## Eksempler

### Et system arkiverer og et annet henter med innsyn
![](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/refs/heads/main/Dokumentasjon/V1/UseCases/Flere-klientsystemer-med-felles-data/usecase1.svg)

### Begge systemer arkiverer og henter data
![](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/refs/heads/main/Dokumentasjon/V1/UseCases/Flere-klientsystemer-med-felles-data/usecase2.svg)


### Tilgangskontroll i Fiks Protokoll
- Når et klientsystem sender meldinger gjennom Fiks Protokoll vil de måtte autentisere seg vha integrasjonsid, passord og Maskinporten token.
- Fiks Protokoll validerer at avsenders kontoid på meldingen er korrekt (attributt på meldingen)
- Mottakende system av meldingen har godkjent gjennom Fiks Protokoll at de ønsker å motta meldinger fra klientsystemet.

### Tilgangskontroll i arkivsystemet
Arkivsystemet må se på innkommende melding hvem som er avsender og kunne se hvilke tilganger konto har.

### Bruk av hverandres data
Det er ingen synkronisering fra den ene klienten til den andre. Har de behov for data den andre klienten har lagt inn eller oppdatert må de utføre søk for å finne dataene.