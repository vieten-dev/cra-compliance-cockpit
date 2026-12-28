# CRA Compliance-Cockpit

Eine interaktive Single-File-HTML-Übersicht zum Cyber Resilience Act (CRA), Verordnung (EU) 2024/2847 — mit Fokus auf die Meldepflichten nach Art. 14.

**Live-Demo:** https://www.perplexity.ai/computer/a/cra-compliance-cockpit-Ii_aliqRSpeNavCh3WCVXA

## GitHub Pages

Die aktuelle Version aus dem `main`-Branch ist zusätzlich dauerhaft unter GitHub Pages erreichbar:

**https://vieten-dev.github.io/cra-compliance-cockpit/**

Jeder Push auf `main` aktualisiert diese Seite automatisch — kein separater Deploy-Schritt nötig.

## Inhalt

- **Entscheidungsbaum Art. 14** — klickbarer Entscheidungsbaum mit Begriffserklärungen (Sprechblasen-Tooltip direkt über dem angeklickten Begriff)
- **Zeitstrahl** — Fristen und Meilensteine der CRA-Umsetzung
- **Produktklassen** — Einordnung nach Risikoklassen (Standard, wichtig, kritisch)
- **Herstellerpflichten & SBOM** — Pflichten für Hersteller inkl. Software Bill of Materials
- **Omnibus & Parallelpflichten** — Zusammenspiel mit NIS2, DORA, KI-VO, der Maschinenverordnung (EU) 2023/1230 und dem Digital-Omnibus-Vorschlag
- **CE-Kennzeichnung** — interaktive Checkliste über 6 Schritte (Konformitätsbewertung, technische Dokumentation, Konformitätserklärung, CE-Zeichen, Nutzerinformationen, laufende Pflichten) mit Fortschrittsbalken
- **Meldegenerator** — Meldefristenrechner nach Art. 14 CRA (24h-Frühwarnung, 72h-Meldung, Abschlussbericht) sowie ein Meldungstext-Generator mit Kopierfunktion
- **Meldeportale EU** — durchsuchbare Übersicht der nationalen CSIRTs/Kontaktstellen je EU-Mitgliedstaat für CRA-Meldungen (mit Status-Hinweis zur ENISA Single Reporting Platform)
- **RACI-Generator** — Verantwortlichkeitsmatrix für die Pflege von SBOM, Konformitätserklärung (DoC) und CE-Kennzeichnung über den Produktlebenszyklus, personalisierbar mit eigenen Team-/Rollennamen und Exportfunktion
- **Glossar** — durchsuchbare Übersicht aller im Entscheidungsbaum verlinkten Begriffe

## Eigenschaften

- Reines HTML/CSS/JavaScript, keine Build-Tools, keine externen Requests (Fonts, Tracking) — eine einzige `index.html`
- Hell-/Dunkelmodus per Umschalter im Header (kein `localStorage`, rein im Speicher der aktuellen Sitzung)
- Responsive für Desktop und Mobile (getestet ab 375px Breite)
- Design orientiert an [blog.vieten.dev](https://blog.vieten.dev/) — Editorial-Stil mit Serif/Sans/Mono-Schriftsystem, gestrichelten Trennlinien und Pill-Chips

## Nutzung

Repository klonen und `index.html` direkt im Browser öffnen — kein Server, kein Build-Schritt nötig.

```bash
git clone https://github.com/vieten-dev/cra-compliance-cockpit.git
cd cra-compliance-cockpit
open index.html   # oder im Browser öffnen
```

## Rechtlicher Hinweis

Rechtsstand: Verordnung (EU) 2024/2847 · Redaktionsstand Juli 2026; Digital Omnibus, Normen und notifizierte Stellen: Dezember 2026. Diese Übersicht dient ausschließlich der Orientierung und **ersetzt keine Rechtsberatung**.
