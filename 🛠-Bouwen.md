
<h3> Bouwfase 1 </h3>
Bij het bouwen in deze fase heb ik de bestanden van mijn oude visitekaartje gekopieerd naar verschillende mapjes.Ik heb nieuwe mappen aangemaakt en hier structuur in toegepast. Ik heb de style.css opnieuw gelinkt, omdat deze nu in een andere map zat in vergelijking met de vorige versie. Vervolgens heb ik mijn HTML code in 3 delen opgesplitst. Het overzetten van mijn oude visitekaartje was nog best een uitdaging, omdat deze eerst niet werkte door het JS deel. Dit is uiteindelijk opgelost.

<h3> Bouwfase 2 </h3>
Bij het bouwen in deze fase heb ik de bestanden van mijn oude visitekaartje gekopieerd naar verschillende mapjes.Ik heb nieuwe mappen aangemaakt en hier structuur in toegepast. Ik heb de style.css opnieuw gelinkt, omdat deze nu in een andere map zat in vergelijking met de vorige versie. Vervolgens heb ik mijn HTML code in 3 delen opgesplitst. Het overzetten van mijn oude visitekaartje was nog best een uitdaging, omdat deze eerst niet werkte door het JS deel. Dit is uiteindelijk opgelost.

<h4>HTML</h4>
Ik heb de html geprobeerd netter te maken. Hieronder zie je een voorbeeld van hoe ik de data uit de database gebruik in html. 
<br>
<br>

```html

     <h2 class="name__person">
              <%= member.name %>
                <%= member.prefix %>
                  <%= member.surname %>
            </h2>

```

<h4> CSS </h4>
Ook met de CSS heb ik mijn best gedaan om netjes en DRY te werken. Dit vind ik soms nog wel lastig. Hieronder zie je hoe ik het visitekaartje laat draaien. 
<br>
<br>

```css

.flip-card-container.flip .flip-card {
    transform: rotateY(180deg);
}

```

<h4> JS</h4>
Ik heb geprobeerd om met Javascript het kaartje te laten draaien. Het lukte in het begin niet om het kaartje terug te laten draaien, maar dit heb ik met behulp van een student kunnen oplossen. Hieronder een voorbeeld hoe ik de verschillende kaartjes aanspreek en laat flippen:
<br>
<br>

```js

no.addEventListener("click", function() {
    flipCardContainer.classList.add ("option-3");
    flipCardContainer.classList.add ("flip");
    console.log('NOPE')
});

info.addEventListener("click", function() {
    flipCardContainer.classList.add ("option-2");
    flipCardContainer.classList.add ("flip");

    console.log('INFO')
});

yes.addEventListener("click", function() {
    flipCardContainer.classList.add ("option-1");
    flipCardContainer.classList.add ("flip");

    console.log('YES')
});

```

