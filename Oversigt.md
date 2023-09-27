Velkommen til dokumentationen for `division-result-bridge`. Her kan du finde information om brugen af programmet for arrangører af divisionsmatcher.

* [Kom i gang](https://github.com/Thomilist/division-result-bridge/wiki/Kom-i-gang)

# Motivation

Ved afholdelse af konkurrencer er det naturligvis interessant at se resultaterne - og gerne så hurtigt, som muligt. Orienteringsløb er ingen undtagelse. Til stævner, hvor der konkurreres individuelt, kan resultater let formidles live med onlinetjenesten [liveresultat.orientering.se](https://liveresultat.orientering.se/index.php?lang=en). Der findes dog også konkurrencer, som denne tjeneste ikke egner sig til.

I Danmark konkurreres der fx klubvis i divisioner, hvor løberne scorer point på vegne af deres klub ud fra deres individuelle resultat. Beregningen af pointene sker typisk ved brug af [Anders Klintings Divisionsmatchberegning](https://github.com/AndersKlinting/divisionsmatchberegning), men mulighederne for live præsentation på internettet er begrænsede.

Derfor er `division-result-bridge` blevet til. I samspil med [MeOS](https://www.melin.nu/meos/en/index.php), [Divisionsmatchberegning](https://github.com/AndersKlinting/divisionsmatchberegning) og [division-result-server](https://github.com/Thomilist/division-result-server) kan divisionsresultater produceres og publiceres løbende, så de seneste resultater kan tilgås med minimal forsinkelse via internettet.