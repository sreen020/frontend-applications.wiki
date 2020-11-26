# Cool functions/components

Onderstaande functie in mijn filter functie. Ik geef de data mee vanuit andere componenten en destructure dat hier in de SelectYear function.
<br><br>
Ik maak een lege array waar straks alle jaren in worden gepushed.
<br><br>
Ik map door de objecten en haal de datum eruit. De datum staat als YYYMMDD in de dataset deze slice ik waardoor ik alleen het jaar krijg. De objecten zonder datum filter ik hieruit. In de array staan nu 14.000 jaren, maar ik wil elk jaar er maar 1 keer in hebben. In de volgende functie maak ik een functie waardoor alleen unieke values bestaand blijven.
<br><br>
Deze roep ik aan en sorteer ik op juiste volgorde.
<br><br>
In de functie filterResults filter ik door alle objecten en neem ik alleen de objecten mee waarbij het jaar gelijk is aan het geselecteerde jaar. 
<br><br>
Uiteindelijk maar ik een button voor ieder uniek jaar waarmee je kan filteren. Door setSelectedYears(filteredYears); te gebruiken zorg ik ervoor dat de state van de map wordt aangepast en dus de points op de map verschijnen.
<br>
```js
function SelectYear({ allYears, setSelectedYears }) {
  let arrayWithAllYears = [];

  allYears.map((selectYear, index) => {
    return arrayWithAllYears.push(
      selectYear.startdatesellingpoint
        ? selectYear.startdatesellingpoint.slice(0, 4)
        : null
    );
  });

  const makeArrUnique = (value, index, self) => {
    if (value != null) {
      return self.indexOf(value) === index;
    }
  };
  const filteredUniqueYears = arrayWithAllYears.filter(makeArrUnique);
  filteredUniqueYears.sort(d3.ascending);

  // this function filters trough all objects and returns the objects with the selected year
  const filterResults = (uniqueYear) => (e) => {
    const filteredYears = allYears.filter((chosenYear) =>
      chosenYear.startdatesellingpoint
        ? chosenYear.startdatesellingpoint.slice(0, 4) === uniqueYear
        : null
    );
    setSelectedYears(filteredYears);
  };

  function resetState() {
    setSelectedYears(allYears);
  }

  function filterYears() {
    const showFilterBtns = filteredUniqueYears.map((uniqueYear, index) => {
      return (
        <button onClick={filterResults(uniqueYear)} key={index}>
          {uniqueYear}
        </button>
      );
    });
    return showFilterBtns;
  }

```


***


Deze functie heb ik zelf(zonder resources) geschreven. Wanneer deze functie werkte kreeg ik toch een beetje een euforisch gevoel. Ik filter aan de rechterkant van mijn scherm op het aantal jaren. Later dacht ik ook een feature die informatie kan laten zien per specifiek jaar. Het probleem was dat ik nergens opsla op welk jaar hij gefilterd is.
<br><br>
Wanneer er gefilterd wordt kijk ik naar de gefilterde objecten. Ik selecteer het unieke jaar en zet deze in filteredUniqueYears. Wanneer er niet gefilterd is staan hier meerdere values in, wanneer er wel gefilterd is maar 1. Wanneer er maar 1 value in deze array zit laat hij de informatie zien van het gefilterde jaar.

```js
  const makeArrUnique = (value, index, self) => {
    if (value != null) {
      return self.indexOf(value) === index;
    }
  };

  const filteredUniqueYears = arrayForSelectedYears.filter(makeArrUnique);

  if (filteredUniqueYears.length === 1) {
    return (
      <div className="information-container">
        <p>{data[filteredUniqueYears]}</p>
      </div>
    );
  } else {
    return (
      <div className="information-container">
        <p>Selecteer een jaar voor verdere informatie</p>
      </div>
    );
  }
```


