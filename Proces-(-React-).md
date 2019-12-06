## Table of contents

1. [Wat is react?](#wat-is-react)
    1. [Gezamelijk Onderzoek](#gezamelijk-onderzoek)
   
2. [Individueel proces](#individueel-proces)
    1. [Wat heb ik geleerd?](#wat-heb-ik-geleerd)
        1. [Beter begrip syntactic sugar Async Await](#beter-begrip-syntactic-sugar-async-await)
        2. [React Router](#react-router)
        3. [Beter begrip van de flow van data in React en compoonents](#beter-begrip-van-de-flow-van-data-in-react-en-components)
        4. [Props & States](#props--states)
3. [Algemene reflectie](#algemene-reflectie)
    1. [Waar liep ik tegenaan?](#waar-liep-ik-tegenaan)
    2. [Waar ben ik trots op?](#waar-ben-ik-trots-op)
    3. [Wat zou ik de volgende keer anders doen](#wat-zou-ik-de-volgende-keer-anders-doen)


## Wat is React?
ReactJS is een component-based Javascript framework. De kracht van Reactjs is dat het een virtual-DOM bijhoudt. Een soort schaduw versie van jouw DOM. Als data dynamisch verandert, dan worden de veranderde componenten vergeleken met de DOM. Dan wordt alleen het component geupdate en niet de rest van de DOM, wat computerkracht scheelt.

### Gezamelijk onderzoek
We zaten in een react groep waarvan er maar weinig framework ervaring hadden. Eerst ging iedereen zelf een beetje onderzoek doen, de eerste 10 minuten. Daarna wees Danny er terecht op dat we beter het onderzoek kunnen opsplitsen zodat we samen sterker staan. Ik ben toen bezig geweest naar het kijken van de architectuur van React. Wat voor model houden zij aan en hoe ziet dat model er uit ten opzichte van bijvoorbeeld een Modal View Controller model.

## Individueel proces

Link naar de algemene [App.js](https://github.com/TomasS666/frontend-applications/blob/master/src/App.js)

### Wat heb ik geleerd? 

#### Beter begrip syntactic sugar Async Await 
Asynchronous Javascript is een mooi en onmisbaar concept als je websites ontwikkelt waar dynamische data in om gaat.
Aan het einde van blok tech had ik wel een beter begrip van Javascript promises, maar ik bleef het lastig vinden. Langzamerhand na het zelf kijken van video's heb ik steeds een beter begrip gekregen van hoe promises werken en hoe je die kunt afhandelen.

Een syntatic laag daarboven op is Async await. Op de achtergrond werkt het in principe nog steeds als een promise, alleen je hoeft niet meer 3/4 .then(_) te schrijven. Wat async await doet is het volgende. Als je in een functie data wilt ophalen dan duurt dat vaak even. 

Als je bijvoorbeeld een request doet naar een database, duurt het vaak wel even voor je een response krijgt. Misschien is dit enkele seconden of zelfs milliseconden, maar de data is er hoe dan ook niet meteen. Als je dus een fetch('') bind aan een variabele en dat de variabele logt, dan is het vaak zo (waarschijnlijk altijd zo) dat je data daar niet aan gekoppeld is, maar dat je de promise opslaat die de fetch terug stuurt. Omdat de fetch een promise returned, kun je gebruik maken van
 ```
.then()
.catch()
.finally() 
```

Maar als je meerdere stappen wilt ondernemen en .then() gaat chainen, dan kan dit best langdradig worden. Daarom is volgens mij ```async await``` in het leven geroepen```. Met het keyword ```async``` kun je een function asynchronous maken. Binnen een functie waarvoor je async zet, kun je await gebruiken. Await kun je voor iets zetten wat je afwacht zoals een fetch. Als je het resultaat vervolgens om wilt zetten naar JSON met de .json() method, moet je die ook weer oppakken in een variabele waarin je dat await. Dat komt omdat .json() ook een promise returned omdat het even kan duren.

### Hoe ik van de query functie een "helper" heb gemaakt
Voor het ophalen en het omzetten van data naar JSON heb ik gebruik gemaakt van de functie van Laurens. Eerst wilde ik dit beter begrijpen en daarna wilde ik deze logica verbeteren en herbruikbaar maken. Het verbeteren heb ik gedaan in de zin van leesbaarheid. Ik heb de async/await syntax toegepast wat ik persoonlijk al een stuk leesbaarder vind. Het heeft alleen even geduurd voordat ik begreep dat een async funtion zelf ook weer een promise returned. Je kunt naar mijn weten dus ook niet direct de uitkomst van een promise binden aan een variabele. Althans, niet in de global scope. In React handel ik dat af in één .then() waarin ik de data set in de state van het component.

Ik heb het proces van het maken van een query en het fetchen van data in een aparte module gestopt die ik in kan laden zodat ik overal queries zou kunnen schrijven en data kan returnen met deze functie. Tot voor kort zag de functie er zo uit:

```javascript

export async function runQuery(url, query){

    let req = fetch(url+"?query="+ encodeURIComponent(query) +"&format=json");
    let response = await req;
    let data = await response.json();
        
    return data;
}

```

**Hoe werkt deze functie?**
Ik heb de functie in een apart Javascript bestand gezet waarin ik de functie ```export ``` zodat ik in de app.js of waar ik de functie ook nodig heb de functie kan importeren. Dat doe ik bijv. op de volgende manier:

```javascript

import { runQuery } from '../helpers/runQuery.js';

```

De functie krijgt twee argumenten mee. De url en de query. Deze wordt omgetoverd tot encoded uri waarnaar we een fetch request kunnen doen. We willen als format json terugkrijgen als response. Dit is overigens niet helemaal wat je terugkrijgt. In theorie krijg je een grote string terug met daarin een JSON structuur, maar daadwerkelijk JSON is het nog niet. Je moet dit weer omtoveren met de ```.json()``` method. De ```.json()``` method kan worden toegepast op body data, de grote string dus die we ontvangen. De method stuurt een promise terug die je ook weer moet afwachten. Daarna stuur ik de data weer terug en kan ik erbij via een ```.then()``` waarin ik verder aan de slag kan met de data.

```javascript
let req = fetch(url+"?query="+ encodeURIComponent(query) +"&format=json");
```

Later bij **functional programming** ben ik **verder gegaan** met het **puur maken** van de **onderliggende functionaliteit** van bovenstaande functie. Er zitten **namelijk** een **aantal stappen** in **deze functie** **voor** een heel **specifieke usecase.** **Functioneel** is het nu **absoluut niet** **omdat** ik en het samenstellen van een query en het fetchen in JSON format etc. doe. Als ik iets **andere data** zou willen **kan** ik dit **niet helemaal hergebruiken.** [Een beschrijving over dat proces kun je hier vinden](https://github.com/TomasS666/functional-programming/wiki/Functional-programming-in-mijn-project).

### React Router
Ik heb **React Router** gebruikt **om verschillende componenten** **in te laden** in de **app.js** op basis van de request die de user doet. Daarvoor heb ik een ```npm package``` gebruikt die het leven een stuk gemakkelijker maakt. Ik moet alleen zeggen dat ik het **uiteindelijk** **niet uitbundig** heb **gebruikt** **omdat ik vast liep met andere dingen** binnen React waar ik later in dit verhaal op terugkom. **Het enige waar ik geen erg in had** was dat het een **statische link de Route kan triggeren,** **maar** dat je een **aantal dingen** moet **wijzigen** en een **dynamische link moet ** **gebruiken** om het **werkend te krijgen op Github Pages.**

#### Het router concept van React vs Nodejs
In mijn hoofd werkte deze ```routes``` nog zoals in bijv. Nodejs. Als er een request binnen komt op een bepaalt pad, dan schotel ik de user een nieuwe pagina voor. Ik was vergeten dat behalve de data, alle componenten dynamisch zijn. Dus worden ook alleen maar de componenten die veranderen, verandert en de rest wordt niet opnieuw ingeladen.

### Beter begrip van de flow van data in React en components
Het moeilijkste onderdeel van react vond ik hoe het dataverkeer loopt tussen verschillende componenten en geneste componenten. Het geven van props aan een component had ik vrij snel door. In mijn geval had ik ```Places.js``` waarin ik loopte over het ```Place.js``` component. In de Places.js haalde ik mijn data op. Deze loop had ik eigenlijk nog verder moeten nesten in een pagina of een ander component. Maar waar ik naartoe wil is dat ik in ```Places.js``` dus props mee kon geven waarin ik data toewees aan de aangemaakte attributen (props) zoals hieronder te zien is.

## Props

```javascript
 const places = this.state.places.map((item, index) => ( 
            <SingleObject
                likechange={ this.likeChange }
                appear={true} 
                title={ item.title.value } 
                key={ index }
                imgPath={ item.img.value }
                liked={ this.state.liked }
            /> 
        ));
```

Op die manier kon ik in ```Place.js``` bij de data komen door het props object te gebruiken ```javascript title={ this.props.title } ```

### States
States behuizen informatie / data die je kunt toevoegen en die iets over de "state" kunnen zeggen van dat specifieke component. Bijvoorbeeld of een product wel of niet op voorraad is. Dan zou je in een product component een state kunnen zetten waarin je zegt dat het product standaard op voorraad is en als er dan uit externe data blijkt dat het product is uitverkocht, dan veranderd de state naar "uitverkocht".

### Component loops
In Places.js loop ik over het Place.js component heen. De manier waarop ik dat ging doen was mijn grootste vraag. Wat is gebruikelijk? Je kunt er overheen loopen met een for loop, maar stel voor dat je alleen één item wilt laten zien en dan de volgende uit één array zou willen renderen, dan kun je dat niet doen met een for loop zoals in het voorbeeld hieronder

```javascript 

for(places in this.state.places){
    <SingleObject
        likechange={ place.likeChange }
        appear={true} 
        title={ place.title.value } 
        imgPath={ item.img.value }
        liked={ this.state.liked }
    /> 
}

```
Problemen met de for loop in dit geval:
Allereerst loop je nu alleen over alle objecten heen, wat niet helemaal het gewenste resultaat is.
Ik wil namelijk dat er maar één item te zien is.
Nog een iets moois wat ```javascript .map()```


```javascript

 const places = this.state.places.map((item, index) => ( 
            <SingleObject
                likechange={ this.likeChange }
                appear={true} 
                title={ item.title.value } 
                key={ index }
                imgPath={ item.img.value }
                liked={ this.state.liked }
            /> 
        ));


```

Daarom heb ik de .map() method gebruikt op de array waarin de data zit. Daarmee loop ik over alle items heen en plaats ik de data als props in een component. Dit stuurt weer een nieuwe array terug, daarom kan ik daarmee doen wat ik wil. Dat is reden waarom ik nu het resultaat van die map buiten de render plaats. Omdat ik dan vervolgens in de render één item ophaal uit die array en op een bepaalde event verander ik dan de index naar het item wat ik vervolgens wil ophalen.

### GitHub pages deployment
Op een goed moment was het tijd om ook het deployment gedeelte te regelen. Want ik voelde al aan dat dit waarschijnlijk niet in één keer goed zou gaan. En ik zat er helaas niet naast. Ik wilde bij Github pages deployen omdat mij dat de meest gangbare optie leek. Dat kwam omdat meerdere dat gingen proberen en Laurens dat ook een goede optie vond en omdat ik de week ervoor met Heroku wat gedoe had. Daarom dacht ik, laat ik het advies maar opvolgen.

Deployment via Github pages was lastiger dan gedacht, ik begon met het volgen van een tutorial en daarna een paar andere. Het kwam erop neer dat het op een aantal manieren kon. Ik ben uiteindelijk gegaan voor de losse branch waarop ik mijn github pages aangooi. Omdat ik mijn build files netjes gescheiden wilde houden (wat overigens niet is gelukt door een stomme eigen fout gedurende het deployment proces). Maar goed, volgens de tutorial had ik de npm package ```gh-pages``` nodig. Deze maakt automatisch een branch aan op mijn github op het moment dat ik het command ``` npm run build ``` run, dan wordt er een build van mijn bestanden gemaakt en gepusht naar de branch ```gh-pages```. Vervolgens kan ik in mijn instellingen van Github aangeven dat Github pages wordt geactiveerd op die specifieke branch.

#### Wat ging er dan mis?
Ik kreeg keer op keer kreeg ik de content wel terug op mijn home-page. Maar zodra ik naar de places pagina ging, kreeg ik een 404 of leeg beeld. Ik heb alles geprobeerd en niets wilde werken. Ik heb uren lang met Ramon geprobeerd het te fixen en uiteindelijk bleek het dus te liggen aan mijn routing. Ik had namelijk een statische link in het menu gezet. Bijv. ```<a href="/places"/>``` dat werkt dus leuk lokaal, maar die vlieger gaat niet op op het moment dat je het op Github-pages zet. Dan klopt het pad niet meer en dan gaat alles uiteraard stuk.


