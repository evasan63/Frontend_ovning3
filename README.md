# Övning 3 – Det digitala parkeringsgaraget

## Projektbeskrivning

SmartParking Live är en digital parkeringskarta för SmartParking AB. Webbsidan visar lediga och upptagna parkeringsplatser samt information om priser och parkeringsregler.

Övningens syfte är att förbättra en befintlig webbsida genom semantisk HTML5, sökmotoroptimering (SEO), tillgänglighet (WCAG) och ARIA, med bibehållen Flexbox-layout.

## Teknologier

- **HTML5** – semantisk struktur och innehåll.
- **CSS3 och Flexbox** – layout, responsiv design och fokusmarkering.
- **WCAG** – riktlinjer för digital tillgänglighet.
- **ARIA** – tillgängliga namn för parkeringsrutorna.
- **SVG** – favicon för webbläsarens flik.
- **Google Lighthouse** – automatiserad kontroll av tillgänglighet och SEO.

## Projektstruktur

```text
.
├── övning3.html    # Webbsidans struktur och innehåll
├── övning3.css     # Layout, design och tillgänglighet
└── README.md      # Projektdokumentation
```

## Implementation

### Semantisk HTML5

Anonyma `div`-element har ersatts där det är lämpligt med `header`, `nav`, `main`, `section` och `footer`. Rubrikerna följer en logisk hierarki med `h1` och `h2`. En `div` behålls som layoutbehållare för parkeringsrutorna.

### SEO

Dokumentet använder `lang="sv"`, UTF-8, viewport, en beskrivande sidtitel och en metabeskrivning. Titeln placerar sökordet Parkeringsgarage tidigt.

```html
<title>Parkeringsgarage – SmartParking Live</title>
```

### Tillgänglighet (WCAG och ARIA)

Parkeringsrutorna använder knappar som kan nås med Tab utan JavaScript. Varje knapp har ett tillgängligt namn som beskriver rutans nummer och status. Dekorativa bil-emojis döljs för skärmläsare.

```html
<button type="button" class="spot" aria-label="Parkeringsruta 1: Upptagen">
  <span aria-hidden="true">🚗</span>
</button>
```

Fokusmarkeringen gör tangentbordsnavigation tydlig:

```css
.spot:focus-visible,
.menu-links a:focus-visible {
  outline: 4px solid #facc15;
  outline-offset: 5px;
}
```

Informationsdelens textfärg förbättras för högre kontrast. Menylänkarna får större klickytor och tydliga mellanrum. Lediga platser kan visas med texten Ledig.

### Responsiv design

Flexbox placerar garagekartan och informationsdelen bredvid varandra på större skärmar. En media query ändrar layouten till en kolumn på mindre skärmar.

### Favicon

En saknad favicon orsakade HTTP 404 i webbläsarens konsol. Detta löstes med följande länk i dokumentets `head`:

```html
<link rel="icon" href="data:," />
```

## Starta projektet

1. Öppna projektmappen i Visual Studio Code.
2. Öppna `index.html` med tillägget Live Server, eller direkt i webbläsaren.
3. Använd menyn för att navigera mellan karta och information.
4. Testa tangentbordsnavigation med Tab och Shift + Tab.

## Testning med Lighthouse

1. Öppna sidan i Google Chrome och tryck på F12.
2. Välj fliken Lighthouse och Desktop.
3. Markera Accessibility och SEO.
4. Klicka på Analyze page load.
5. Åtgärda eventuella problem och kör analysen igen.

| Kategori      | Målvärde | Testresultat |
| ------------- | -------- | ------------ |
| Accessibility | 100/100  | Verifierat   |
| SEO           | 100/100  | Verifierat   |

Komplettera med manuell kontroll av tangentbordsnavigation, fokusmarkering, färgkontrast och skärmläsarstöd. Ett Lighthouse-resultat på 100 poäng garanterar inte fullständig WCAG-efterlevnad.

## Avgränsningar

Projektet är en statisk frontendövning. Parkeringsstatus uppdateras inte i realtid och knapparna öppnar inte någon detaljvy. Ingen backend, databas eller JavaScript krävs för uppgiftens grundläggande lösning.

---

Utbildningsprojekt – Frontendutveckling, övning 3.
