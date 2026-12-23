# Product

<!-- impeccable:product-schema 1 -->

PRODUCT.md hält die dauerhafte Produktwahrheit fest. Bei Widersprüchen gilt `CLAUDE.md`.

## Platform

web

## Stack

Offen. Entscheidung fällt in `/grill-with-docs`: reines HTML/CSS oder ein Static-Site-Generator (z. B. Astro). Fest steht: statische Seite, Hosting über Vercel (nur Preview, Production nur auf ausdrückliche Anweisung), alle Assets selbst gehostet in `public/`.

## Users

1. **Passant:innen und Interessierte in Linz und Oberösterreich:** wissen wenig über ME/CFS, kommen meist am Handy über Instagram oder einen QR-Code am Flyer, brauchen einen schnellen Einstieg.
2. **Betroffene und Angehörige:** wollen wissen, ob sie kommen können (Ruheraum, Dauer, Lautstärke, Kommen und Gehen jederzeit) oder wie sie von zu Hause teilnehmen. Viele sind licht-, geräusch- und reizempfindlich und können nur kurz lesen.
3. **Spender:innen, Sponsoren, Medien:** wollen Kontonummer, Transparenz über den Geldfluss und Ansprechpersonen.
4. **Mitwirkende** (Künstler:innen, Helfer:innen, Tombola-Spender:innen): suchen einen Kontakt.

## Product Purpose

Eine einfache One-Page-Website (plus `/sponsoring` und `/impressum`) zum **OÖ Aktionstag für ME/CFS**: Freitag, 14. Mai 2027, 16–20 Uhr, Hauptplatz Linz, rund um den internationalen ME/CFS-Tag am 12. Mai.

Hauptziele, in dieser Reihenfolge:
1. **Sensibilisierung und Awareness** für ME/CFS (Myalgische Enzephalomyelitis/Chronisches Fatigue-Syndrom)
2. **Spenden sammeln für die WE&ME Foundation** (biomedizinische ME/CFS-Forschung)

Die Seite beantwortet Wer? Was? Wann? Wo? auf einen Blick, erklärt kurz ME/CFS, führt zum Spenden mit klarer Angabe, wer das Geld bekommt und wohin es weitergeht, und zeigt die beteiligten Organisationen gleichwertig.

**Erfolg** wird nach dem Aktionstag gemessen an: **Spendensumme** und **Besucher:innen vor Ort**. (Die Website selbst misst nichts, keine Analytics.)

Ausdrücklich keine Ziele: Profit für einzelne Unternehmen, Künstler:innen oder Organisationen; zu „schwere“ Inhalte; Wahlkampf (2027 ist Wahljahr).

## Positioning

Die gemeinsame Seite von vier Organisationen, nicht die Seite einer von ihnen. Keine Partnerorganisation dominiert; die Seite hat eine eigene Identität für den Aktionstag. Herausgeber und Spendenempfänger ist Solidarität für ME/CFS, das Geld geht vollständig an die WE&ME Foundation.

Beteiligte:
- **Solidarität für ME/CFS** (Graz): Medieninhaber, Herausgeber, Spendenempfänger, gibt Inhalte frei
- **UN:LOCKJU** (Linz): Kooperationspartner, Konzept und technische Umsetzung
- **nimmerallein**: Kooperationspartner
- **Betroffeneninitiative ME/CFS Oberösterreich**: Kooperationspartner (Initiative, kein Verein)
- **WE&ME Foundation**: Begünstigte der Spenden, kein Veranstalter

## Operating Context

- Erster Kontakt meist mobil: Instagram-Link oder QR-Code auf Flyern und Plakaten; Abschnitte sind per Anker direkt verlinkbar (z. B. `/#spenden`).
- Spenden laufen per Banküberweisung (IBAN, QR-Code für Online-Banking), nicht über die Website.
- Mitmachen und Kontakt nur per E-Mail-Link, kein Formular.
- Lebenszyklus: erste Version bis 15.1.2027, Programm wird Februar bis April laufend ergänzt, finale Version Anfang Mai, nach dem 14.5. Danke, Spendensumme und Fotos (mit Einwilligung).
- Inhaltsänderungen laufen über Ticket → Umsetzung → Review → Merge.

## Capabilities and Constraints

- Statische One-Page-Website plus `/sponsoring` (Informationen für Sponsoren) und `/impressum` (Impressum und Datenschutz). Keine Formulare.
- Keine Cookies, kein Tracking, keine Analytics (auch nicht Vercel Analytics/Speed Insights). Dadurch kein Cookie-Banner nötig.
- Keine externen Einbettungen: keine Google Fonts, kein YouTube, keine Karten, keine Social-Embeds, keine CDNs zur Laufzeit. Ort nur als Text und Link.
- Texte für Impressum, Datenschutz, Spenden (IBAN) und ME/CFS ändern sich nur nach Freigabe durch Solidarität für ME/CFS.
- Inhaltliche Verbote: keine steuerliche Absetzbarkeit erwähnen; keine Namen von Redner:innen oder Acts ohne bestätigte Zusage; keine Parteilogos oder parteipolitischen Aussagen; keine Namen erkrankter Kinder mit Gesundheitsdaten; keine medizinische Einzelfallberatung.
- Sprache: Deutsch (Österreich), gendern mit Doppelpunkt. ME/CFS beim ersten Vorkommen ausschreiben, nie „chronische Müdigkeit“ oder „Fatigue“ allein. PEM erklären. Kein Mitleids-, Helden- oder Kampfvokabular.

## Brand Commitments

- Eigene Identität für den Aktionstag, kein bestehendes Logo.
- **Blau als Leitfarbe**, weil es die Awareness-Farbe des ME/CFS-Tags ist (am 12. Mai werden Gebäude blau beleuchtet).
- Soll **modern und elegant** wirken und **mit Fotos emotionalisieren**, im Rahmen der Reizarmut.
- Partnerlogos gleich groß, auf gleicher Höhe, in vereinbarter Reihenfolge.

## Evidence on Hand

- **Noch nicht vorhanden:** Partnerlogos, Fotos (auch keine vom Aktionstag), bestätigte Programmpunkte, QR-Code, Domain. Nichts davon erfinden; keine Testimonials, keine Zitate von Betroffenen ohne Freigabe.
- Zahlen nur mit Quelle und als Schätzung gekennzeichnet (vor Veröffentlichung auf Aktualität prüfen).

## Product Principles

1. **Awareness vor Spende, Spende klar daneben.** Wer die Seite verlässt, soll ME/CFS ein Stück besser verstehen und genau wissen, wie und an wen er spenden kann.
2. **Barrierearmut ist Kernanforderung, keine Kür.** Wirkung entsteht innerhalb der Grenzen von Reizarmut und Lesbarkeit, nie auf ihre Kosten.
3. **Gleichwertigkeit der Partner.** Keine Organisation steht über den anderen; die Seite gehört dem gemeinsamen Tag.
4. **Transparenz beim Geld.** Empfänger, Weiterleitung und Ziel der Spenden sind immer eindeutig benannt.
5. **Nichts behaupten, was nicht bestätigt ist.** Zusagen, Zahlen und rechtliche Aussagen erst nach Bestätigung.

## Accessibility & Inclusion

- **WCAG 2.2 AA** verpflichtend: semantisches HTML, volle Tastaturbedienung, sichtbarer Fokus.
- Zielgruppe mit ME/CFS: licht-, geräusch- und reizempfindlich, kurze Lesefähigkeit. Daher reizarm: keine Autoplay-Medien, keine Slider oder Karussells, kein Parallax, nichts Blinkendes, nur dezente Übergänge; `prefers-reduced-motion` respektieren.
- Kein grelles Weiß; zusätzlich Dunkelmodus über `prefers-color-scheme`.
- Mobil zuerst, Fließtext mindestens 18 px, kurze Zeilen, kurze Abschnitte mit einer Kernaussage.
- Bilder: wenige und ruhig; keine erkennbaren erkrankten Kinder ohne ausdrückliche Zustimmung für diese Website.
