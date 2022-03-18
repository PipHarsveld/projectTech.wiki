# Component
De app Dinder is grofweg opgebouwd uit 3 onderdelen. Ik heb de content geschreven door middel van HTML. Voor de styling van de app heb ik CSS gebruikt. Verder heb ik nog JavaScript gebruikt om een api toe te voegen. Hier wilde ik ook graag progressive enhancement toevoegen door middel van een card swiping functie, maar dit is mij helaas tot nu toe nog niet gelukt.

## HTML
In mijn html heb ik gebruik gemaakt van de templating engine Handlebars. Om het zo effectief en overzichtelijk mogelijk te maken heb ik gebruik gemaakt van partials voor mijn header. Op de plaats van de header in home.handlebars wordt dan het bestand header.handlebars ingeladen.

**home.handlebars**

![image](https://user-images.githubusercontent.com/54938035/159036982-681062f9-2186-4efc-a83f-8e48aad24cb4.png)

**header.handlebars**

![image](https://user-images.githubusercontent.com/54938035/159037285-5214088c-545d-4d20-ad13-0f7d5817d267.png)

## CSS
In mijn CSS heb ik gebruik gemaakt van variabelen, zodat ik eenvoudig dezelfde stijl op meerdere plekken kan gebruiken en ik heel snel de stijl voor meerdere elementen kan aanpassen, zonder dat ik dat per element hoef aan te passen.

![image](https://user-images.githubusercontent.com/54938035/159037517-ba2d8c78-a431-4e03-9d1e-a65499690be4.png)

Verder hou ik mijn code overzichtelijk door de styling per onderdeel te doen en daar een groot commentblok boven te plaatsen. Zo kan ik in één keer zien waar ik bepaalde styling heb staan.

![image](https://user-images.githubusercontent.com/54938035/159037808-e2c98024-61c9-4221-bf0e-f8a75557eb3c.png)