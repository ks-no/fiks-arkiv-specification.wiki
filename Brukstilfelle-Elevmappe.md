# Elevmappe

Brukstilfellet viser hvordan kommunikasjon mellom fagysystem som har elevmappe og arkiv kan gjøres vha Fiks Arkiv protokollen.

Merk at Fiks-Protokoll/Fiks-IO er utelatt i diagrammene for å forenkle dem. 
Fiks Protokoll/Fiks-IO er meldingssystem som ligger mellom søknadssystem og arkivsystem.
Alle meldinger vil gå via Fiks-Protokoll.

## Kodeeksempler

Det er laget et [integrasjonstest prosjekt](https://github.com/ks-no/fiks-arkiv-integration-tests-dotnet/tree/main) for .NET som verifiserer diverse brukstilfeller.

Integrasjonstestene bygger opp en arkivmelding som inneholder `saksmappe` med `journalpost` og `dokumentbeskrivelse` + `dokumentobjekt` + vedlegg.

- [Integrasjonstester for Elevmappe](https://github.com/ks-no/fiks-arkiv-integration-tests-dotnet/blob/main/KS.Fiks.Arkiv.Integration.Tests/Tests/Brukstilfeller/Elevmappe/OpprettSaksmappeOgJournalpostForElevmappe.cs)

## Meldingsutveksling

Her følger forskjellige måter man kan gjøre meldingsutvekslingen for å arkivere elevmapper og journalposter.

### Alternativ 1 - Opprett med saksmappe

Man har ikke referanse til elevmappe i fagsystem.

I dette tilfellet bruker man opprett-melding og legger alltid med saksmappen (elevmappen).
 Saksmappen blir da opprettet hvis den ikke eksisterer og blir ignorert i arkivmeldingen hvis den eksisterer. 
Journalposten blir lagt på den eksisterende eller nye saksmappen. 

Kvitteringen vil vise om Saksmappe ble opprettet som en del av operasjonen eller ikke.
Dette vises på feltet **opprettetEllerEksisterende** på **mappe** og **registrering** som sier enten _"Opprettet"_ eller _"Eksisterende"_. 

![meldingsuveksling1](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/OpprettMedSaksmappe/meldingsutveksling.png)


### Alternativ 2 - Hent og opprett

Man har ikke referanse til elevmappe i fagsystem. 

I dette tilfellet bruker man hent-melding for å se om saksmappen (elevmappen) eksisterer

![meldingsuveksling1](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/HentMappeOgOpprett/meldingsutveksling.png)

### Alternativ 3 - Søk og opprett

Man har ikke referanse til elevmappe i fagsystem.

I dette tilfellet bruker man søk-melding for å se om saksmappen (elevmappen) eksisterer.
Det kan være man kan også bruke søk med søkeresultat nøkler?

![meldingsuveksling2](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/SokOgOpprett/meldingsutveksling.png)


### Alternativ 4 - Opprett med referanse i fagsystem

Man **har** referanse til korrekt elevmappe i fagsystem.

I dette tilfellet trenger man ikke legge ved saksmappe, eller gjøre noe søk og hent av mappe, da man allerede har korrekt referanse til elevmappen.

![meldingsuveksling3](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/Elevmappe/Opprett/meldingsutveksling.png)



## Bruk av Regel

Som klient/fagsystem kan man slippe å sette verdier som er lik hver gang man skal arkivere i arkivet.

Les mer om bruk av standardverdier ved hjelp av [Regel her](https://github.com/ks-no/fiks-arkiv-specification/wiki/Brukstilfelle-Regel) 

## Klassifikasjon
Les mer og eksempel for "elevmappe" i brukstilfelle for ["Klassifkasjon"](https://github.com/ks-no/fiks-arkiv-specification/wiki/Brukstilfelle-Klassifikasjon#eksempel-1--elevmappe)


