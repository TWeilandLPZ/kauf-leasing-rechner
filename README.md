# Kauf oder Leasing – Break-even-Rechner

Interaktiver Rechner, der Autokauf und Leasing über die Haltedauer vergleicht. Er zeigt, ab welcher Haltedauer, ab welchem Restwert, ab welchem Rabatt und bis zu welcher Leasingrate sich der Kauf lohnt.

- Eine einzige statische Seite (`index.html`), ohne Build-Schritt und ohne Abhängigkeiten
- Keine externen Requests: Die Schrift (Geist, SIL OFL 1.1) liegt in `fonts/`
- Eingaben werden nur im `localStorage` des eigenen Browsers gespeichert

## Bereitstellen über GitHub Pages

1. Inhalt dieses Ordners in ein Repository legen (Dateien im Root).
2. **Settings → Pages → Build and deployment → Source: „Deploy from a branch“**, Branch `main`, Ordner `/ (root)`, speichern.
3. Nach etwa einer Minute ist die Seite unter `https://<benutzername>.github.io/<repo-name>/` erreichbar.

## Methodik (Kurzfassung)

- **Kauf:** Kaufpreis plus Überführung/Zulassung, minus Restwert, plus kalkulatorische Zinsen auf das gebundene Kapital, plus Reparatur-Mehrkosten nach Garantieende.
- **Leasing:** Raten und optionale Ratenversicherung, dazu je Vertrag Sonderzahlung, Überführung/Zulassung, Rückgabekosten und Mehr- oder Minderkilometer. Nach Laufzeitende wird ein Anschlussvertrag zu gleichen Konditionen angenommen.
- Kraftstoff, Steuer, Inspektionen und Reifen sind in beiden Fällen gleich und werden nicht gerechnet.
- Statische Vergleichsrechnung für Privatpersonen, ohne Steuereffekte. Keine Finanzberatung.
