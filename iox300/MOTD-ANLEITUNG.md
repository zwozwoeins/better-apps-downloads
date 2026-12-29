# Startnachricht setzen

Die App lädt `iox300/motd.json` aus diesem Repo und zeigt eine Nachricht als kleine Karte. Ohne Nachricht steht dort:

```json
{ "messages": [] }
```

## Nachricht setzen

1. `iox300/motd.json` bearbeiten:

```json
{
  "messages": [
    {
      "id": "2027-01-wartung",
      "title": "Server-Wartung",
      "text": "Am Samstag kann die Routenberechnung kurz ausfallen.",
      "link": "https://example.org/mehr",
      "validUntil": "2027-01-31"
    }
  ]
}
```

2. Prüfen, ob die Datei gültiges JSON ist: `python3 -m json.tool iox300/motd.json`
3. Committen und pushen.

## Felder

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ja | Eindeutig, höchstens 64 Zeichen. Wer die Karte ausblendet, sieht diese `id` nie wieder. Für eine neue Nachricht immer eine neue `id` nehmen. |
| `title` | ja | Überschrift, höchstens 80 Zeichen |
| `text` | ja | Reiner Text, höchstens 600 Zeichen, `\n` für eine neue Zeile. Kein HTML, kein Markdown. |
| `link` | nein | Nur `https://`, höchstens 300 Zeichen |
| `validUntil` | nein | Letzter Tag, z. B. `2027-01-31` |
| `minVersionCode`, `maxVersionCode` | nein | Nur für diese App-Versionen (Zahl ohne Anführungszeichen, 0.5.26 ist 76) |
| `variant` | nein | `standard` oder `hobby` (Tester). Ohne Angabe für beide. |

Stehen mehrere Nachrichten da, zeigt die App die erste passende, die noch nicht ausgeblendet wurde. Höchstens 10 Einträge, die Datei höchstens 16 KB.

## Gut zu wissen

- Die App fragt höchstens alle 6 Stunden nach. Eine Änderung kommt also verzögert an, und eine zurückgezogene Nachricht kann noch einige Stunden sichtbar sein. GitHub selbst hält die Datei zusätzlich einige Minuten im Zwischenspeicher.
- Sie erscheint nur im Stand, nie während der Fahrt. Sie ist also nichts für Eiliges.
- Bei einem Tippfehler (kaputtes JSON, falsches Datum) zeigt die App einfach nichts.
- Nichts Persönliches hineinschreiben, das Repo ist öffentlich.
- Entfernen: Liste wieder leeren (`{ "messages": [] }`).
