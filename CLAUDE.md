# Projekt: Website OÖ Aktionstag für ME/CFS (14. Mai 2027, Hauptplatz Linz)

Fachliche Grundlage: PRODUCT.md. Bei Widersprüchen gilt diese Datei.
Sprache der Website: Deutsch (Österreich), gendern mit Doppelpunkt.

## Dieses Repo ist öffentlich
- Issues, Pull Requests, Commits, Branches und die Historie sind für alle lesbar. Gelöschtes bleibt abrufbar.
- Nie einchecken: private Kontaktdaten, interne Absprachen oder offene Punkte mit Partnern, Zugangsdaten,
  Fotos ohne Einwilligung, nicht freigegebene Texte (auch keine unbestätigte IBAN).
- Fehlt eine Freigabe, einen Platzhalter setzen, z. B. „[Act nach Zusage]“.
- Commits mit der anonymen GitHub-Adresse (…@users.noreply.github.com).

## Harte Regeln
- Statische One-Page-Website plus die Seiten /sponsoring und /impressum. Keine Formulare.
- Keine Cookies, kein localStorage für Tracking, keine Analytics (auch nicht Vercel Analytics/Speed Insights).
- Keine externen Einbettungen: keine Google Fonts, kein YouTube/Maps/Social-Embed, keine CDNs zur Laufzeit.
  Fonts, Logos, Bilder und QR-Code liegen in public/.
- Barrierefreiheit: WCAG 2.2 AA, semantisches HTML, Tastaturbedienung, sichtbarer Fokus,
  prefers-reduced-motion und prefers-color-scheme (Dunkelmodus) respektieren.
- Reizarm: keine Autoplay-Medien, keine Slider, keine Animationen außer dezenten Übergängen.
- Mobil zuerst. Fließtext mindestens 18 px.

## Inhalte
- Texte für Impressum, Datenschutz, Spenden (IBAN!) und ME/CFS nur nach Freigabe durch Solidarität für ME/CFS (Medieninhaber) ändern.
- ME/CFS beim ersten Vorkommen ausschreiben; nie „chronische Müdigkeit“ oder „Fatigue“ allein.
- Keine steuerliche Absetzbarkeit erwähnen. Keine Namen von Redner:innen/Acts ohne bestätigte Zusage.
- Keine Parteilogos, keine parteipolitischen Aussagen.

## Arbeitsweise
- Main Flow nach Matt Pocock: /grill-with-docs → /to-spec → /to-tickets → /implement → /code-review → /retro.
- Arbeit in Branches, Merge nach main nur nach Review.
- Deployment über Vercel nur auf ausdrückliche Anweisung; standardmäßig Preview.

## Agent skills

### Issue tracker

Tickets und Specs liegen als GitHub Issues in cr4yon4mecfs/ooe-mecfs-website (gh CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Standard-Labels: needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` im Repo-Root und `docs/adr/`. See `docs/agents/domain.md`.
