# Proces

## Iteracties
Tijdens mijn project heb meerdere stukken code gerefactored of iteratieslagen gemaakt. De grootste iteratieslag is die van D3. Voor het college over react + D3 had ik al een begin gemaakt aan de D3 integratie. Dit heb ik uit mijn hoofd gedaan, hoe ik het logisch vond.

```js
dataSet.map((dataRow, index) => {
   <circle key={index} cy={…} cx={…} />
});
```

Met de bovenstaande code kreeg ik het wel werkend maar gaf ik alle “kracht” aan React waardoor ik met mijn verdere features zoals tooltips en filters complicaties kreeg. Dit heb ik moeten omschrijven naar een useEffect.<br>

Ik heb een groot deel van mijn oude D3 code letterlijk kunnen kopiëren en plakken. Omdat React en D3 beide de DOM willen manipuleren zal je hier omheen moeten werken. In mijn applicatie krijg React alle “power” behalve binnen 2 componenten. In deze componenten staat nu mijn D3 code.

```js
  useEffect(() => {
    BuildPathsToMap(mapData);

   function BuildPathsToMap(data) {
     …
   }
});

```
<br><br><br>
Een andere grote iteratieslag heb ik gemaakt om van classes over te gaan op hooks. Hiervoor had ik meerder redenen.
- “This” was al onoverzichtelijk / onbegrijpelijk in een kleine scope, laat staan als ik straks een grotere applicatie heb.
- In plaats van lifecycle methods kon ik hier gewoon useEffect() gebruiken.
- Hooks syntax is begrijpelijker

Een function component (hooks) ziet er zo uit:

```js
function FunctionComponent({props}) {
  return (
     <h1>Hallo  function component</> 
  );
}

export default FunctionComponent;

``` 

En een Class component ziet er zo uit: 

```js
class ClassComponent extends React.Component {
  render() {
     <h1>Hallo  class component</> 
  }
}

``` 


## Hoe is dit verlopen?
Voordat het vak Front-end applications begon keek ik erg uit naar het werken met een framework. Ik kon niet wachten op deze twee weken. Dit viel even vies tegen…
<br><br>
Na het maken van een plan (concept) en het onderzoeken naar het best geschikte framework ben ik begonnen met het installeren van React. Dit heb ik gedaan met behulp van create-react-app. So far, so good ik had een applicatie en was klaar om te beginnen. Voor ik begon heb ik meerdere video’s en artikelen bekeken over de understanding van React, hooks, componenten, state en JSX. De basics lukte allemaal prima, het opzetten van componenten, basic javascript functies toevoegen, enz. Als snel wilde ik gebruik maken van states, dat ging een stuk lastiger dan verwacht. Ik snapte het principe en ik snapte de code van anderen maar wanneer ik dit zelf moest toepassen lukte het allemaal niet. 
<br><br>
Aan het eind van week 1 had ik bijna mijn hele FE Data app omgezet naar react, behalve de D3 code. Ik begon het beter en beter te begrijpen. Ik had weer hoop. En toen kwam D3… Uiteindelijk was het allemaal niet zo ingewikkeld maar ik had (voor mij) onverklaarbare bugs. Veel van deze bugs heb ik na uren staren en schelden opgelost. Sommige van deze bugs heb ik helemaal niet zelf kunnen oplossen maar heb ik de hulptroepen erbij gehaald.
<br><br>
Als ik nu terugkijk op de afgelopen twee weken ben ik eigenlijk nog niet helemaal tevreden. Ik heb zeker mijn best gedaan en het aantal ingestoken uren liegt er niet om. Toch had ik verwacht dat ik deze weken een super vette app zou neerzetten met gave nieuwe features. Dit was misschien iets te optimistisch. Toch heb ik me weer door een nieuwe uitdaging heen gesleept. 
<br><br>
**Wat zou ik anders gedaan moeten hebben?**<br>
Ik heb eigenlijk een beetje spijt dat ik niet voor Vue gekozen heb. Tijdens de eerste week las ik steeds vaker op internet dat Vue een lagere leercurve heeft en daardoor beter te begrijpen is als eerste framework. 
<br><br>
**Waar ben ik trots op?**<br>
Ondanks dat mijn kennis nog niet geweldig is, heb ik toch binnen twee weken een app geproduceerd met een framework waar ik nog niks van afwist. 