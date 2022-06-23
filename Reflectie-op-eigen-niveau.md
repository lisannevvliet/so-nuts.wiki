*Aan het eind van het project reflecteer je systematisch op je werk en het proces. Aan de hand van de vak-rubrics schrijf je welke vakken wel of niet aan bod zijn gekomen en waarom. Zo krijg je een goed beeld van je eigen niveau, mogelijke aandachtspunten in techniek, interactie en/of aspecten van het design-proces waar je je nog op kan verbeteren.*

# Farrahton
...

# Lisanne
Tijdens de Meesterproef heb ik veel van de technieken die ik geleerd heb tijdens de minor kunnen toepassen. Enkele functies, zoals zelf een database opzetten in Supabase en deze gebruiken, heb ik mijzelf aangeleerd tijdens dit project. In de onderstaande alinea's heb ik beschreven welke vakken wel of niet aan bod zijn gekomen en waarom. Voor een uitgebreidere onderbouwing van de functies die ik heb geïmplementeerd en de keuzes die ik hierin heb gemaakt, verwijs ik u graag door naar mijn [Product Biografie](https://github.com/lisannevvliet/so-nuts/wiki/Product-Biografie#lisanne).

## Web App From Scratch
Tijdens WAFS heb ik voor het eerst geleerd om JavaScript te schrijven, en deze vaardigheid heb ik veelzijdig kunnen toepassen in het project. Daarnaast heb ik modules toegepast. Voorheen maakte ik altijd gebruik van float, maar tijdens WAFS werd mij dit streng afgeleerd. In plaats daarvan moest ik flexbox leren, wat uiterst handig bleek en ik dan ook heb geïmplementeerd in alle pagina's. States kwamen ook aan bod tijdens dit vak, en in onze doelenpagina is een empty state verwerkt. Het werken met een API was voor mij niet nieuw, omdat ik dit al tijdens het themasemester Mobile Development had gedaan, maar hoe dit moet met een website wist ik nog niet.

## CSS to the Rescue
Alhoewel de opdracht van CSSttR niet meteen op het project lijkt, zijn er toch een aantal punten die ik heb meegenomen hierin. Zo heb ik geen ID's en classes gebruikt als het ook mogelijk en schaalbaar was om een element met een selector aan te spreken. Daarnaast heb ik CSS-selectoren gebruikt in de query selectors om bijvoorbeeld alle aangevinkte checkboxes op te halen. Dat er zoveel mogelijk is met selectoren had ik zonder dit vak nooit geweten.

## Progressive Web Apps
Van PWA heb ik echt ontzettend veel geleerd en kunnen toepassen tijdens dit project. Zo is het gedeployed op Heroku, is het grondig gedocumenteerd (dat leerde ik bij dit vak pas écht, omdat er geen eindgesprek was), wordt het meerendeel van de JavaScript server-side uitgevoerd, is er gebruik gemaakt van een templating engine: Handlebars, draait er een service worker en zijn er allerlei enhancements geïmplementeerd. Tijdens dit project heb ik de service worker nog complexer gemaakt, door zelf een caching strategie te schrijven. Het gaat nu in de volgorde: opgevraagde HTML van de webserver, opgevraagde HTML van de dynamic-cache, offline pagina van de core-cache. Alle ondersteunende bestanden (CSS, JavaScript, afbeeldingen en lettertypes) worden vanuit de core-cache geserveerd, om het netwerkverkeer te verminderen. Ook het uitvoeren van een server-side API-request en het werken met Node.js packages heb ik geleerd tijdens PWA en geïmplementeerd tijdens dit project.

## Browser Technologies
Het basisprincipe van BT heb ik toegepast in het project: zoveel mogelijk doen met enkel HTML. Door de pagina's server-side te renderen, is de inhoud en werking van het project niet primair afhankelijk van client-side JavaScript. Voor de service worker en dynamic view height in CSS heb ik feature detection gebruikt.

## Real-Time Web
Tijdens het project heb ik weinig kunnen toepassen uit RTW, omdat het simpelweg niet nodig was. Er waren geen pagina's waarop real-time data een aanvulling was op wat we al hadden, want anders had ik graag nog even met sockets gespeeld.

## Human Centered Design
Het belangrijkste onderdeel van HCD was de communicatie met de persoon. Bij dit project hadden wij wekelijkse meetings met Winnie een technische docent en een ontwerper docent, die ons feedback gaven. Het was aan ons om te beslissen of wij dit gingen implementeren of niet. Daarnaast heb ik voor dit project hetzelfde gedaan als bij HCD: elke week de voortgang in een nieuwe branch zetten en pushen naar Heroku.