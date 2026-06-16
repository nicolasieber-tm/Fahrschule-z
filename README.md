# Fahrschule Z – Redesign-Vorschau

Interaktiver Redesign-Prototyp für [fahrschule-z.ch](https://www.fahrschule-z.ch/): moderne Startseite, Detail-/Standortseiten, mehrstufige Terminbuchung (Vorschau, ohne Datenspeicherung) und eine Schweizkarte der Nothelfer-Standorte.

## Inhalt
- `index.html` – komplette Single-File-Seite (HTML/CSS/JS inline)
- `.nojekyll` – verhindert Jekyll-Verarbeitung auf GitHub Pages
- `.gitignore`

## Lokal ansehen
`index.html` im Browser öffnen (Doppelklick).

## Auf GitHub veröffentlichen
```bash
git init
git add .
git commit -m "Fahrschule Z Redesign-Prototyp"
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```
Danach in den Repo-Einstellungen **Settings → Pages → Branch: main / root** aktivieren. Die Seite ist dann unter `https://<USER>.github.io/<REPO>/` erreichbar.

## Hinweise / noch zu erledigen
- **Echte Inhalte einsetzen:** Google-Rezensionen/Testimonials und einzelne Preise sind teils Platzhalter.
- **Hero-Bild & Karte laden extern** (Unsplash bzw. Kantons-Topojson via CDN). Für eine produktive Seite lokal hosten (Ladezeit/Datenschutz); ohne Internet greift bei der Karte ein schematischer Fallback.
- **Terminbuchung ist eine Vorschau** – Termine werden nicht gespeichert oder versendet; spätere Kalender-Anbindung nötig.
- Pro-Standort-SEO (eigene URLs/Meta) ist im Prototyp nur skizziert.
