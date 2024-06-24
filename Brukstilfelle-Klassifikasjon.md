# UTKAST: Bruk av klassifikasjon ved arkivering

_Under arbeid_

Som klientsystem ønsker jeg ikke å måtte forholde meg til og konfigurere for lokale oppsett hos det enkelte arkiv for klassifikasjon.
Jeg ønsker at alle arkivleverandører og deres kunder kan motta `klassifikasjon` slik de er definert for klientsystem og mappe det til riktig klassifikasjonssystem hos kunden.
Mapping må avtales og testes mellom klientsystem og arkivleverandør/kunde. Arkivsystem kan vite hvilke mappinger som er aktuelle basert på klientsystemet identifiseres via `system` atributtet i arkivmelding.

### Register for klientsystemenes definisjoner
Vi oppretter et "register" hvor klientsystemene kan dokumentere hvordan de definerer sine klassifikasjoner. Dette kommer snart og vil bli lenket til her.


## Eksempel

Eksempel for arkivering av `saksmappe` med 4 stk `klassifikasjon`:
```xml
<system>Klientsystem Applikasjonsnavn</system>
<antallFiler>0</antallFiler>
<mappe xsi:type="saksmappe">
    <tittel>En saksmappe</tittel>
    <klassifikasjon>
       <klassifikasjonssystemID>K1</klassifikasjonssystemID> <!-- En kort id --> 
       <klasseID>4.16</klasseID> <!-- Klientsystemleverandørens applikasjon -->
       <tittel>Systemnavn</tittel>
    </klassifikasjon>
    <klassifikasjon>
       <klassifikasjonssystemID>K2</klassifikasjonssystemID> <!-- En kort id -->
       <klasseID>4</klasseID> <!-- En type -->
       <tittel>Kartlegginger</tittel> 
    </klassifikasjon>
    <klassifikasjon>
       <klassifikasjonssystemID>K3</klassifikasjonssystemID> <!-- En kort id -->
       <klasseID>**Et orgnr**</klasseID> <!-- En skole identifisert med organisasjonsnummer -->
       <tittel>En test skole</tittel>
    </klassifikasjon>
    <klassifikasjon>
       <klassifikasjonssystemID>K4</klassifikasjonssystemID> <!-- En kort id -->
       <klasseID>**Et fødselsnummer**</klasseID> <!-- En person identifisert med fødselsnummer -->
       <tittel>John Testelev Doe</tittel>
    </klassifikasjon>
    ...

</mappe>
```

### System
System er en entydig definisjon av en klient på tvers av alle mulige klienter som benytter Fiks Arkiv. 
System vil normalt være det samme som produktnavnet til klienten.

### Klassifikasjon
Rekkefølgen til klassifikasjon elementene er likegyldige og viser ikke til f.eks. primær og sekundær klassifikasjoner.
Primær og sekunderklassifikasjoner er bestemt i avtalen mellom klientsystem og arkiv, og mappes riktig av arkivsystem.

#### KlassifikasjonssystemID
Kan være et kort navn. Trenger ikke være full beskrivelse av hva de er. 

#### KlasseID
Identifiserer f.eks. organsiasjonen (K3, skolen i dette eksempelet), eller personen (K4, eleven i eksempelet).

#### Tittel
Første gang man sender inne en klassifikasjon med en klasseID som ikke eksisterer fra før, så kan arkivet opprette den med den `tittel` som kom med.
For eksempel personnavn. Hvis man sender en påfølgende melding senere, hvor det følger med en navnendring for personen via `tittel`, vil ikke arkivet garantere at dette blir endret i arkivet for den `klasseID` det gjelder.
