## Woensdag 30 september 2026 – Feedback geven op CSS-layout

Vandaag heb ik feedback gegeven op de layout in CSS. Niet iedereen had dit gedaan, maar ik heb wel naar het werk van anderen gekeken en aangegeven wat er beter kon.

Van Krijn kreeg ik de tip om bij feedback eerst te benoemen wat goed gaat en daarna de verbeterpunten te bespreken. Zo laat je ook zien wat iemand al goed heeft gedaan en gaat het niet alleen over wat er nog moet veranderen. Ik heb deze tip daarna nog niet kunnen toepassen. Bij de volgende feedbacksessie wil ik hier bewust op letten.

## Woensdag 21 oktober 2026 – Eerstejaars helpen bij de WCAG-audit

Vandaag heb ik eerstejaars geholpen tijdens hun WCAG-audit. Ik heb feedback gegeven en uitgelegd hoe ze bepaalde onderdelen konden controleren. Veel studenten hadden het al aardig door. Sommige studenten wisten nog niet wat een skiplink was. Ik heb uitgelegd dat je daarmee bijvoorbeeld direct naar de hoofdinhoud kunt springen, zodat je met het toetsenbord niet eerst door de hele navigatie hoeft. Joost O., de eerstejaarsstudent en niet de docent, begreep ook hoe dit werkte.

Daarnaast heb ik feedback gegeven op hun code. Ik heb ze aangemoedigd om een nieuwe versie vanaf het begin op te bouwen, zodat ze opnieuw nadenken over hun keuzes en niet steeds dezelfde code blijven overnemen. Ook heb ik geholpen met foutmeldingen uit de HTML-validator en vragen over wanneer je een `div` of een `section` gebruikt. Een `section` gebruik je voor een inhoudelijk onderdeel van de pagina, meestal met een eigen kop. Een `div` kun je gebruiken om elementen te groeperen als daar geen passend semantisch element voor is.

### Wat heb ik zelf geleerd?

Ik vond het leuk om te helpen en heb zelf ook iets nieuws geleerd: het CSS-pseudo-element `::details-content`. Hiermee kun je de uitklapbare inhoud van een `<details>`-element apart vormgeven.

Bijvoorbeeld:

```html
<details>
  <summary>Wat is Prologg?</summary>
  <p>Prologg helpt bij het vastleggen van digitaal bewijs.</p>
</details>
```

De `<details>` maakt een onderdeel dat je kunt openen en sluiten. De `<summary>` is de titel die zichtbaar blijft. Als je daarop klikt, verschijnt de tekst in de `<p>`. Dit werkt al met HTML, zonder dat je zelf JavaScript hoeft toe te voegen.

Met deze CSS geef je de uitgeklapte inhoud een eigen vormgeving:

```css
details[open]::details-content {
  padding: 1rem;
  background-color: #eef2ff;
  border-radius: 0.5rem;
}
```

Dit doet de code:

- `details[open]` selecteert een `<details>`-element dat openstaat. De browser voegt het `open`-attribuut automatisch toe wanneer je het opent.
- `::details-content` selecteert het uitklapbare gedeelte, dus de inhoud zonder de `<summary>`.
- `padding: 1rem` geeft ruimte rondom de inhoud.
- `background-color: #eef2ff` geeft het inhoudsvlak een lichtpaarse achtergrond.
- `border-radius: 0.5rem` maakt de hoeken van dat vlak rond.

De titel ‘Wat is Prologg?’ krijgt deze styling dus niet. Alleen het gedeelte dat eronder verschijnt krijgt de achtergrondkleur, ruimte en afgeronde hoeken.

Dit lijkt me handig voor een onderdeel met veelgestelde vragen. Ik heb het nog niet toegepast, maar wil het misschien een keer uitproberen.

Bron: [MDN – ::details-content](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::details-content)

### Hoe vond ik het gaan?

Ik heb ook feedback van de eerstejaars gekregen. Ze zeiden dat ik het goed uitlegde en dat ze er iets aan hadden. Daar was ik blij mee. Door hun vragen moest ik zelf ook nadenken over waarom je bepaalde keuzes maakt in je code.

Het was leuk om te zien waar zij nu tegenaan lopen, want ik herken veel van toen ik zelf eerstejaars was. Misschien was ik toen nog niet even ver met code, maar verder was het ongeveer hetzelfde, haha.