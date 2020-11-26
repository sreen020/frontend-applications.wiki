# Front-end Applications

In dit hoofdstuk ga ik het hebben over hoe ik states, components en de lifecycle van mijn applicatie.

***States***<br>

***Components***<br>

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

