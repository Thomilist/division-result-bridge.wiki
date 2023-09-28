🇬🇧 [*Read this page in English*](https://github.com/Thomilist/division-result-bridge/wiki/Create-your-competition)

---

Forrige: [Indledende konfiguration](https://github.com/Thomilist/division-result-bridge/wiki/Indledende-konfiguration)

---

# Anskaf et konkurrence-ID

Hver konkurrence på den samme server skal have et unikt konkurrence-ID. Det benyttes hver eneste gang, der refereres til konkurrencen, lige fra oprettelse, til opdatering af metadata og resultater, og ved visning i browseren. Derfor kan du ikke selv vælge din konkurrences ID. Det er derimod serveren, som tildeler dig et.

Dobbelttjek at du har den korrekte webserveradresse. Klik dernæst på `Create New`-knappen. Du skulle gerne få vist en lille dialogboks:

![Dialog til oprettelse af konkurrence](https://github.com/Thomilist/division-result-bridge/assets/66553086/c1e8bd87-121f-4a04-9d09-a8e338a32af0)

Dialogboksen beder dig om at udfylde et enkelt felt: konkurrencens password. Det skal du bruge, når du vil modificere konkurrencen på serveren, fx ved ændring af metadata eller upload af nye resultater. Det kan ikke ændres senere, så vælg med omhu.

⚠️ **Vær opmærksom på, at konkurrencens password håndteres i rå tekst. Det er på *intet* tidspunkt krypteret, hverken ved overførsel eller under lagring. Derfor bidrager det *intet* til sikkerheden, og det er yderst kritisk - *mere end normalt* - at du *ikke* genanvender et password fra en anden tjeneste. Dets *eneste* formål er at forhindre utilsigtet adgang til konkurrence.**

Når du har indtastet et password, kan du anmode om et konkurrence-ID fra serveren. Så skulle serveren gerne oprette en ny konkurrence i databasen med et tilgængeligt ID, og indstille dens password til det, du sendte. Herefter sender den det nye konkurrence-ID tilbage, og klienten viser det i en ny dialogboks:

![Dialog efter konkurrencen er oprettet](https://github.com/Thomilist/division-result-bridge/assets/66553086/b0b576e4-0861-4896-8c00-aab58625f8aa)

Skulle du miste dit konkurrence-ID eller password, vil du ikke længere have adgang til konkurrencen, så hvis du ikke vil arbejde med den nye konkurrence med det samme, bør du gemme ID/password-parret manuelt, så du kan finde dem igen senere. Nu er det dog nok sådan, at du ikke oprettede konkurrencen uden grund, så forsæt ved at trykke på `Use Now`-knappen. Det indstiller felterne Competition ID og Password til de nye værdier, og det rydder al anden konkurrence- og divisionsdata. 

# Definér din konkurrence

Konkurrencen eksisterer nu på serveren, men indtil videre er der ikke rigtig noget, som relaterer den til den virkelige begivenhed. Det må vi hellere rette op på ved at tilføje noget metadata.

## Konkurrencen

Vi starter i Competition-panelet. Udfyld felterne Name og Organiser med henholdsvis stævnets og arrangørens navn. De bliver vist til brugerne, så det er tilladt at gøre sig lidt umage. Vælg herefter konkurrencens dato. Vi følger stadig retningslinjerne fra [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html), så formatet er `yyyy-MM-dd`.

Konkurrencer på serverens forside vil blive sorteret efter dato, og hvis en eller flere konkurrencers datoer svarer til den aktuelle dato, vil de blive vist i en ekstra Live Today liste øverst på forsiden. Vær dog opmærksom på, at serverens dato ikke nødvendigvis stemmer overens med datoen på stævnets beliggenhed, da både tidszoner og serverens tidskonfiguration kan skabe forskydninger. Derudover bliver konkurrencer uden navn slet ikke vist på forsiden.

## Divisioner

Bevæg dig nu videre til Divisions-panelet. Det er ret tomt, så lad os oprette en ny division i konkurrencen med `New`-knappen. En simpel divisionseditor åbnes:

![Divisionseditor](https://github.com/Thomilist/division-result-bridge/assets/66553086/9700b983-c3d2-44da-a6a0-290aea0328aa)

Divisionseditoren har tre felter. Det første er divisionens ID, og denne gang får *du* lov til at vælge. I konkurrencer med flere divisioner vil deres ID bestemme rækkefølgen af deres radioknapper, som benyttes til at vælge den viste division på serveren. Lave værdier kommer først, og divisionen med det laveste ID vil desuden blive vist som udgangspunkt.

Det andet felt er endnu et navnefelt, men denne gang gælder det naturligvis *divisionens* navn fremfor konkurrencens.

Til sidst bedes du angive placeringen af divisionens konfigurationsfil. Det er en fil med `.divi`-forlængelsen, som skabes af [Divisionsmatchberegning](https://github.com/AndersKlinting/divisionsmatchberegning): Lav et nyt løb, indlæs tidligere matchresultater, definér klasser og gem konfigurationen til en fil. Denne fil indlæser du så i divisionseditoren ved at trykke på `...`-knappen og navigere til den.

⚠️ **Sørg for ikke at ændre layoutindstillingerne i divisionskonfigurationsfilen, da serverens layout *kun* er kompatibelt med standardindstillingerne. Det betyder, at der ikke skal angives en særskilt CSS-fil, og at layoutet `Blå overskrifter` benyttes. Det anbefales, at du reserverer divisionskonfigurationsfilerne *udelukkende* til `division-result-bridge`-klienten, og at du laver separate kopier, hvis konfigurationerne også skal bruges til andre formål, såsom print eller fileksport. Det kan godt være, at layoutindstillingerne er placeret under menuen Print, men de gælder altså ikke kun udskrifter!**

Gem divisionen. Den skulle gerne dukke op i divisionstabellen. Hvis stævnet indeholder flere divisioner, gentager du blot processen, indtil de alle er repræseneret.

Det er teknisk set ikke nødvendigt at definere divisionerne fuldt fra starten (divisionseditoren tillader dig endda at gemme en division, som ikke har andet end et ID), og du kan til enhver tid redigere eller slette en division ved at klikke på en række i divisionstabellen og trykke på `Edit`- eller `Delete`-knappen. Du kan dog ikke uploade resultater, hvis konkurrencen indeholder en eller flere divisioner, som ikke er fuldt definerede.

## Klasseresultater

Du vil formentlig også gerne offentliggøre klasseresultater live, og til det bør du stadig bruge [liveresultat.orientering.se](https://liveresultat.orientering.se/index.php?lang=en). For at mindske antallet af links, der skal deles ud, kan du dog angive konkurrence-ID'et fra din begivenhed på [liveresultat.orientering.se](https://liveresultat.orientering.se/index.php?lang=en) i et felt i Web Server-panelet. Sættes det til andet end 0, vil serveren vise en tydelig, orange knap på konkurrencesiden, som fører til klasseresultaterne. Klienten opdaterer desuden også linket i feltets titel, så det åbner klasseresultaterne med det angivne ID.

# Overfør ændringer til serveren

## Synlighed

---

Næste: [Upload resultater](https://github.com/Thomilist/division-result-bridge/wiki/Upload-resultater)