## Woensdag 30 september 2026 – Feedback geven op CSS-layout

Vandaag heb ik feedback gegeven op de layout in CSS. Niet iedereen had dit gedaan, maar ik heb wel naar het werk van anderen gekeken en aangegeven wat er beter kon.

Van Krijn kreeg ik de tip om bij feedback eerst te benoemen wat goed gaat en daarna de verbeterpunten te bespreken. Zo laat je ook zien wat iemand al goed heeft gedaan en gaat het niet alleen over wat er nog moet veranderen. Ik heb deze tip daarna nog niet kunnen toepassen. Bij de volgende feedbacksessie wil ik hier bewust op letten.

## Woensdag 21 oktober 2026 – Eerstejaars helpen bij de WCAG-audit

Vandaag heb ik eerstejaars geholpen tijdens hun WCAG-audit. Ik heb feedback gegeven en uitgelegd hoe ze bepaalde onderdelen konden controleren. Veel studenten hadden het al aardig door. Sommige studenten wisten nog niet wat een skiplink was. Ik heb uitgelegd dat je daarmee bijvoorbeeld direct naar de hoofdinhoud kunt springen, zodat je met het toetsenbord niet eerst door de hele navigatie hoeft. Joost O., de eerstejaarsstudent en niet de docent, begreep ook hoe dit werkte.

Daarnaast heb ik feedback gegeven op hun code. Ik heb ze aangemoedigd om een nieuwe versie vanaf het begin op te bouwen, zodat ze opnieuw nadenken over hun keuzes en niet steeds dezelfde code blijven overnemen. Ook heb ik geholpen met foutmeldingen uit de HTML-validator en vragen over wanneer je een `div` of een `section` gebruikt. Een `section` gebruik je voor een inhoudelijk onderdeel van de pagina, meestal met een eigen kop. Een `div` kun je gebruiken om elementen te groeperen als daar geen passend semantisch element voor is.

### Wat heb ik zelf geleerd?

Tijdens het helpen heb ik beter leren begrijpen hoe het CSS-pseudo-element `::details-content` werkt. Ik had dit al eerder gebruikt bij mijn FAQ-opdracht om antwoorden vloeiend open en dicht te laten klappen. Ik kende de techniek dus al, maar begrijp nu beter welk gedeelte je ermee selecteert en hoe je dat apart kunt vormgeven.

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

Dit lijkt me handig voor een onderdeel met veelgestelde vragen. Bij mijn eerdere FAQ-opdracht gebruikte ik het voor animatie. Met dit voorbeeld heb ik ook gekeken naar het apart stylen van de inhoud.

Bron: [MDN – ::details-content](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::details-content)

### Hoe vond ik het gaan?

Ik heb ook feedback van de eerstejaars gekregen. Ze zeiden dat ik het goed uitlegde en dat ze er iets aan hadden. Daar was ik blij mee. Door hun vragen moest ik zelf ook nadenken over waarom je bepaalde keuzes maakt in je code.

Op de feedbackformulieren stond onder andere dat ik ontspannen was, studenten geruststelde en openstond om iedereen te helpen. Ook vonden ze dat ik duidelijk uitlegde en snel problemen in de code herkende. Een student gaf als verbeterpunt dat mijn volume lager mocht. Daar wil ik de volgende keer op letten.

Het was leuk om te zien waar zij nu tegenaan lopen, want ik herken veel van toen ik zelf eerstejaars was. Misschien was ik toen nog niet even ver met code, maar verder was het ongeveer hetzelfde, haha.

## Woensdag 25 november 2026 – Code reviews op Fix the Flow

Vandaag heb ik drie klasgenoten een code review gegeven op hun Fix the Flow-project. Ze vroegen me in een GitHub-issue om naar hun code te kijken.

- **Aya** had een filter-popover op mobiel. Als die openstond, kon je de pagina erachter nog scrollen. Dat wilde ze uitzetten. ([issue](https://github.com/Ayalefevere/fix-the-flow-interactive-website/issues/3))
- **Rabia** vroeg om een review op haar HTML. ([issue](https://github.com/rabiaarkan/fix-the-flow-interactive-website/issues/10))
- **Britt** vroeg om een review op haar CSS. ([issue](https://github.com/BrittVegt/fix-the-flow-interactive-website/issues/6))

Deze keer heb ik de tip van Krijn van 30 september wel toegepast. Bij elke review begon ik met wat al goed ging. Aya gebruikte bijvoorbeeld al het `popover`-attribuut met een echte `<button>`, Rabia had een duidelijke structuur met `header`, `main`, `section` en `nav`, en Britt werkte al met `@layer`, `light-dark()` en nesting. Pas daarna ben ik de verbeterpunten gaan bespreken.

Bij elk verbeterpunt heb ik een link naar de regel code gezet, uitgelegd waarom het beter kan, een codevoorbeeld gegeven en een bron van MDN toegevoegd. Onderaan elke review stond een takenlijst, zodat ze konden afvinken wat ze al hadden gedaan.

Een paar dingen die ik heb aangegeven:

- Bij Rabia zocht de link `#nieuws.html` naar een id die niet bestond. Dat moest `#nieuws` zijn. Ook stond haar `@layer`-volgorde verkeerd om, waardoor de styleguide boven haar eigen CSS ging. Dat verklaarde de CSS-conflicten uit haar issue. Verder gaf ik tips over toegankelijkheid, zoals nieuws in HTML zetten in plaats van als afbeelding, en `aria-label` en `aria-current` op de navigatie.
- Bij Britt was het contrast in dark mode niet goed, omdat de plantkaarten vaste kleuren hadden. Ze had acht klassen die bijna hetzelfde deden. Ik heb laten zien hoe je dat met één `.plant`-klasse en een custom property per plant kunt oplossen. Ook heb ik `100vh` vervangen door `100dvh` voorgesteld en `:focus-visible` voor alle elementen in plaats van alleen buttons.

### Wat heb ik zelf geleerd?

Bij Aya moest ik goed nadenken over waarom de achtergrond nog scrolde. Ze had `pointer-events: none` op de `main` gezet, maar dat blokkeert alleen klikken en niet scrollen. Ze gebruikte `body:has(:popover-open)` al om de achtergrond te blurren, dus de oplossing kon met dezelfde techniek:

```css
body:has(:popover-open) {
  overflow: hidden;
}

.filter {
  overflow-y: auto;
  overscroll-behavior: contain;
}
```

Dit doet de code:

- `body:has(:popover-open)` selecteert de `body` als er ergens in de pagina een popover openstaat.
- `overflow: hidden` zorgt dat de pagina dan niet meer kan scrollen.
- `overflow-y: auto` op de filter zorgt dat je binnen de popover nog wel kunt scrollen als de inhoud niet op het scherm past.
- `overscroll-behavior: contain` zorgt dat de pagina niet meescrollt als je onderaan de filter bent en doorscrollt.

Zodra de popover sluit, klopt `:has()` niet meer en kun je de pagina weer gewoon scrollen. Er is dus geen JavaScript voor nodig.

Ook heb ik geleerd dat een popover in de *top layer* komt te staan. Die ligt altijd boven de rest van de pagina, dus een `z-index` is dan niet nodig.

Bron: [MDN – :has()](https://developer.mozilla.org/en-US/docs/Web/CSS/:has), [MDN – overscroll-behavior](https://developer.mozilla.org/en-US/docs/Web/CSS/overscroll-behavior), [MDN – Top layer](https://developer.mozilla.org/en-US/docs/Glossary/Top_layer)

### Hoe vond ik het gaan?

Aya en Rabia bedankten me voor de feedback en gingen ermee aan de slag. Aya heeft het scrollprobleem opgelost en de meeste punten verwerkt. Eén tip werkte niet meteen: toen ze de id `#filter` verving door een class, ging de popover niet meer open. Daarna vroeg ze me om hulp. In mijn review had ik al geschreven dat het id in de HTML kon blijven staan voor `popovertarget`, maar dat was blijkbaar niet duidelijk genoeg. Daar heb ik van geleerd dat een tip niet altijd één-op-één werkt in iemands project. Bij zo'n tip wil ik de volgende keer een voorbeeld van zowel de HTML als de CSS geven.

Ik vond het fijn dat ik de tip van Krijn nu wel bewust heb toegepast. Zo ging de feedback niet alleen over wat er nog moest veranderen.