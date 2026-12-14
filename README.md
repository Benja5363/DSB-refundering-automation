# DSB-refundering-automation
DSB halvautomatisk tilbagebetaling af biletter



Dette er et af de første projekter jeg laver selv på første semester. Det er et personligt projekt hvor jeg prøver at lave et program som kan løse problemet med at det tager lang tid at prøve at refundere ens billet ved DSB og derfor er der mange der ikke får det gjort selvom de har ret til at få pengene retur.


## Programspecificering:
Programmet skal indhente oplysninger om billetkøb fra DSB´s app. Det er oplysninger som billetnummer, afgangs og ankomststation samt planlagt afgangs og ankomsttid. Programmet skal efter endt rejse vurdere om den rejsende har ret til refundering og hvis dette er sandt skal den rejsende ideelt set kunne trykke på en knap som siger "Refunder rejse" og så skal programmet selv udfylde refunderingsformularen. Personen har ved download af programmet indtastet de relevante oplysninger som skal til for at udfylde resten af refunderingsformularen. Dette bliver gemt i en tekstfil som læses og indsættes når det er relevant

##### Ideer til version 2
- Understøt andre billettyper
- Inkluder forplejningskvittering hvis berettiget
- Beregning af kompensering
- Pladsbillet
- Kunne ændre personoplysninger
- Hent oplysninger fra rejseplanen
- Automatisk udfyldning af webformular
- Håndtering af captcha
- Håndtering af personlige oplysninger

Billetpris refundering (V2, V1 går ud fra mere eller mindre end 30 minutter):
Kompensation beregnes ud fra, hvor stor forsinkelsen har været: 
30-59 minutter = 50% af billettens pris 
60-89 minutter = 75% af billettens pris 
90 minutter og mere = 100% af billettens pris
#### Regler for kompensation
##### Du er berettiget til kompensation, hvis:
- Du ankom mere end 30 minutter senere end planlagt(V1), og forsinkelsen opstod på din rejse med DSB, eller DSB i kombination med Arriva eller Nordjyske Jernbaner. (Tjekkes i V2)
- Eller du ankom mere end 60 minutter senere end planlagt, og forsinkelsen opstod på din rejse med DSB i kombination med øvrige jernbanevirksomheder. (Tjekkes i V2)
##### Du er ikke berettiget til kompensation hvis:
- Forsinkelsen opstod i en bus.
- Du har valgt ikke at rejse med DSB.
- Du er tilmeldt DSB Pendler Rejsetidsgaranti.

## Afgrænsning V1

### Billettyper og refunderingsregler:
##### Billettyper
For at lave projektet overskueligt starter jeg med en version 1 som tager udgangspunkt i følgende:
- En almindelig voksenbillet
- Sandt/Falsk om refundering er berettiget eller ej

I V1 er refundering muligt hvis ankomsttidspunktet er > 30 minutter. Det er det eneste der tjekkes.

### Data og input

#### Felter som skal udfyldes i refunderingsformularen:
- billet eller kortoplysninger vdr den forsinkede rejse
- Tidspunkt for hvornår du ankom til destinationen
- Evt kvittering for pladsbillet og forplejning

Andre (I rækkefølge):
- Hvor købte du din billet (V1 tager kun udgangspunkt i DSB App) Skal bruge billetnummer efter valg af dsb app
- **Sideskift**
- Efterfølgende skal den bruge pladsbillet og cykelbillet (Ikke et krav, ikke understøttet i V1)
- **Sideskift**
- Fra station
- Til station
- Planlagt afgang (DD-MM-YYYY HH:mm)
- Planlagt ankomst (DD-MM-YYYY HH:mm)
- Faktisk ankomst (DD-MM-YYYY HH:mm)
- **Sideskift**
- Valg om man har været mere end 60 minutter forsinket og har kvittering for foplejning (Ikke understøttet i V1)
- **Sideskift**
- Andre udgifter (Ikke understøttet i V1)
- **Sideskift**
- Vedhæft dokumentation der vedrører billetten eller køb af forplejning (Ikke understøttet i V1)
- **Sideskift**
- Udbetaling af kompensation (Vælg kontant eller billet) Kun kontant understøttet i V1.
- Vælg konto (Ikke understøttet i V1)
- Indskriv CPR nummer (Ikke understøttet i V1)
- **Sideskift**
- Fornavn
- Efternavn
- Land (Sat standard som danmark)
- Vej
- Husnr
- Etage (Valgfri)
- Dør (Valgfri)
- Postnr
- By
- Landekode (Sat standard til danmark)
- Telefonnummer
- Email (Der indsættes den samme email fra tekstfilen)
- Bekræft email (Dette gøres ved oprettelse af email i konsollen. Da tjek er sket her kan der bare indsættes den fra tekstfilen)
- Bekræft at givende oplysninger er korrekte
- Jeg er ikke en robot authentikator (Undgås ved V1, aner ikke om man kan lave noget smart her)


### Hvad V1 skal gøre ved refundering af billet
Programmet tjekker hvilke rejser der er mulige at refundere og sætter dem læseligt op for brugeren (Afgangsstation og tidspunkt). Herefter kan brugeren trykke på refunder rejser og så udskriver programmet en udfyldt formular for hver enkelt rejse. Herefter trykker brugeren på videre, og udskriver rejsen (Afgangsstation og tidspunkt) er blevet refunderet. De rejser som ikke er mulige at refundere står i sin egen kategori så brugeren kan se hvilke der ikke er refunderbare.

### Brugerfeatures

- Brugeren skal i V1 ikke kunne ændre sine oplysninger efter programopsætning. Dette kommer i V2
- Fang almindelige inputfejl såsom tider der ikke stemmer overens.
- I V1 ligger der nogle simulerede rejser i en tekstfil som programmet vurderer om er mulige at refundere. I version 2 er det meningen at programmet selv skal hente oplysningerne fra eksterne tjenester som dsb's app.
- Programmet skal gemme hvilke rejser der allerede er refunderet til en fil, så brugeren kan logge ind igen og se at de allerede har refunderet rejserne





