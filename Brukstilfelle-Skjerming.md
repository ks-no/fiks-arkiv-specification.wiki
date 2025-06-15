# Bruk av skjerming ved arkivering og oppdatering


## Arkivering
Som klientsystem trenger jeg å være trygg på at skjerming blir korrekt, helst uten å måtte konfigurere for lokale oppsett hos det enkelte arkiv for skjerming, og måtte sette atributtene korrekt selv.

### Regel
Skjerming kan settes av arkivsystem ved hjelp av `regel` og `system`. 
Klientsystem har da avtalt med arkivsystem hvordan `regel` skal sette skjerming.
For de fleste formål vil dette være hensiktsmessig.

Les mer om regel i [Brukstilfelle - Regel](Brukstilfelle-Regel.md)

### Skjerming i arkivmelding
Man kan også sette skjerming selv i arkivmelding, eventuelt også overstyre det som er satt i `regel`.

Man må spesifisere **hva** som skal skjermes og **hvorfor**.

TODO eksempler

#### Variasjon
Det vil kunne være variasjon av hvilke koder som støttes av arkivene.

#### Eksempel - Opprette skjermet saksmappe uten bruk av regel
Eksempel hvor man setter skjerming selv. Eksempel hentet fra fagsystemet _motorferdsel.no_.

Utdrag av XML og viser bare skjerming.

```xml
<arkivmelding xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
              xmlns="https://ks- no.github.io/standarder/fiks-protokoll/fiks-arkiv/arkivmelding/opprett/v1">
    <system>motorferdsel.no</system>
    <antallFiler>0</antallFiler>
    <mappe xsi:type="saksmappe">
        <tittel>Tittel på saksmappen</tittel>
        <offentligTittel>Offentlig tittel på saksmappen</offentligTittel>
        <skjerming>
            <tilgangsrestriksjon>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">KL</kode>
            </tilgangsrestriksjon>
            <skjermingshjemmel>Ofl. § 5a, fvl. § 13.</skjermingshjemmel>
        </skjerming>
...
```

#### Eksempel - opprette skjermet journalpost 
Eksempel hvor man setter skjerming selv. Eksempel hentet fra fagsystemet _motorferdsel.no_.

```xml
<arkivmelding xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="https://ks-
no.github.io/standarder/fiks-protokoll/fiks-arkiv/arkivmelding/opprett/v1">
    <system>motorferdsel.no</system>
    <antallFiler>2</antallFiler>
    <registrering xsi:type="journalpost">
        <opprettetAv>Innlogget saksbehander</opprettetAv>
        <arkivertAv>innlogget saksbehandler</arkivertAv>
        <referanseForelderMappe>
            <referanseEksternNoekkel xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">
                <fagsystem xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">motorferdsel.no</fagsystem>
                <noekkel xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">nøkkel-til-saksmappe</noekkel>
            </referanseEksternNoekkel>
        </referanseForelderMappe>
        <skjerming>
            <tilgangsrestriksjon>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">KL</kode>
            </tilgangsrestriksjon>
            <skjermingshjemmel>Ofl. § 5a, fvl. § 13.</skjermingshjemmel>
        </skjerming>
        <dokumentbeskrivelse>
            <dokumenttype>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">VEDTAK</kode>
            </dokumenttype>
            <dokumentstatus>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">F</kode>
            </dokumentstatus><tittel>Tittel på skjermet journalpost</tittel>
            <tilknyttetRegistreringSom>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">H</kode>
            </tilknyttetRegistreringSom>
            <skjerming>
                <tilgangsrestriksjon>
                    <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">KL</kode>
                </tilgangsrestriksjon>
                <skjermingshjemmel>Ofl. § 5a, fvl. § 13.</skjermingshjemmel>
            </skjerming>
            <dokumentobjekt>
                <versjonsnummer>1</versjonsnummer>
                <variantformat>
                    <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">P</kode>
                </variantformat>
                <format>
                    <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">PDF</kode>
                </format>
                <filnavn>test.pdf</filnavn>
                <referanseDokumentfil>test.pdf</referanseDokumentfil>
            </dokumentobjekt>
        </dokumentbeskrivelse>
        <tittel>Skjermet søknadsdokument</tittel>
        <korrespondansepart>
            <korrespondansepartID>aa222153c8-3a8e-4b87-83ec-
                84fe5897fd02</korrespondansepartID>
            <korrespondanseparttype>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">IA</kode>
            </korrespondanseparttype>
            <erBehandlingsansvarlig>false</erBehandlingsansvarlig>
            <korrespondansepartNavn>RANA KOMMUNE</korrespondansepartNavn>
            <organisasjonid>872418032</organisasjonid>
            <postadresse>Rådhusplassen 2</postadresse>
            <postnummer>8622</postnummer>
            <poststed>Mo i Rana</poststed>
            <epostadresse>municipality@email.address.no</epostadresse>
            <telefonnummer>12345678</telefonnummer>
        </korrespondansepart>
        <korrespondansepart>
            <korrespondansepartID>bb222153c8-3a8e-4b87-83ec-
                84fe5897fd02</korrespondansepartID>
            <korrespondanseparttype>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">EM</kode>
            </korrespondanseparttype><erBehandlingsansvarlig>false</erBehandlingsansvarlig>
            <korrespondansepartNavn>Eksemplarisk Oppslutning</korrespondansepartNavn>
            <personid>17909398568</personid>
            <postadresse>Røyseveien 123</postadresse>
            <postnummer>3530</postnummer>
            <poststed>RØYSE</poststed>
            <epostadresse>inhabitant@email.address.no</epostadresse>
            <telefonnummer>87654321</telefonnummer>
            <erSkjermet>true</erSkjermet>
            <erPersonnavn>true</erPersonnavn>
        </korrespondansepart>
        <korrespondansepart>
            <korrespondansepartID>cc222153c8-3a8e-4b87-83ec-
                84fe5897fd02</korrespondansepartID>
            <korrespondanseparttype>
                <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">IA</kode>
            </korrespondanseparttype>
            <erBehandlingsansvarlig>true</erBehandlingsansvarlig>
            <korrespondansepartNavn>Motorferdsel Utmark department</korrespondansepartNavn>
            <epostadresse>municipality.department@email.address.no</epostadresse>
            <telefonnummer>88888888</telefonnummer>
            <administrativEnhet>
                <initialer xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">ADM</initialer>
            </administrativEnhet>
        </korrespondansepart>
        <journalposttype>
            <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">U</kode>
        </journalposttype>
        <journalstatus>
            <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-
arkiv/metadatakatalog/v1">F</kode>
        </journalstatus>
        <dokumentetsDato>2025-04-23</dokumentetsDato>
        <mottattDato>2025-04-23T00:00:00+01:00</mottattDato>
    </registrering>
</arkivmelding>

```

## Oppdatering
Man kan også slette skjerming og sette skjerming ved oppdatering.
Oppdatering støtter **ikke** bruk av `regel`.

#### Eksempel - Slette en skjerming på eksisterende saksmappe
Merk at man bruker i dette tilfellet`referanseTilMappe` med kjent `referanseEksternNoekkel` for å identifisere saksmappe som skal oppdateres.
```
<?xml version="1.0" encoding="utf-8"?>

<arkivmeldingOppdatering
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:xsd="http://www.w3.org/2001/XMLSchema"
        xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-arkiv/arkivmelding/oppdater/v1">
    <mappeOppdateringer xsi:type="saksmappeOppdatering">
        <referanseTilMappe>
            <referanseEksternNoekkel
                    xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-arkiv/metadatakatalog/v1">
                <fagsystem>motorferdsel.no</fagsystem>
                <noekkel>1-skjerming-som-med-ny-nøkkel</noekkel>
            </referanseEksternNoekkel>
        </referanseTilMappe>
        <skjermingOppdateringer>
            <slett>true</slett>
        </skjermingOppdateringer>
    </mappeOppdateringer>
</arkivmeldingOppdatering>
```


#### Eksempel - Opprette en skjerming på eksisterende saksmappe
Merk at man bruker i dette tilfellet`referanseTilMappe` med kjent `referanseEksternNoekkel` for å identifisere saksmappe som skal oppdateres.

Dette er eksempler. For korrekte koder, ta kontakt med arkivet i den enkelte kommune.


```
<?xml version="1.0" encoding="utf-8"?>
<arkivmeldingOppdatering xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-arkiv/arkivmelding/oppdater/v1">
    <mappeOppdateringer xsi:type="saksmappeOppdatering">
        <referanseTilMappe>
            <referanseEksternNoekkel xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-arkiv/metadatakatalog/v1">
                <fagsystem>motorferdsel.no</fagsystem>
                <noekkel>1-skjerming-som-med-ny-nøkkel</noekkel>
            </referanseEksternNoekkel>
        </referanseTilMappe>
        <skjermingOppdateringer>
            <oppdatering>
                <tilgangsrestriksjon>
                    <kode xmlns="https://ks-no.github.io/standarder/fiks-protokoll/fiks-arkiv/metadatakatalog/v1">11</kode>
                </tilgangsrestriksjon>
                <skjermingshjemmel>Offentliglova, taushetsplikt §13</skjermingshjemmel>
            </oppdatering>
        </skjermingOppdateringer>
    </mappeOppdateringer>
</arkivmeldingOppdatering>
```
