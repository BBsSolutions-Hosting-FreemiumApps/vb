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

## Bestanden

- `index.html`: de complete kaart. CSS, JavaScript, iconen en QR-code zitten in het bestand zelf; alleen het lettertype komt van Google Fonts.
- `logo.png`: het logo, en het icoon van de pagina.
- `delen.jpg`: de afbeelding die verschijnt als de link wordt gedeeld.
