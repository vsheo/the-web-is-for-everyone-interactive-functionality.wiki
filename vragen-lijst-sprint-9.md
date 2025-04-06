Lerend vermogen

0 punt: ik ben hier nog niet aan toegekomen
1 punt: Ik heb hiermee geëxperimenteerd, maar ik weet nog niet goed wat dit is
2 punt: ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen
3 punt: i got this

Vragenlijst

1.Ik kan uitleggen wat NodeJS is en waarvoor het gebruikt wordt
NodeJS is API waarmee we javascript op de server kunnen uitvoeren
2 punten

2.Ik weet wat het doel van package.json isen heb hier aanpassingen ingemaakt
package.json wordt gebruikt om dependencies te installeren zoals node, liquid en express
2 punten

3.Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js
Ik heb npm packages geïnstalleerd met “npm install” en ik gebruik het om mijn localhost op te starten met “npm start”
3 punten

4.Ik kan met commando’s in de terminal een Node JS project stoppen en starten
Met “npm start” start ik mijn server op en met “ctrl + c” stop ik de server
3 punten

5.Ik weet waarom ik mijn Node JS project regelmatig moet herstarten en kan dit uitleggen
NodeJS moet ik opnieuw opstarten als ik iets in server.js verander. Maar als ik in liquid, css of client side javascript verander dan hoef ik alleen de pagina te refreshen
3 punten

6.Ik heb een strategie voor debuggen in Node JS
Om te kijken als mijn fetch url de data goed ophaalt, geef ik het in een route direct door aan liquid. In liquid gebruik ik {{ data | json }} om te kijken welke data ik uit server.js op de pagina krijg
2 punten

7.Ik kan uitleggen wat Express.js doet en waarom het nodig is om met NodeJS een website te bouwen
Express gebruik ik in serverjs file aan te geven hoe mijn website moet inladen. Ik geef aan waar express mijn css, javascript en images kan vinden.
En daarna maak ik meerdere routes voor webpagina’s en geef ik data mee aan die pagina’s
Als er data van de website naar de server moet gaan dan geef ik dat ook aan met express
2 punten

8.Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken
Ik weet wat routes zijn ik kan zelf ook post en get routes aanmaken
https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L29-L91
3 punten

9.Ik weet wat request en response argumenten zijn in een functie voor het laden van data
Request is de vraag/informatie die vanuit de client website naar de server wordt verstuurd.
Response is het antwoord die de server terug stuurd naar de client
Dit is een voorbeeld van request: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L33
Dit is de response
https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L44
1 punt

10.Ik heb gebruik gemaakt van een request parameter om specifieke data te laden
Dit heb ik gedaan door te filteren in mijn fetch URL
Voorbeeld: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L100
2 punten
 
11.Ik kan uitleggen wat Liquid doet en waarom het nodig is om met Express.js een website te maken
Met liquid is het mogelijk om dynamisch HTML te genereren door data vanuit de server in de HTML in te voegen. Met liquid kan je ook elementen herhalen, of vergelijkingen maken.
Voorbeeld van een vergelijking: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/views/partials/article-gift.liquid#L6-L13
Voorbeeld van een herhaling: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/views/partials/container-gift.liquid#L4-L6
3 punten

12.Ik weet hoe ik data naar Liquid verstuur om dit te gebruiken bij het renderen van een pagina
Dit kan ik doen ik liquid wanneer ik een route aan maak. Voorbeeld, hier geef ik de data van bookmark lijsten mee aan de pagina: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L162-L172
3 punten

13.Ik Weet Hoe ik Liquid filters toe kan passen en waar ik kan vinden hoe die werken
Op deze pagina kan je vinden hoe liquid filters werken: https://shopify.dev/docs/api/liquid/filters
Ik weet hoe ik liquid filters kan toepassen en waar ik meer informatie hierover kan vinden
Voor nu heb ik alleen gewerkt met {{ data | json }}
1 punt

14.Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een Liquid view
Dit heb ik meerdere keren gedaan, voorbeeld: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L175-L202
3 punten

15.Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een Liquid view om HTML te renderen
Een for each loop wordt gebruikt om data van uit JSON in de HTML te renderen
Voorbeeld, hier is een loop die de html 4 keren herhaald: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/views/details.liquid#L51-L58
3 punten

16.Ik kan in Liquid een controle maken waarmee de avatar niet getoond wordt als deze niet in whois.fdnd.nl is ingevuld
Dit kan je doen door een if statement te gebruiken, als de data er is wordt het getoont, is het er niet, dan wordt het weggelaten
3 punten

17.Ik heb een strategie voor debuggen in Liquid
Mijn strategie is door {{ data| json }} te gebruiken om te kijken wat ik uit server.js krijg. Soms heb ik nog alleen een for loop nodig, maar soms krijg ik geen data omdat ik het niet meegeef aan de pagina of omdat mn fetch url een fouts heeft.
1 punt
 
18.Ik kan data fetchen uit een REST API
Dit doe ik door een fetch te doen naar de server, en de response te parsen naar json
https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L33-L34
2 punten

19.Ik snap het verschil tussen HTTP requests van de methodes GETenPOST
GET is een HTTP-methode die wordt gebruikt om gegevens op te halen van de server.
POST is een HTTP-methode die wordt gebruikt om gegevens naar de server te sturen
3 punten

20.Ik kan data uit een REST API filteren of sorteren
Dit heb ik gedaan bij het maken van de fetch URL
https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L37
Deze url is gefilterd op user 2, dat is mijn lijst in de database
2 punten

21.Ik snap wat het async keyword doet in JavaScript code
async maakt het mogelijk om await te gebruiken, zodat Javascript wacht totdat iets klaar is voordat het verder gaat.
1 punt
22.Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON
Bij try probeert js de code uit te voeren, als er een fout optreed dan kan je bij catch iets laten gebeuren zoals de error weergeven in de console
3 punten
 
23.Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten
Client side js gebeurt in de browser, en server side js gebeurt op de server.
3 punten

24.Ik kan formulier data die is gePOST opslaan in een variabele op de server en gebruiken bij het renderen van een pagina
Ik weet hoe ik met server.js de data kan posten in de database
Data posten: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L76-L85
Geposte data renderen: https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/views/bk-lijst.liquid#L3-L10
2 punten

25.Ik kan formulier data die is gePOST door middel van een POST of PATCH HTTP request opslaan in de REST API
Ik kan het met een post request opslaan
https://github.com/vsheo/the-web-is-for-everyone-interactive-functionality/blob/005d8b2df4d24cbee6be52229fbc5d62f4dba3fb/server.js#L144-L153
1 punt

Totaal: 57 punten

