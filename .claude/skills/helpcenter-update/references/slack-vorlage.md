# Slack-Wochenübersicht

Pro Lauf eine **Hauptnachricht** in #helpcenter (`C0CQD95E87M`) und **eine Antwort im Thread**. Die Hauptnachricht muss für sich verständlich sein: Lora entscheidet daraus, was sie freigibt und was sie beantwortet. Im Thread stehen die Belege dafür. Auf Deutsch, keine Direktnachricht.

## Die wichtigste Regel: für einen Menschen schreiben

Wer die Nachricht liest, kennt die Tickets nicht. Jede Zeile sagt in Alltagssprache, **was sich in der App geändert hat** oder **was gefragt ist**.

- **Keine Ticketnummer ohne Inhalt.** Falsch: „TEC-3791: Gilt das auch für die Status-Reiter?" Richtig: „Die KI-Hinweise in den Eingangsrechnungen haben neue Namen. Gilt das auch für die Reiter oben (Offen, Manuell, …)?"
- Ticketnummern stehen nur im Thread, als Link hinter der Beschreibung.
- Lieber eine Zeile länger als unverständlich. Trotzdem knapp: ein Satz pro Punkt, kein Fülltext.
- Begriffe aus der Oberfläche fett und wörtlich, wie in der App.
- Eine Frage, die du selbst klären kannst (in der App nachsehen, im Code nachlesen), stellst du nicht. Du klärst sie und schreibst das Ergebnis in den Thread.

## Ablauf

1. Hauptnachricht mit `slack_send_message` an `C0CQD95E87M`. Den zurückgegebenen `message_ts` merken.
2. Thread-Antwort mit `slack_send_message` an denselben Kanal und `thread_ts: <message_ts>`.
3. Klappt der Thread-Post nicht, die Details nicht in den Kanal posten, sondern im Ergebnis des Laufs melden.

Der Slack-Connector nimmt normales Markdown: `**fett**`, `[Linktext](https://…)`, Listen mit `-` oder `1.`.

## Links

- **Freigeben im Mintlify-Editor** (Hauptlink für jede Änderung): `https://app.mintlify.com/limetax/limetax/editor/<branch>`, den `/` im Branchnamen als `%2F`. Beispiel: `https://app.mintlify.com/limetax/limetax/editor/helpcenter%2Fwoche-2026-kw51`. Dort prüft und veröffentlicht Lora.
- **Helpcenter-Seite (live):** `https://help.limetax.de/<pfad ohne .mdx>`. Neue Seiten gibt es erst nach dem Veröffentlichen, deshalb bei neuen Seiten keinen Live-Link.
- **Ticket:** `https://linear.app/limetax/issue/TEC-XXXX`, nur im Thread.
- **GitHub-PR oder Compare-Link:** nur im Thread, als Zusatz.

## Hauptnachricht (im Kanal)

```
**Helpcenter-Woche KW <NN>** · <TT.MM.> – <TT.MM.JJJJ>

**Relevante Änderungen (<n>)**
1. **<Neue Seite | Seite angepasst>: <Thema in 2–5 Wörtern>.** <Was sich für die Kanzlei in der App geändert hat, ein Satz.> [Im Editor prüfen](<Mintlify-Link>)
2. …

**Rausgefiltert (<n>)**, keine sichtbare Änderung für Kanzleien:
- <n> Fehlerbehebungen, z. B. <ein verständliches Beispiel>
- <n> Ava arbeitet besser, ohne neue Bedienung, z. B. <Beispiel>
- <n> technische Umbauten ohne Oberfläche, z. B. <Beispiel>
- <n> noch nicht für alle freigeschaltet oder läuft im Hintergrund, z. B. <Beispiel>
Jedes Ticket mit einem Satz steht im Thread.

**Fragen an Lora (<n>)**, bitte im Thread antworten:
1. <Kontext in einem Satz: was ist in der App so.> <Die Frage, mit Ja/Nein oder einem Satz beantwortbar?>

Details, Seiten und Screenshots im Thread 👇
```

Reihenfolge der relevanten Änderungen: neue Seiten zuerst, dann angepasste Seiten. Kleine Änderungen aus dem Sammel-Branch verlinken alle auf denselben Editor-Link. Gruppen bei „Rausgefiltert" ohne Tickets weglassen. Keine Fragen: Abschnitt durch „Keine Fragen an Lora." ersetzen.

## Thread-Antwort (Details)

```
**Releases** <v…> bis <v…> · <n> Tickets

**Relevante Änderungen im Detail**
**1. <Thema>** ([Editor](<Mintlify-Link>))
- In der App: <was neu oder anders ist, 1–2 Sätze, Oberflächenbegriffe fett>
- Im Helpcenter: <neue Seite „Titel" | neuer Abschnitt „…" auf [Seitentitel](<Live-Link>)> [+ weitere Seiten]
- Screenshots: <n neu | n ersetzt | keiner nötig | n offen: was fehlt>
- Tickets: [TEC-XXXX](<Linear-Link>) <Ticket-Titel auf Deutsch, kurz>

**Rausgefiltert im Detail**
**Fehlerbehebungen (<n>)**
- <Was wieder funktioniert, ein Satz> ([TEC-XXXX](…))
**Ava arbeitet besser (<n>)**
- …
**Technische Umbauten (<n>)**
- …
**Noch nicht freigeschaltet oder im Hintergrund (<n>)**
- …

[**Zurückgestellt (<n>)**
- <Was es ist, warum noch nicht im Helpcenter, wann es nachkommt> ([TEC-XXXX](…))]

[**Selbst geklärt**
- <Frage, die du beantwortet hast, und die Antwort>]

[**Aus dem Thread der Vorwoche**
- <was umgesetzt wurde>]
```

## Regeln

- Jeder Eintrag unter „Rausgefiltert im Detail" ist ein verständlicher Satz, kein Stichwort. Mehrere Tickets zum selben Thema dürfen eine Zeile teilen.
- Höchstens drei Fragen an Lora. Jede Frage beginnt mit dem Kontext.
- Keine Kanzleinamen, keine Personen.
- Keine Releases: nur die Hauptnachricht `**Helpcenter-Woche KW <NN>:** keine Production-Releases seit <Datum>.` ohne Thread.
- Der nächste Lauf liest **den Thread** der letzten Hauptnachricht (`slack_read_thread`), weil Loras Antworten dort stehen.
