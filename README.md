# WORLD — Learn the world

Een statische leerwebsite voor vlaggen en topografie. De website werkt zonder accounts; voortgang en streak worden lokaal in de browser bewaard.

## Uploaden naar GitHub via de browser
1. Open je repository `world-learning`.
2. Klik op **Add file → Upload files**.
3. Pak `world-learning.zip` eerst uit op je computer.
4. Sleep de bestanden `index.html`, `style.css`, `app.js` en `README.md` naar GitHub (niet de map zelf).
5. Klik op **Commit changes**.

## GitHub Pages activeren
1. Open **Settings** in je repository.
2. Kies links **Pages**.
3. Bij **Build and deployment** kies je **Deploy from a branch**.
4. Selecteer branch `main` en map `/ (root)`.
5. Klik **Save**. GitHub maakt daarna een publieke website-link aan.

## Belangrijke aandachtspunten van deze eerste versie
- De site gebruikt LocalStorage. Voortgang is dus alleen beschikbaar in dezelfde browser op hetzelfde apparaat.
- De interactieve kaart wordt opgehaald via jsDelivr (world-atlas) en heeft internet nodig.
- De eerste kaartversie ondersteunt nog niet alle landen als klikbare antwoorden; de kaartdata moet nog volledig gekoppeld worden aan de landendatabase.
- De landenlijst en continentindeling vormen een eerste basis en moeten vóór brede publicatie inhoudelijk worden gecontroleerd en uitgebreid.
- De website is een eerste werkende basis, geen definitieve wereldatlas.

## Bestanden
- `index.html` — pagina en interface
- `style.css` — vormgeving
- `app.js` — leermodules, landenlijst, voortgang en streak
