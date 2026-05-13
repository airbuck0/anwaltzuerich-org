# anwaltzuerich.org

Statische Leadgen-Website für Anwaltskanzlei Zürich.

## Stack
- Reines HTML / CSS / Vanilla JS
- Kein Build-Schritt nötig
- Gehostet auf Cloudflare Pages
- Domain via Hostinger DNS

## Lokal testen
```bash
python -m http.server 8000
# oder
npx serve .
```

## Pages
- `/` (index.html) – Homepage
- `/rechtsgebiete.html` – Rechtsgebiete im Detail
- `/ueber-uns.html` – Über die Kanzlei
- `/kontakt.html` – Kontaktformular
- `/impressum.html` – Pflichtangaben
- `/datenschutz.html` – Datenschutzerklärung

## Form
Kontaktformular verwendet [formsubmit.co](https://formsubmit.co) – bei erster Submission muss `kontakt@anwaltzuerich.org` die Aktivierungs-E-Mail bestätigen.

## Deploy
Auto-Deploy bei jedem Push auf `main` via Cloudflare Pages.
