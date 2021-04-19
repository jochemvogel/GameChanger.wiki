# 1). Skribbl clone

## Omschrijving

Skribbl is een app waarin je met vrienden kunt tekenen. Een van de spelers krijgt een woord en moet dit na tekenen. De rest krijgt alleen het teken veld te zien en de hoeveelheid letters. Hoe eerder je het raad, hoe meer punten je krijgt.

Het scherm is ongeveer voor ¾ gevuld met een canvas waarop degene tekent en voor ¼ gevuld met een chat waarin alle deelnemers hun pogingen doen. Op het moment dat het, het juiste woord is, wordt het woord vervangen met someone guessed the word en worden er punten toegekend aan deze persoon.

## Socket functionaliteit

Het tekenen op een canvas zou elke gebruiker moeten zien. Dit zou je met behulp van een socket kunnen doen. Daarnaast heb je een chat waar iedereen de woorden raadt. Dit is dus een chat en hier kun je web sockets voor gebruiken.

## API

Voor de API heb ik nog niet echt een heel goed beeld wat er nodig is. Ik zou kunnen begrijpen dat er iets van een woorden API nodig is om random woorden te genereren. Je zou natuurlijk zelf wat woorden kunnen verzinnen, maar een API werkt net zo makkelijk. Wellicht dat er dan ook een API is waarin je je taal kunt selecteren. Dan heb je direct een spel dat in meerdere talen gespeeld kan worden.

## Wanneer niet haalbaar

Ik weet niet in hoeverre het lastig is om het hele tekenen werkend te krijgen. Het tekenen is 1, maar daarnaast wil je verschillende users hebben, je wilt random woorden genereren, je wilt checken of iemand het juiste woord heeft ingevuld en je wilt (aan de hand van de tijd die gespeeld is) punten toekennen. Dit is een hoop en daarom denk ik eerlijk gezegd dat het niet realistisch is om dit te maken.

# 2). Sociaal medium

## Omschrijving

Een sociaal medium heeft niet echt een uitgebreide uitleg nodig. Eerlijk gezegd vermijd ik deze het liefst, maar mocht nou niets lukken, dan is een sociaal medium iets om uiteindelijk nog te doen. Het is niet super spannend, maar alle aspecten komen wel terug.

## Socket functionaliteit

Denk hier aan een live feed. De feed wordt automatisch geupdate op het moment dat er een nieuwe post is (van een van jouw vrienden). Daarnaast is het natuurlijk ook mogelijk om een chat te implementeren.

## API

Voor de API heb ik nog niet echt een heel goed beeld wat er nodig is. Ook hier zou ik de weer API kunnen gebruiken. Wellicht dat er elke ochtend (of elk dagdeel) een bericht in je feed komt over het weer op dat moment.

## Wanneer niet haalbaar</summary>

Dit is realistisch en daarom ook haalbaar. Maar wat ik al zei: liever doe ik het niet omdat het nogal saai is. Mijn voorkeur gaat daarom uit naar het eerste concept en dat ga ik ook eerst proberen werkend te krijgen.