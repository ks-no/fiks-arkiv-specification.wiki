# ReferanseEksternNoekkel skal ikke kunne bli duplikat i arkivet

Som klientsystem ønsker jeg å kunne sende inn arkivmelding hvor mappe eller registrering har en eksternNoekkel som allerede er lagret i arkivet.

For eksempel skal man kunne sende inn en arkivmelding med en registrering eller mappe som har en eksternNoekkel som allerede er lagret i arkivet, og arkivet skal da ikke opprette et nytt objekt men returnere kvittering med de nøkler for objektet slik den allerede er i arkivet.

Dette skal kunne gjøres uten å måtte vente på at arkivet skal returnere mottat og kvittering melding før man sender neste arkivmelding med samme eksternNoekkel.

## Eksempel

Sekvensen under viser et eksempel på hvordan man kan sende inn arkivmeldinger med samme eksternNoekkel uten å måtte vente på kvittering for første melding før man sender neste melding.

1. Klientsystem sender inn arkivmelding nr 1 med mappe som har eksternNoekkel `123456789` som også har en tilhørende journalpost.
2. Klientsystem sender inn arkivmelding nr 2 med mappe som har eksternNoekkel `123456789` som også har en ny og unik tilhørende journalpost.
3. Klientsystem sender inn arkivmelding nr 3 med mappe som har eksternNoekkel `123456789` som også har en ny og unik tilhørende journalpost.
4. Arkivet mottar arkivmelding nr 1, oppretter mappe med eksternNoekkel `123456789` og journalpost, og sender mottat og kvittering melding for arkivmelding nr 1.
5. Arkivet mottar arkivmelding nr 2, ser at mapppe med eksterNoekkel `123456789` eksisterer, putter ny journalpost på denne, og sender mottat og kvittering melding for arkivmelding nr 2 hvor den referer til at mappen eksisterer fra før.
5. Arkivet mottar arkivmelding nr 3, ser at mapppe med eksterNoekkel `123456789` eksisterer, putter ny journalpost på denne, og sender mottat og kvittering melding for arkivmelding nr 3 hvor den referer til at mappen eksisterer fra før.
6. Klientsystem mottar mottatt og kvittering meldinger for arkivmelding nr 1, 2 og 3, og ser at mappen eksisterer fra før for arkivmelding nr 2 og 3.

## Referanser

[Brukstilfelle: Arkivering med eksisterende eksternNoekkel](Brukstilfelle-Arkivering-med-eksisterende-eksternNoekkel)

[Brukstilfelle: Saksmappe med journalpost](Brukstilfelle-Saksmappe-med-journalpost)

### GitHub issues

- https://github.com/ks-no/fiks-arkiv-specification/issues/289
- https://github.com/ks-no/fiks-arkiv-specification/issues/290


