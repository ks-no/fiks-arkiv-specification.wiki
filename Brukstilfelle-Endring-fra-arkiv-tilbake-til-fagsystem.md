# Endring fra arkiv tilbake til fagsystem - "synkronisering"

### Problemstilling
I noen tilfeller vil et fagsystem ha arkivert noe som så blir endret i arkivet.
Da ønsker man at denne endringen skal bli gjeldende i fagsystemet også, slik at man ser den der også.

### Løsning
Løsningen blir da at fagsystemet bruker en hent-melding ved behov og eventuelt oppdaterer sitt system hvis den ser endring.
For å detektere at arkivet har lagt til ny registrering i en mappe under kontroll av fagsystemet (f.eks. registrert en inngående journalpost), kan fagsystemet gjøre regelmessige søk basert på opprettetDato.

#### Synkronisering støttes ikke
En automatisk synkronisering tilbake til fagsystem fra arkiv støttes ikke innenfor Fiks Arkiv / Fiks Protokoll. 
En slik type synkronisering ville kreve en form for event-basert arkitektur mellom systemene som ikke er innenfor Fiks Protokoll sitt scope. 
