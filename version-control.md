# Versiebeheer
## Wat is versiebeheer?
Versiebeheer is een systeem dat veranderingen in bestanden over een bepaalde periode bijhoudt. Er zijn veel voordelen voor het gebruiken van versiebeheer, zo kan je bijvoorbeeld heel makkelijk oudere versies terughalen, nieuwe versies met oude versies vergelijken, zien wie er voor het laatst iets heeft aangepast aan het project etc. Er zijn verschillende soorten versiebeheer, maar ik ga een Distributed Version Control Systems (DVCS's) gebruiken. In een DVCS kun je niet alleen de laatste veranderingen bekijken, maar kan je de geschiedenis van de hele repository terughalen. Mocht een server uitvallen, kan elk van de client-repository's naar de server worden gekopieerd om deze te herstellen. Elke kloon is eigenlijk een volledige back-up van alle data.

![image](https://user-images.githubusercontent.com/54938035/158682664-b5389c0d-e1f2-45a5-9cce-6dca1f765924.png)

## Hoe wil ik versiebeheer gaan aanpakken?
Ik wil gebruik gaan maken van een DVCS, en dan in het specifiek Git(hub). Dit is het programma wat in het bedrijfsleven erg bekend is en vaak gebruikt wordt, en ook in de lessen gaan we veel met Git en Github aan de slag. Het commiten en pushen van bestanden ga ik allemaal via de commandline doen, omdat ik denk dat ik op die manier het snelste leer om te gaan met version control. Ik ben niet van plan om gebruik te maken van branches, aangezien dit eerste deel van het project individueel is. Alle code die gewijzigd wordt, vindt plaats op mijn computer en verder nergens anders. Hierdoor zal ik denk ik geen conflicten tegen komen bij het pushen naar de mainbranch. Tijdens het tweede deel van het project, als we met een team aan de slag gaan, lijkt het me wel erg handig om met branches te gaan werken zodat mogelijke fouten niet meteen op de mainbranch worden uitgevoerd.


## Onderzoek Git commit berichten
Ik heb de gitstrategie die geschreven is door [Chris Beams](https://cbea.ms/git-commit/) onderzocht. Door dit onderzoek kwam ik erachter dat Chris Beams zeven hoofdregels heeft opgezet, om het schrijven van commit messages zo gestructureerd en overzichtelijk mogelijk te houden. De zeven regels van Chris Beams zijn:
1. Scheid het onderwerp van de body met een witregel
1. Beperk de onderwerpregel tot 50 tekens
1. Begin de onderwerpregel met een hoofdletter
1. Beëindig de onderwerpregel niet met een punt
1. Gebruik de gebiedende wijs in de onderwerpregel
1. Maak de body niet langer dan 72 tekens
1. Gebruik de body om uit te leggen wat en waarom in plaats van hoe

## Hoe ga ik het git commit messages schrijven?
De meeste van de regels van Chris Beams wil ik gaan toepassen in het schrijven van mijn git commit berichten. Ik ben niet van plan om in de body's meer informatie te beschrijven, aangezien ik denk dat de aanpassingen die ik maak (zeker in het begin) goed samen te vatten zijn in alleen de onderwerpregel.
Ook wil ik gebruik gaan maken van [gitmoji](https://gitmoji.dev/) bij het schrijven van mijn commitmessages. In een oogopslag kan je dan zien wat de verandering is die is doorgevoerd, en de onderwerpregel erachter dient dan als ondersteuning. Dit zijn de emoji's die ik gebruik en wat ze betekenen:

:fire: Remove code or files.

:bug: Fix a bug.

:sparkles: Introduce new features.

:memo: Add or update documentation.

:lipstick: Add or update the UI and style files.

:tada: Begin a project.

:white_check_mark: Add, update, or pass tests.

:rotating_light: Fix compiler / linter warnings.

:construction: Work in progress.

:see_no_evil: Add or update a .gitignore file.

:package: Add or update compiled files or packages.