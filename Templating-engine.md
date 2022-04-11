# Welke Templating Engine ga ik gebruiken?
Voor dit project is het de bedoeling dat ik de applicatie bouw door middel van een <br>
templating engine. Hiervoor zijn een aantal opties en hieronder ga ik kort langs een <br>
enkele opties. De leraar, Janno, had een duidelijke voorkeur voor Handlebars, en dit <br>
heeft deels meegespeeld in mijn beslissing maar ik wilde ook zelf enig onderzoek doen <br>
naar de engines om voor mezelf te bepalen wat het beste is voor mijn specifieke case.<br>

## Mijn selectie
Met een engine komt een speciale taal waar in je je pagina's moet bouwen, deze 3 engines<br>
komen het meeste overeen met de normale html die we kennen. Hieronder ga ik deze 3 engines <br>
verder uit elkaar trekken om een duidelijke keuze te maken.

### EJS 
EJS is een eenvoudige templating engine met een duidelijke herkenbare taal waarmee je makkelijk <br>
pagina's op kan bouwen. Het installeren van de engine lijkt me simpel, maar toch gaat mijn keus <br>
meer naar een andere engine.<br>
[Bron 1 - EJS](https://ejs.co)

### PUG
Toen ik ging zoeken over PUG vond ik de engine niet zo logisch als dat ik bij handelbars zag.<br>
Hij is opzicht wel makkelijk te downloaden denk ik maar ik denk niet dat ik het lekkerst overweg <br>
ga met deze engine op de langere termijn.<br> 
[Bron 2 - PUG](https://pugjs.org/api/getting-started.html)

### Handlebars
Deze templating engine heb uiteindelijk gekozen, specifiek express-handlebars.<br>
Toen ik onderzoek deed naar de engine leek mij deze het meest logisch met schrijven <br>
en leek mij het lekkerste werken.<br>
Wel werd gezegd door andere leraren dat het downloaden en configureren iets gecompliceerder<br>
zou zijn in vergelijken tot bijvoorbeeld bovenstaande EJS. <br>

Toch vond ik deze persoonlijk wel lekker werken en zoals eerder vermeld sprak Janno een <br>
duidelijke persoonlijke voorkeur voor deze engine uit in de les over dit onderwerp. <br>
Dus dit woog ook een beetje mee.<br>
[Bron 3 - Handlebars](https://handlebarsjs.com/guide/#block-helpers)

### Dus.. nu de volgende stap. 
#### Hoe kan handlebars dit downloaden?

Als je begint zal je eerst het pakketje moeten downloaden via je terminal.<br>

`$ npm install express-handlebars`<br>

Hieronder zie je een stukje van de mappenstructuur die je gaat aanhouden.<br>
In de layouts map, zie je een main.handlebars. Hierin komt er een standaard opbouw die op <br>
elke pagina word laten zien. Deze kan je bijvoorbeeld gebruiken om een template te maken <br>
voor een pagina met een logo en navigatie.<br>
<img width="723" alt="Schermafbeelding 2022-04-11 om 02 42 48" src="https://user-images.githubusercontent.com/55765650/162647669-71a3dbae-7f44-469b-a218-f4d8c54577a0.png"><br>

En in de andere pagina's kan je gewoon content plaatsen die vervolgens onder de template <br>
logo en navigatie worden weer gegeven. Door de body tag in de main kan je zelf aangeven <br>
vanaf waar in de pagina je de content per pagina wil aanpassen. <br>
<img width="730" alt="Schermafbeelding 2022-04-11 om 02 47 52" src="https://user-images.githubusercontent.com/55765650/162648020-f10d7ee9-e40e-46a3-97ac-f4a7399eecaf.png"><br>

Ook is het makkelijk om een site te runnen om hem in het echt te zien.<br>
<img width="726" alt="Schermafbeelding 2022-04-11 om 02 49 12" src="https://user-images.githubusercontent.com/55765650/162648091-c46462ef-6347-40e8-8ac1-bf6f05541a5b.png">


[Bron 4 - Express Handlebars download](https://www.npmjs.com/package/express-handlebars)
