# KA&MA Luxury and Living – Website

Statische Website der KA&MA Luxury and Living GmbH (Berlin) inkl. virtuellem Rundgang Mozartstraße 26.

- `index.html` – Startseite
- `rundgang-mozartstrasse-26.html` + `rundgang/` – virtueller Rundgang
- `img/` – Bilder
- `netlify.toml` – Netlify-Konfiguration (kein Build-Schritt, Veröffentlichungsordner = Repo-Wurzel)

## Hosting
Läuft auf Netlify (netlify.toml) oder GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`).

## Kontaktformular
Das Formular nutzt Netlify Forms (Formularname `anfrage`). E-Mail-Benachrichtigung in Netlify unter
*Site configuration → Notifications → Form submission notifications* an projekt@kamastilwohnen.info einrichten.

Außerhalb von Netlify (z. B. GitHub Pages) gehen Anfragen über FormSubmit an projekt@kamastilwohnen.info. Bei der ersten Anfrage schickt FormSubmit eine Bestätigungs-Mail an diese Adresse – einmal auf „Activate“ klicken.
