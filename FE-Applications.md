# Front-end Applications

In dit hoofdstuk ga ik het hebben over hoe ik states, components en de lifecycle van mijn applicatie.

## States
In React betekend state de manier waarop een component zich moet renderen of gedragen. Hierdoor kunnen componenten dynamisch en interactief worden. In het onderstaande stuk tekst wordt er op een dummy manier uitgelegd wat state is. Ik heb tijdens het ontwikkelen van dit project meerdere keren terug gedacht aan dit artikel.(https://thinkster.io/tutorials/understanding-react-state)

“That’s right — the temperature! Now, let's go one level deeper: what is “temperature”? The answer is that it’s a measurement of thermal energy — the key word for us being measurement, because that implies it is tracked with a known value (any number between absolute zero and absolute hot).
If you think about it, that’s kind of incredible. If you can change the value on a thermometer, that means you have the ability to put a piece of matter into a different state. With water, simply put it in your freezer (below 32F) and its state will change from liquid to a solid.”

In mijn project heb ik meerdere states gebruikt, deze heb ik zo neergezet:

```js
  const [loaded, setLoaded] = useState(false);
  const [selectedYears, setSelectedYears] = useState(null);
  const [allYears, setAllYears] = useState(null);
  const [mapData, setMapData] = useState(null);
  const [plotPoints, setPlotPoints] = useState(null);
  const [zeroState, setZeroState] = useState(null);
```

Door het aanpassen van de setTestState verandert de manier van renderen of gedragen van testState. Wanneer ik een state wil gebruiken of aanpassen binnen een bepaald component kan ik dit meegeven dmv: 
```js
<Component testState={testState} setTestState={setTestState} />
```

**Loaded**<br>
Hier wordt de state van het loading screen veranderd. Ik check hier of het laden klaar is. Wanneer dit (nog) niet het geval is, wordt het laadscherm getoond. Wanneer alle data binnen is gehaald wordt de state aangepast en dus het laadscherm weggehaald.
```js
  } else if (!loaded) {
    return <div className="loadingScreen">Loading...</div>;
  } else {
    return null;
  }
```
**AllYears**<br>
Dit is de data waarin de parkeerautomaten staan van alle jaren.

**selectedYears**<br>
Hier wordt er geregistreerd op welk jaar de gebruiker wilt filteren. De allYears data wordt hier gefilterd. Deze data is weer te gebruiken om de punten op de kaart te plotten.

**mapData**<br>
Hier wordt de data binnengehaald waarmee de kaart van Nederland wordt gebouwd.


## Components

Componenten zijn individuele stukjes code die herbruikbaar zijn. Ze lijken op functies maar een component returned HTML via een reder functie. React heeft 2 soorten componenten: class componenten en function componenten. In mijn project heb ik gebruik gemaakt van function components omdat dit sinds eerdere updates erg is verbeterd en de syntax lijkt op normale JS functies. Een function component ziet er zo uit:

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

Je kan componenten in elkaar nesten. In mijn project heb ik meerdere componenten gemaakt, elk component doet zijn eigen ding en kan herbruikt worden. Dit is mijn nesting tree van componenten:

```
<App>
   <ZeroState />

   <Aside>
      <SelectYear />
   <Aside />

   <InformationBox>
      <InformationFilter />
   <InformationBox />

   <Map>
      <CreateMap />
      <PlotPointsOnMap />
   <Map />
<App />

``` 

## Lifecycle

Wanneer een component wordt gerenderd gaat hij door verschillende fases voordat hij in de DOM verschijnt. De reis door deze fases heet de lifecycle. Je hebt vier fases: mounting, updating, unmounting en error handling fase. 

***Mounting fase***<br>
Het mounten van een component betekend het laten zien van dit component in de DOM. We bedoelen hiermee alleen de ***eerste keer*** dat dit component in de DOM verschijnt. Dit is de eerste fase uit de lifecycle.

***Updating fase***<br>
Wanneer je een component update dmv bijvoorbeeld state of props gaat deze door de update fase. Hier kan er een nieuwe waarde aan gegeven worden, de data aangepast worden en nog veel meer.

***Unmounting fase***<br>
Dit is de fase waar het component de DOM verlaat.

***Error handling fase***<br>
Wanneer de code niet wordt gerunned of er zit een bug is de code kan het component in de error handling fase komen.<br>

Wanneer een component niet wordt geüpdate, blijft hij hetzelfde als in de mounting fase.

![](https://github.com/sreen020/frontend-data/blob/main/githubIMG/wiki_1.png)


Elke fase hebben ieder hun eigen methodes:<br>

**Mounting lifecycle methods**
- constructor
- getDerivedStateFromProps
- Render
- componentDidMount

**Update lifecycle methods**
- getDerivedStateFromProps
- shouldComponentUpdate
- render
- getSnapshotBeforeUpdate
- componentDidUpdate

**Unmounting lifecycle method**
- componentWillUnmount

**Error handling lifecycle methods**
- getDerivedStateFromError
- componentDidCatch

