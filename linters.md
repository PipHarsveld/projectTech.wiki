# Linters
Een linter is heel handig voor het opsporen van errors en fouten in je code. Onder deze fouten vallen bijvoorbeeld typefouten, syntaxfouten, gebruik van niet-gedeclareerde variabelen en verwijzingen naar niet-gedefinieerde of verouderde functies. Als een linter je helpt met het opsporen en aangeven van deze bugs, is het veel makkelijker en sneller mogelijk om de bugs op te lossen.
Naast het makkelijker oplossen van bugs hebben linters nog meer voordelen. Zo zorgt een linter ervoor dat het altijd lijkt dat de code door één persoon geschreven is, ondanks de grootte van je projectgroep. Als iedereen dezelfde linter gebruikt, worden dezelfde stijlregels nageleefd wat ook meteen de leesbaarheid en overdraagbaarheid verbeterd.
Er zijn veel verschillende linters, maar welke is het handigst om te gebruiken voor je project? Om deze vraag te beantwoorden heb ik onderzoek gedaan naar drie verschillende linters en heb ik de voor- en nadelen van deze linters afgewogen.

## JSHint
### Voordelen
JSHint heeft een hele duidelijke en uitgebreide documentatie, wat enorm fijn is als je tegen problemen aanloopt of ergens wat meer informatie over wilt lezen. Ook kun je alle linting opties van JSHint veranderen naar je eigen voorkeur, waardoor de linter alleen controleert op de fouten die jij hebt aangegeven. Dit customizen kan je per folder doen, door een nieuwe .jshintrc file aan te maken per folder. Tot slot werkt JSHint ook nog eens razend snel, wat het fijner maakt om deze linter te gebruiken.

### Nadelen
Het voordeel dat je elke controle opties kan aanpassen per folder heeft ook een nadeel, je kan deze linter namelijk niet gebruiken zonder het .jshintrc file. Er is dus niet een soort standaard regels die je kan aanpassen. Hierdoor is JSHint minder gebruiksvriendelijk. Ook worden de errors niet erg duidelijk aan de gebruiker weergegeven, dit doen bijvoorbeeld JSLint en ESLint beter.


## JSLint
### Voordelen
JSHint geeft je directe feedback als hij een error in je code heeft gevonden. Dit is erg handig, omdat je het dan meteen kan verbeteren. Ook de errors die worden getoond, zijn erg duidelijk en gestructureerd opgebouwd. Zo zie je de bestandsnaam, regelnummer en een korte uitleg wat de error precies is. 

### Nadelen
Een groot nadeel van JSHint is dat je geen custom rules kan toevoegen. Met custom rules kan je aan de linter doorgeven waar hij wel en niet op moet letten, maar dat is dus bij JSHint niet mogelijk. JSLint komt met een aantal features, maar het is niet mogelijk om de features uit te zetten, wat erg jammer is.


## ESLint
### Voordelen
ESLint is misschien wel de populairste en meest gebruikte linter van allemaal, ook onder grote bedrijven. Hierdoor is er veel support voor ESLint, wat erg handig is als je met problemen komt te zitten. Een ander voordeel van deze linter is dat het gratis te gebruiken is. Ook focust deze linter zich vooral op code review van de kwaliteit van de code in plaats van vooral op de stijl. Natuurlijk is de stijl ook belangrijk voor de leesbaarheid van de code, maar vooral de kwaliteit is zeer belangrijk. Ook is ESLint customizable, waardoor je het helemaal naar eigen smaak en wens aanpassen. 

### Nadelen
Uiteraard zijn er ook een aantal nadelen aan het gebruik van ESLint. Zo is het vooral voor beginners vaak lastig om deze linter te installeren en te gebruiken. Ook is de documentatie soms wat vaag en verwarrend, wat het gebruik van ESLint niet makkelijker maakt.


## Conclusie
Bij JSLint is het niet mogelijk om costum rules toe te voegen, waardoor deze linter eigenlijk al meteen voor mij afvalt. Het lijkt mij namelijk wel erg handig om dit te kunnen doen, zodat ik de linter helemaal naar mijn eigen smaak kan aanpassen. Ook JSHint is niet de linter die mijn voorkeur heeft. Bij JSHint moet je voor elk mapje namelijk een document aanmaken en daarin zelf de regels schrijven waar de linter zich aan moet houden. Dit lijkt mij redelijk wat werk, helemaal als je veel mapjes hebt. Dan blijft ESLint nog over, en dit is dan ook de linter die ik ga gebruiken voor mijn project. Niet alleen omdat de andere twee die ik heb onderzocht voor mij afvielen, maar ESLint lijkt me echt een handige linter. Het is wel wat lastig om te leren, maar omdat deze linter heel veel gebruikt wordt is er heel veel support voor, waardoor ik denk dat het me daarmee wel gaat lukken om deze linter te gebruiken.
