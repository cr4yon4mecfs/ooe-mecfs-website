# Website: OÖ Aktionstag für ME/CFS 2027

Website zum Aktionstag für ME/CFS (Myalgische Enzephalomyelitis/Chronisches Fatigue-Syndrom)
am **Freitag, 14. Mai 2027, 16–20 Uhr, Hauptplatz Linz**. Die Seite ist in Arbeit.

> **Dieses Repository ist öffentlich.** Das gilt auch für Issues, Pull Requests, Branches und die gesamte Historie.
> Nichts Internes und nichts Unbestätigtes einchecken, siehe [CLAUDE.md](CLAUDE.md).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `public/` | Was Vercel ausliefert. Nur dieser Ordner ist als Website erreichbar. |
| [PRODUCT.md](PRODUCT.md) | Ziele, Zielgruppen, Design- und Inhaltsgrundsätze |
| [CLAUDE.md](CLAUDE.md) | Regeln für die Arbeit mit Claude Code |
| `docs/agents/` | Konfiguration der Skills |
| `.claude/skills/` | Skills von Matt Pocock (MIT-Lizenz, siehe Ordner) |

## Ablauf

1. Branch anlegen, Änderung machen, Pull Request öffnen.
2. Vercel erstellt für den Pull Request automatisch eine Vorschau (Login nötig).
3. Review, dann Merge nach `main`.

Ein Merge nach `main` stellt **nichts** automatisch online. Das ist in `vercel.json` ausgeschaltet.
Production-Deployments gibt es nur auf ausdrückliche Anweisung.

Lokal ansehen: `public/index.html` im Browser öffnen. Es gibt keinen Build-Schritt.
Ob es bei reinem HTML/CSS bleibt oder ein Static-Site-Generator dazukommt, ist noch offen.
