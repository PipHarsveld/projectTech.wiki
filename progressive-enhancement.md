# Progressive enhancement
## What will be done server-side, what will be done client-side?
Als de gebruiker het scherm aanraakt om een card te swipen, wordt er door middel van de eventlisteners Touchstart en Touchmove geregistreerd of de gebruiker naar links of naar rechts swiped. vervolgens wordt er een request naar de server gestuurd, die vervolgens de database gaat updaten. De voorkeur van het geswipete restaurant wordt geupdate naar "like" of "dislike". Vervolgens wordt bij een dislike het restaurant verwijderd uit de stapel en bij een like wordt het restaurant opgeslagen in een lijst met favorieten. Tot slot wordt er een response gestuurd naar de client.

## Are you going to use web API's on the client to enhance the user experience?
Voor Dinder heb ik een API gebruikt om op de homepagina boven de cards met de restaurants een leuke quote te tonen aan de gebruiker. Ik heb hiervoor de [type.fit quotes api](https://type.fit/api/quotes) gebruikt. 

Om deze api te gebruiken op mijn app heb ik eerst alle data uit de url opgeslagen in een response. Vervolgens sla ik de data uit response in json vorm op in de variabele data. Hierna heb ik de plek in de html waar de quote moet komen te staan opgeslagen in de varaibele quote. Nu wordt het ineressant. Ik roep de functie getRandomNumber aan, waar er, zoals de naam al doet vermoedden, een random nummer van 0 tot 1643 (het totaal aantal quotes) gegenereerd wordt. Vervolgens maak ik een variabele quoteText aan, waar ik doormiddel van het random nummer, een random quote uit de lijst met quotes ophaal. Tot slot heb ik de quoteText geplaatst in de html.

![image](https://user-images.githubusercontent.com/54938035/159033654-1be9933f-e2f8-42e8-85ce-2614b07f312f.png)


## What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?
Wanneer de gebruiker JavaScript uitgeschakeld heeft, is er niets aan de hand want de app werkt dan nog volledig. Door de JavaScript is het mogelijk om de cards met de verschillende restaurants naar links en naar rechts te swipen. Dit is een vrij natuurlijke beweging, wat de gebruikerservaring verbeterd. Op het moment dat de JavaScript uitgeschakeld is, kan de gebruiker niet de verschillende cards naar links en naar rechts swipen, maar zal hij de restaurants moeten liken of disliken met de buttons op de card. Iets minder prettig dus, maar nog steeds heel goed bruikbaar!