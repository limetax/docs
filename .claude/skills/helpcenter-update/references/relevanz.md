# Tickets einteilen: groß, klein, rausgefiltert

Dies ist die verbindliche Anleitung, nach der du jedes Ticket eines Production-Releases einordnest. Lies sie vor jedem Lauf ganz.

## Für wen das Helpcenter ist

Das Helpcenter ist für die Menschen in Steuerberatungskanzleien, die mit der Limetax App (ava.limetax.de) arbeiten: Steuerberater:innen, Steuerfachangestellte, Kanzleimitarbeitende. Sie wollen wissen, **wo sie klicken, was sie sehen und was sie tun müssen**. Wie die App intern funktioniert, interessiert sie nicht.

Leitfrage für jedes Ticket:

> **Sieht, klickt oder tut eine Kanzleimitarbeiterin nach diesem Release etwas anders als vorher?**

Nein → rausgefiltert. Ja → klein oder groß.

## Die drei Kategorien

| Kategorie | Bedeutung | Was du tust |
| --- | --- | --- |
| **Groß** | Neue Funktion oder neuer Ablauf, der eine eigene Seite oder einen eigenen, längeren Abschnitt braucht | Eigener Branch und eigener PR pro Funktion |
| **Klein** | Sichtbare Änderung, die in eine bestehende Seite passt | Commit im Sammel-Branch der Woche |
| **Rausgefiltert** | Keine sichtbare Änderung für Kanzleien | Nur Ticketnummer und 1–3 Wörter Grund in Slack |

Dazu gibt es einen Sonderfall, den du nur benutzt, wenn er wirklich zutrifft: **Offen** (siehe unten). Ziel: höchstens drei offene Tickets pro Woche.

## Entscheidung in vier Schritten

Gehe die Schritte der Reihe nach durch. Der erste Schritt, der greift, entscheidet.

### 1. Ist es für alle Kanzleien live?

Rausgefiltert, wenn eines davon zutrifft:

- Die Funktion steckt hinter einem Feature-Flag oder ist nur für ausgewählte Kanzleien freigeschaltet. Hinweise: Ticket nennt „flag", „gate", „behind", „selected advisories", „beta", oder der Code in `limetax/atlas` prüft ein Flag.
- Nur Limetax-intern sichtbar: HQ, Admin-Oberflächen, Monitoring, interne Werkzeuge.

Offen, wenn: Das Ticket steht noch auf einem offenen Status („To Test", „In Review") oder die Kommentare sagen, dass es auf Production noch nicht getestet oder abgenommen ist.

### 2. Ändert sich etwas, das die Kanzlei sieht oder bedient?

**Sichtbar** (weiter zu Schritt 3):

- neuer oder geänderter Button, Menüpunkt, Reiter, Filter, Spalte, Feld, Dialog, Einstellung
- umbenannter Begriff, Status, Tag oder Badge
- anderer Klickweg oder andere Reihenfolge
- neue oder geänderte Meldung, auf die die Kanzlei reagieren muss (Fehlermeldung, Sperre, Hinweis mit Handlungsaufforderung)
- neue Grenze, an die man stößt (z. B. „bereits gebuchte Belege lassen sich nicht erneut übertragen")
- Fehlerbehebung, die einen im Helpcenter beschriebenen Workaround oder eine beschriebene Einschränkung überflüssig macht
- neues sichtbares Element im Chat mit Ava: Rückfrage mit Auswahl, Karte, Freigabe-Button, aufklappbare Zeile, Vorschau

**Nicht sichtbar** (→ rausgefiltert):

- **Ava wird besser, ohne dass sich die Bedienung ändert.** Ava liest mehr Tabellenblätter, versteht weitere Dateiformate, rechnet genauer, antwortet schneller, nutzt ein neues internes Werkzeug, findet mehr in DATEV. Die Kanzlei fragt Ava genauso wie vorher.
- Fehlerbehebung, die nur das Sollverhalten wiederherstellt, das schon so im Helpcenter steht.
- Performance, Stabilität, Timeouts, Ladezeiten.
- Technik: Refactoring, Migrationen, Logging, Tests, CI, Infrastruktur, Analytics, Sicherheitsupdates ohne sichtbare Änderung.
- Abläufe, die automatisch im Hintergrund laufen, ohne dass die Kanzlei etwas anderes sieht (z. B. ein Import wird intern in Teilen verarbeitet).

Im Zweifel bei Ava-Tickets: Such im Code nach neuen deutschen Texten in `apps/web/src/lib/i18n/locales/de/*.ts`. Gibt es keine neuen sichtbaren Texte, ist es fast immer rausgefiltert.

### 3. Gibt es eine Seite, in die es passt?

Bereiche, die bewusst **keine** Helpcenter-Seite haben: Aufträge, Lohn, BWA, Angebote und Verträge, Dokumentübersetzung, PDF-Tabellen, Meldungen, Mandantenportal, Nutzerverwaltung. Tickets aus diesen Bereichen sind **rausgefiltert** mit dem Grund „Bereich ohne Seite". Lege dafür keine Seite an.

Sonst suche die passende Seite: `docs.json` lesen, dann `git grep -n -i "<Begriff aus der App>"`.

### 4. Klein oder groß?

**Klein**, wenn die Änderung in eine bestehende Seite passt mit höchstens:

- einem neuen oder geänderten Schritt in `<Steps>`, oder
- einem Absatz bzw. einem Accordion-Eintrag, oder
- dem Austausch von Begriffen (dann **alle** Seiten nachziehen, die den alten Begriff nennen), oder
- einem neuen oder ersetzten Screenshot.

Typisch: Spalte oder Filter ergänzt, Button umbenannt, Meldung neu, Workaround entfällt, zusätzliche Option in einem bekannten Dialog.

**Groß**, wenn eines davon zutrifft:

- Es entsteht eine neue Aufgabe, nach der jemand eigens suchen würde (Titel-Test aus `AGENTS.md`: Würde jemand genau das ins Suchfeld tippen?).
- Neuer Menüpunkt, neuer Bereich oder neue Ansicht in der App.
- Eine bestehende Seite müsste zu mehr als etwa einem Drittel umgeschrieben werden, oder der Ablauf auf der Seite stimmt grundsätzlich nicht mehr.
- Mehrere Tickets ergeben zusammen eine neue Funktion.

Groß heißt nicht automatisch neue Seite. Prüfe zuerst, ob ein eigener Abschnitt auf einer bestehenden Seite reicht. Eine neue Seite folgt einem der vier Muster aus `AGENTS.md` (Übersicht, Anleitung, Konzept, Troubleshooting) und hat 300–600 Wörter.

## Offen (nur im Ausnahmefall)

Nimm ein Ticket nur dann in „Offen", wenn

- es nicht abgenommen ist (Schritt 1), oder
- du nach Ticket, Kommentaren, verlinktem PR **und** Code nicht sagen kannst, was die Kanzlei sieht.

Schreib dazu genau eine Frage, die Lora mit einem Satz beantworten kann. „Relevanz unklar" ohne Frage ist nicht erlaubt. Hast du etwas als klein oder groß erkannt, schreibst du es in diesem Lauf. „Relevant, aber in diesem Lauf nicht geschrieben" gibt es nicht.

## Mehrere Tickets, eine Änderung

Backend- und Oberflächen-Ticket derselben Funktion gehören zusammen: eine Kategorie, ein Eintrag, alle Ticketnummern. Dasselbe Linear-Projekt allein reicht dafür nicht. Jedes Ticket wird trotzdem gezählt.

## Tickets lesen

- Titel mit `[Idee]`, `[Fehler]`, `[Support]` stammen aus Kanzlei-Feedback. Die eigentliche Lösung steht oft erst in den Kommentaren oder im verlinkten PR.
- Englische Tickettitel beschreiben die Technik. Die Begriffe in der App sind Deutsch: Übernimm sie aus `apps/web/src/lib/i18n/locales/de/*.ts`, nie aus einer eigenen Übersetzung.
- Kanzleinamen, Personen und E-Mail-Adressen aus Tickets landen nirgends: nicht im Helpcenter, nicht im Commit, nicht in Slack.

## Kalibrierung: echte Fälle aus den Läufen im Dezember 2026

| Ticket | Inhalt | Kategorie | Warum |
| --- | --- | --- | --- |
| TEC-3767, TEC-3768 | Excel-Vorschau im Chat mit Spaltenbuchstaben, Tabellenblättern, Bearbeitungsleiste | Groß | Neue Ansicht, eigene Suchanfrage |
| TEC-3791 | KI-Tags umbenannt („Ohne Historie" → „Keine Historie gefunden") | Klein | Begriffe, alle Seiten mit dem alten Begriff nachziehen |
| TEC-3675 | Neue Spalte Eingangsdatum in den Rechnungslisten | Klein | Eine Spalte, bestehende Seiten |
| TEC-3821 | Bereits in DATEV gebuchte Belege werden beim Stapel-Senden blockiert | Klein | Neue Grenze mit Meldung, `export/stapel-uebertragen` |
| TEC-3790 | Fertige Recherche-Zeile im Chat aufklappbar | Klein | Neues sichtbares Chat-Element, bestehende Seite |
| TEC-3607, TEC-3608 | Ava liest Excel-Markierungen, Notizen, Formeln | Rausgefiltert | Ava wird besser, Bedienung gleich |
| TEC-3745 | DUO-Import großer Bestände in Teilen | Rausgefiltert | Läuft im Hintergrund |
| TEC-3831 | DATEV-Verbindung auf der Mandantenseite wieder korrekt | Rausgefiltert | Fix stellt dokumentiertes Sollverhalten her |
| TEC-3445 | KI-Vorschlag-Badge für Kostenstelle | Rausgefiltert | Feature-Flag |
| TEC-3665 ff. | Mandantenportal: Upload, Registrierung | Rausgefiltert | Bereich ohne Seite |
| TEC-3711 | DUO-Anmeldeseite, SmartCard-Login auf Production nicht getestet | Offen | Nicht abgenommen |

## Ergebnis pro Ticket

Halte für jedes Ticket fest, bevor du schreibst:

```
TEC-XXXX | groß/klein/rausgefiltert/offen | Grund in höchstens 12 Wörtern | Seite(n) | Screenshot nötig ja/nein
```

Zähle am Ende nach: groß + klein + rausgefiltert + offen = Zahl der Tickets in den Releases.
