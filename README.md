# vb

Publieke digitale visitekaart van Funbedrukkingen (Peter Vondeling), voor bezoekers.

Dit is dezelfde kaart als in [`vnul9`](https://github.com/BBsSolutions-Hosting-FreemiumApps/vnul9), maar zonder editor. Er is geen tandwiel en `?edit=true` doet niets. De kaart toont altijd de gegevens uit `DEFAULT_CONFIG` in `index.html`.

| Repo | Voor wie | Bewerken |
| --- | --- | --- |
| `vnul9` | het bedrijf zelf | ja, via het tandwiel of `?edit=true` |
| `vb` | bezoekers | nee |

## De kaart bijwerken

1. Open de bewerkversie (`vnul9`) met `?edit=true` achter het adres.
2. Pas de kaart aan en klik op **Exporteer**. Je krijgt dan een JSON-bestand.
3. Open `index.html` in deze repo en plak de inhoud van dat bestand over het object `DEFAULT_CONFIG` heen.
4. Wijzigt de deelafbeelding of de naam? Pas dan ook de `og:`-regels bovenaan `index.html` aan en vervang eventueel `delen.jpg`. WhatsApp en social media lezen die regels zonder JavaScript.

## Indeling en achtergrond

Op een computer is de kaart twee keer zo breed (880 px). In de editor (tabblad Stijl) kies je:

- **Liggend** (standaard): twee kolommen. De omslagfoto loopt over de hele breedte. Links staan naam, opslaan-knop, Ons werk en de social media. Rechts staan de reviewknop, openingstijden en links naar websites, met onderaan de contactknoppen, op één lijn met de social media.
- **Breed**: alles onder elkaar in één brede kolom.

Bij beide indelingen staan op een computer de knoppen in een regel onder de kaart: licht en donker links, lettergrootte in het midden en delen rechts. Een regel daaronder verschijnt na 7 seconden de QR-code om de kaart op een telefoon te openen: eerst 3 seconden groot, daarna als kleine QR-code: met de muis erover of erop klikken maakt hem weer groot.

Op een computer start de kaart met iets grotere letters (A+), op een telefoon met normale letters (A); een bezoeker die zelf kiest, houdt zijn keuze. Op een telefoon en tablet staat alles onder elkaar en zitten de knoppen onderin de kaart: licht en donker links, lettergrootte in het midden (één knop die A, A+ en A++ onder elkaar openklapt) en delen rechts.

De ronde iconen van de social media en de contactknoppen zijn even groot. Klik op het logo om het groot te zien.

De achtergrond achter de kaart is de standaard (inktwolken in de merkkleuren), een eigen kleur of een eigen foto, die je kunt dimmen en vervagen. Een geüploade foto komt als lange tekst in de export terecht. Wil je `index.html` klein houden, zet de foto dan als `achtergrond.jpg` in deze repo en vul in de config bij `theme.background.url` de waarde `"achtergrond.jpg"` in. Laat `base64` dan leeg. Voor de omslagfoto werkt dit hetzelfde, via `profile.cover.url`.

## Handige links

De knop **Handige links** klapt open met extra websites. Standaard staan er twee op de kaart (WeTransfer en Canva). Pantone en KvK staan klaar maar zijn uit: in de config is dat `"active": false`, in de editor het oogje. Klapt een bezoeker Handige links open, dan gaan de openingstijden dicht, en andersom.

## Ons werk (foto's)

Een rij van maximaal vier foto's; staan er meer in, dan staat op de vierde `+2` (enzovoort). Een tik zet ze groot in beeld, met bladeren (pijlen, vegen of pijltjestoetsen). Zonder foto's staat er niets op de kaart, en zo staat de kaart nu: er zijn nog geen foto's van gemaakt werk.

Foto's toevoegen:

- In de bewerkversie, tabblad **Werk**: uploaden (ze worden verkleind) of **Foto via een adres**.
- Of hier in de repo: zet de foto's naast `index.html` (bijvoorbeeld `werk-1.jpg`) en vul `gallery` in de config, zo:

```js
"gallery": [
    { "url": "werk-1.jpg", "caption": "50 shirts voor de voetbalclub" },
    { "url": "werk-2.jpg", "caption": "" }
]
```

Bestanden houden `index.html` klein; geüploade foto's komen als lange tekst in de export.

## Offerte aanvragen

De knop **Offerte aanvragen** opent een kort formulier: wat (keuzes uit `quote.products`), hoeveel, wanneer nodig, toelichting en naam. De aanvraag staat daarna kant-en-klaar in WhatsApp of in de mail; de bezoeker hoeft alleen nog op versturen te tikken. Onderaan blijft de link naar het formulier op de website staan. Een link doet dit als hij `"quote": true` heeft.

## Reviews

De reviewknop (vijf sterren; op een computer rechts bovenaan, op een telefoon boven de social media) gaat standaard naar de vermelding van Funbedrukkingen op Google Maps. Beter is de eigen reviewlink: in Google Bedrijfsprofiel op **Vraag om reviews** tikken, de link kopiëren (zoiets als `https://g.page/r/…/review`) en die bij `reviews.url` invullen. Dan opent meteen het venster om een review te schrijven.

## Openingstijden, feestdagen en vakanties

- Op officiële feestdagen staat de kaart vanzelf op gesloten (Nieuwjaarsdag, Pasen, Koningsdag, Hemelvaart, Pinksteren en Kerst, elk jaar opnieuw berekend). Uitzetten: `"holidays": false`.
- Vakanties en dagen met andere tijden staan in `hours.exceptions`, bijvoorbeeld `{ "from": "2027-07-19", "to": "2027-08-01", "closed": true, "note": "Zomervakantie" }`.
- In het uitgeklapte deel staan de komende afwijkende dagen onder **Afwijkende dagen**.

## QR-code en op beginscherm

In het deelvenster (knop **Deel**) kun je de QR-code downloaden als afbeelding (PNG, 2048 px), als vector (SVG, voor drukwerk) of als A4 om te printen (PDF, de code als vector). Met de knop **Op beginscherm** zet een bezoeker de kaart als app op de telefoon (Android en computer via het installatievenster, iPhone met uitleg). Daarvoor zijn `manifest.webmanifest` en de iconen nodig.

## Bestanden

- `index.html`: de complete kaart. CSS, JavaScript, iconen en QR-code zitten in het bestand zelf; alleen het lettertype komt van Google Fonts.
- `logo.png`: het logo, en het icoon van de pagina.
- `delen.jpg`: de afbeelding die verschijnt als de link wordt gedeeld.
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`: naam en iconen voor op het beginscherm.
