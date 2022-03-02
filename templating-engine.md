## Templating engine
Er zijn meerdere templating engines waar je uit zou kunnen kiezen. Om te bepalen welke ik het beste voor mijn project kan gebruiken, heb ik onderzoek gedaan naar drie verschillende templating engines en heb ik van elk de voor- en nadelen overwogen.

### EJS
#### Voordelen
EJS is een vrij snelle templating engine, vooral als je het vergelijkt met Handlebars die een stuk trager is. Een ander voordeel is dat EJS dezelfde jargon en logica gebruikt als JavaScript, dus als je dat goed onder de knie hebt kan je ook snel aan de slag met EJS. Mede hierdoor is EJS ook erg snel om aan te leren als je net begint met het gebruiken van een templating engine. Tot slot beschikt EJS ook over een slimme foutafhandeling. EJS geeft namelijk niet alleen dat er ergens een fout optreedt, maar geeft ook precies aan in welke regel en wat mogelijk de fout is.

#### Nadelen
EJS kan moeilijk zijn om te lezen en te begrijpen, vooral omdat het hele document vol komt te staan met tekens als <%= %>. Dit maakt het soms verwarrend om mee te werken. Ook beschikt EJS niet standaard over een block functionaliteit, waarmee je stukjes code op andere pagina's kunt gebruiken. Het is wel mogelijk om deze functionaliteit toe te voegen door een library, maar het is makkelijker als deze functie standaard bij de templating engine komt.


### Handlebars
#### Voordelen
De syntax van Handlebars is heel duidelijk en overzichtelijk, door het gebruik van alleen {{ en }}. Door dit gebruik van deze haakjes is het ook heel makkelijk te herkennen wat wel of geen Handlebars is, alles wat buiten de {{ en }} valt is dit namelijk niet. Hierdoor is Handlebars stuk leesbaarder dan de syntax van bijvoorbeeld EJS. Ook is het met Handlebars erg makkelijk om een nieuwe extension toe te voegen, dit doe je namelijk al met een paar regels extra code. Een ander voorbeeld is de website en documentatie van Handlebars. Deze is heel overzichtelijk met veel duidelijke uitleg en voorbeelden, waardoor je snel aan de slag kan met deze templating engine.

#### Nadelen
Veel teksteditors werken niet goed samen met Handlebars op het gebied van autocomplete of syntax highlighting. Dit maakt het werken met Handlebars soms wat lastiger en minder efficiënt. Ook is het in Handlebars niet mogelijk om in de template te gaan rekenen, wat wel weer met bijvoorbeeld EJS kan.


### Pug
#### Voordelen
De syntax van Pug is erg clean en leesbaar, de elementen worden namelijk gecreëerd met de CSS selector syntax. Een ander voordeel is dat je mixings kan gebruiken in Pug. Deze zijn makkelijk te lezen en maken het werken met templates een stuk eenvoudiger. Naast JavaScript kan je Pug templates hergebruiken in Scala, PHP, Ruby en Python. Tot slot is Pug ook nog is een van de snelste templating engines, hij staat ongeveer gelijk met EJS en dus ook ver boven de snelheid van Handlebars.

#### Nadelen
Het grootste nadeel van Pug is dat je niet makkelijk iets kan kopiëren en plakken van het internet om te kijken of het werkt en hoe het eruit ziet. Pug heeft namelijk een specifieke en eigen syntax, waardoor je dingen die je van het internet haalt altijd eerst moet omzetten naar Pug voor je het kan gaan gebruiken. Hierbij komt ook kijken dat Pug erg foutgevoelig is en je dus heel precies moet zijn in het schrijven van de syntax.

## Conclusie
Alle drie de templating engins hebben zo hun voor en nadelen. Ik vond het lastig om een keuze te maken tussen EJS en Handlebars. Pug viel voor mij vrij snel af vanwege het steeds moeten omschrijven van de code en de in vergelijking met andere engins weinige downloads, waardoor ik denk dat er misschien minder support voor Pug is. Zowel Handlebars als EJS hebben veel sterke punten en er is niet één overduidelijke winnaar. Ik ben uiteindelijk gegaan voor Handlebars. Ik vind de documentatie hiervan erg overzichtelijk, waardoor je makkelijk en snel meer uitleg kan vinden. Ook ziet de syntax er makkelijk en overzichtelijk uit, waardoor ik meteen aan de slag kan gaan met Handlebars zonder dat ik eerst enorm veel tijd hoef te stoppen in het onderzoeken van de syntax.