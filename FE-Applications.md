# Front-end Applications

In dit hoofdstuk ga ik het hebben over hoe ik states, components en de lifecycle van mijn applicatie.

***States***<br>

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

[FOTO]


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

