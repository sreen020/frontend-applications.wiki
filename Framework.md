# Frameworks

Aan het begin van deze 2 weken hebben wij de opdracht gekregen om met een framework te werken, dit klinkt erg vet maar waar begin je? Allereerst ben ik begonnen met het vergelijken van frameworks. Dit heb ik gedaan door meerdere artikelen te lezen waarin verschillende developers hun mening geven over “het beste framework”. Ik heb een lijst gemaakt met voor mij potentiële frameworks:
1. React 
2. Vue 
3. Angular
4. Svelte 

De helft hiervan viel al snel af. Angular lijkt me vet om te leren maar heeft een hoge leer curve. Voor deze 2 weken lijkt dit me iets te uitdagend. Svelte is nieuw en up-comming, dit spreekt mij erg aan. Toch heb ik Svelte snel van mijn lijst verwijderd omdat ik mijzelf zie als een beginnend programmeur en veel zal terugvallen op de documentatie en artikelen op internet. Dit is bij Svelte nog een beetje karig.

Uiteindelijk hou ik React en Vue over, deze twee frameworks komen redelijk overeen. 

<table>
  <tr>
    <td>![](https://github.com/sreen020/frontend-data/blob/main/githubIMG/react.svg)</td>
    <td>![](https://github.com/sreen020/frontend-data/blob/main/githubIMG/react.svg)</td>
  </tr>
</table>

**React VS Vue**<br>

Vue en React zijn allebei “lightweight” en open-source frameworks die gebruikt worden om complexe apps te bouwen. Beide gebruiken ze dingen als components, two-way data binding en een virtuele DOM. Over de laatste jaren zijn ze beiden in populariteit gestegen. 

Zoals ik al eerder vertelde, is het voor mij belangrijk of er een goede documentatie is en of je er genoeg support over kan vinden. Na het bekijken van beide documentaties kwam ik er achter dat beide frameworks juist beschreven stond. Vue zelfs iets beter dan React. Ook heb ik gekeken naar aantal questions op Stackoverflow.

React = 231.000 questions op Stackoverflow
Vue = 78k questions op Stackoverflow

***React***<br>
React heeft verschillende manieren om componenten te definiëren. De meer moderne is om function components te schrijven (hooks) ipv. class components. Dat houdt in dat je een component maakt door simpelweg een JavaScript functie te schrijven.

React gebruikt JSX, een variant op JavaScript die het geschikt maakt om HTML markup met dynamische JS code te combineren. Ook CSS wordt vaak met JS gegenereerd, waardoor het misschien ondertrouwd gaat voelen.

***Vue***<br>
In Vue zal je componenten vooral schrijven met gebruik van “Single File Components”. Dat is een enkel bestand waarin 3 afzonderlijke delen los van elkaar te herkennen zijn: een <template> voor de HTML markup (met wat toevoegingen voor bv. dynamische data en loops), <script> voor al je JavaScript (bijvoorbeeld dynamische data en interactie), en optioneel <style> voor CSS (of Sass / Scss). Dit nodigt het automatisch uit tot een nette scheiding van structuur, gedrag en vorm.

Uiteindelijk heb ik toch gekozen om te werken met React omdat dit mij meer aanspreek. Dit komt vooral omdat ik uiteindelijk iets wil gaan doen met React Native. Dit is een extensie van React om native applicaties te ontwikkelen.