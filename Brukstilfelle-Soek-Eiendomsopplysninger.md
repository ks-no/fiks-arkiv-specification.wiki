# Søk etter eiendomsopplysninger vha matrikkel

Brukstilfellet viser hvordan man kan søke etter eiendomsopplysninger ved hjelp av matrikkel.

- Viser hvordan man kan søke på matrikkel vha søk-melding
- Viser hvordan man basert på søkeresultat kan hente saksmapper
- Viser hvordan man basert på søkeresultat kan gjøre nytt søk for å hente journalposter med dokumentbeskrivelser og så hente dokumenter basert på dokumentbeskrivelsen

Merk at Fiks-Protokoll/Fiks-IO er utelatt i diagrammene for å forenkle dem. 
Fiks Protokoll/Fiks-IO er meldingssystem som ligger mellom søknadssystem og arkivsystem.
Alle meldinger vil gå via Fiks-Protokoll.

## Kodeeksempler

Det er laget et [integrasjonstest prosjekt](https://github.com/ks-no/fiks-arkiv-integration-tests-dotnet/tree/main) for .NET som viser diverse brukstilfeller.

Denne integrasjonstesten viser et enkelt utgangspunkt for å gjøre et søk etter saksmapper med matrikkel for deretter å hente saksmappe.

[Søk integrasjonstest](https://github.com/ks-no/fiks-arkiv-integration-tests-dotnet/blob/main/KS.Fiks.Arkiv.Integration.Tests/Tests/Brukstilfeller/SoekEtterEiendom/
)

## Meldingsutveksling

Her følger forskjellige måter man kan gjøre meldingsutvekslingen for å søke etter og hente saker.

### Søk etter og hente saksmapper basert på matrikkel

I dette tilfellet ønsker man å hente saksmapper basert på en matrikkel.

Resultatet i første søket etter saksmapper gir tilbake nøkler slik at man kan hente mappene i egne nye hent-meldinger.

![meldingsuveksling1](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/SoekEtterEiendomsopplysninger/SoekOgHentSaksmapper/meldingsutveksling.png)

### Søk etter og hent dokumenter tilhørende saksmappe basert på matrikkel

I dette tilfellet ønsker man å hente dokumenter med metadata for dokumentene, basert på søk etter saksmapper for en matrikkel.

Det første søket gir nok informasjon til at man kan søke etter journalposter som tilhører saksmappen. Resultatet for søk etter journalposter gir informasjon om dokumentbeskrivelser som igjen gjør at man kan hente dokumentfiler.

![meldingsuveksling2](https://raw.githubusercontent.com/ks-no/fiks-arkiv-specification/main/Dokumentasjon/V1/UseCases/SoekEtterEiendomsopplysninger/SoekOgSoekJournalpost/meldingsutveksling.png)



