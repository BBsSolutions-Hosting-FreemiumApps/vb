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

- **Liggend** (standaard): twee kolommen. De omslagfoto loopt over de hele breedte. Links staan naam, opslaan-knop, een QR-code om de kaart op een telefoon te openen en de social media. Rechts staan openingstijden en links naar websites, met onderaan de contactknoppen, op één lijn met de social media.
- **Breed**: alles onder elkaar in één brede kolom.

Bij beide indelingen staan op een computer de knoppen in een regel onder de kaart: licht en donker links, lettergrootte in het midden en delen rechts. Een regel daaronder verschijnt na 7 seconden de QR-code om de kaart op een telefoon te openen: eerst 3 seconden groot, daarna als kleine QR-code die je aanklikt om hem weer groot te zien.

Op een computer start de kaart met iets grotere letters (A+), op een telefoon met normale letters (A); een bezoeker die zelf kiest, houdt zijn keuze. Op een telefoon en tablet staat alles onder elkaar en zitten de knoppen onderin de kaart: licht en donker links, lettergrootte in het midden (één knop die A, A+ en A++ onder elkaar openklapt) en delen rechts.

Klik op het logo om het groot te zien.

## Handige links

De knop **Handige links** klapt open met extra websites. Standaard staan er twee op de kaart (WeTransfer en Canva). Pantone en KvK staan klaar maar zijn uit: in de config is dat `"active": false`, in de editor het oogje. Klapt een bezoeker Handige links open, dan gaan de openingstijden dicht, en andersom.

De achtergrond achter de kaart is de standaard (inktwolken in de merkkleuren), een eigen kleur of een eigen foto, die je kunt dimmen en vervagen. Een geüploade foto komt als lange tekst in de export terecht. Wil je `index.html` klein houden, zet de foto dan als `achtergrond.jpg` in deze repo en vul in de config bij `theme.background.url` de waarde `"achtergrond.jpg"` in. Laat `base64` dan leeg. Voor de omslagfoto werkt dit hetzelfde, via `profile.cover.url`.

## Bestanden

- `index.html`: de complete kaart. CSS, JavaScript, iconen en QR-code zitten in het bestand zelf; alleen het lettertype komt van Google Fonts.
- `logo.png`: het logo, en het icoon van de pagina.
- `delen.jpg`: de afbeelding die verschijnt als de link wordt gedeeld.
