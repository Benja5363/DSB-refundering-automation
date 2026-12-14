
## Flow 1 (Førstegangsopsætning)

##### Forudsætning: brugerfil ikke findes

1. Brugeren bliver promtet med "Indtast personlige oplysninger.
2. Brugeren trykker enter for at komme videre
3. Brugeren bliver bedt om at indskrive personlige oplysninger for hvert datapunkt. (navn, adresse osv). Brugeren trykker på enter efter hvert punkt og konsollen bliver ryddet og beder om næste punkt. Når brugeren kommer til email, bliver de efterfølgende bedt om at bekræfte emailen igen. Hvis ikke at emailen er det samme, så skal emailtrin gentages
4. Brugeren bliver vist en "Er oplysningerne korrekte" besked og kan trykke på bekræft eller på tast igen for at starte processen igen.
5. Når brugeren har indtastet alle datapunkter, så kommer der en bruger oprettet besked og brugeren kan trykke enter 

Fortsæt til flow 2

## Flow 2 (Gengangen bruger)

##### Forudsætning: brugerprofil findes

1. Bruger bliver mødt af hej "Navn". Tryk enter for at se dine rejser
2. Brugeren bliver præsenteret for at se de forudlagrede rejser og hvilke der er refunderbare og hvilke der ikke er
3. Brugeren kan så trykke på refunder gyldige rejser eller afslut for at afslutte programmet
4. Brugeren bliver præsenteret for udfyldningsformulare for hver rejse og kan så trykke accepter (De kommer alle sammen samlet, men opdelt så det er overskueligt) eller fortryd for at komme tilbage til oversigten
5. Brugeren ser en succesbesked og kan trykke afslut for at komme tilbage til oversigten (Oplysningerne gemmes i tekstfilen som allerede refunderet)
6. brugeren kommer tilbage til trin 2 hvor alle rejser nu står som ikke refunderbar eller allerede refunderet

##### Fejlveje
Hvis en bruger trykker enter på et påkrevet felt giver det en fejlmeddelse om at feltet er påkrevet. Hvis det ikke er et påkrevet felt går den bare videre

Hvis der er ikke er rejse som er refunderbare, så kommer refunderknappen ikke frem

Hvis en rejse har et ugyldigt ankomsttidspunkt, som ikke ligger efter afgangstidspunktet, så kommer der en fejlmeddelse om at "denne afgang ikke kunne refunderes automatisk. Kontakt DSB's kuneservice"