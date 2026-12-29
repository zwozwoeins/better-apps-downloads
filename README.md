```
zwozwoeins proudly presents
```

# Better _iox300

Mein Android-Handy als Cockpit am E-Bike. Die App holt sich die Daten per Bluetooth direkt vom Bosch Smart System: Tempo, Akku, Reichweite, Trittfrequenz, Leistung und den Fahrmodus, der gerade eingestellt ist.

<p>
<img src="bilder/fahrt.png" width="32%" alt="Tempo 23 km/h und Akku 85 % über einem gezeichneten Radfahrer vor Bergen">
<img src="bilder/cockpit.png" width="32%" alt="Cockpit mit Tacho, Akku, Reichweite, Fahrmodus und Leistung">
<img src="bilder/abzweig.png" width="32%" alt="Karte liegt durchsichtig über den Leistungswerten, die Route biegt nach rechts ab">
</p>

*Echte App, Werte aus dem eingebauten Simulator. Die Wege auf dem rechten Bild sind erfunden.*

Rechts sieht man, was passiert, wenn man auf einen Abzweig zufährt: Die Karte legt sich durchsichtig über die Werte und verschwindet danach wieder. Man muss dafür nichts antippen.

Navigiert wird mit Zielsuche oder GPX-Datei. Sind die Kartendaten einmal auf dem Handy, geht das auch ohne Netz. Nach der Fahrt kann man nachsehen, wie viele Kilometer auf Eco, Turbo und die anderen Modi entfallen, und die Strecke als GPX speichern.

## Läuft das mit meinem Rad?

Nur mit Bosch **Smart System** und einer Bedieneinheit mit Bluetooth, zum Beispiel der LED Remote. Das ältere eBike-System 2 und andere Hersteller gehen nicht. Beim Handy reicht Android 8.

Selbst gefahren habe ich mit LED Remote (BRC3600), Kiox 300 und dem Antrieb BDU3741, Software 20.27.0. Bei anderen Kombinationen können Werte fehlen. Genau solche Rückmeldungen suche ich.

## Was noch nicht geht

Den Fahrmodus umschalten. Die App zeigt ihn an, gewechselt wird weiter am Lenker.

## Mittesten

Schreib mir an [robomopf32@gmail.com](mailto:robomopf32@gmail.com), welches Rad und welches Handy du hast. Ich muss dein Handy erst freischalten, bevor du die App installierst. Die Dateien liegen unter [Releases](https://github.com/zwozwoeins/better-apps-downloads/releases). Kostet nichts, keine Werbung, kein Konto.

Ohne Rad kannst du die App mit dem Simulator ausprobieren.

## Wie die App entsteht

**Geplant und orchestriert mit Grok Bot. Gebaut mit Grok Build. Gefahren von mir.**

Ich sage, was die App können soll. Grok Bot macht daraus Aufträge und verteilt sie, oft an mehrere Agenten gleichzeitig. Die schreiben den Code in Grok Build, Claude Code baut und prüft mit. Danach kommt das Handy an den Lenker, und unterwegs zeigt sich, ob es stimmt.

## In English

Better _iox300 turns an Android phone into a handlebar display for e-bikes with the Bosch Smart System. It reads live data over Bluetooth and navigates offline. When a turn comes up, a see-through map fades in over the ride data, then gets out of the way. I have ridden with it on a BDU3741 drive unit with an LED Remote. It can't switch assist modes yet. Planned and orchestrated with Grok Bot, built with Grok Build, ridden by me. Claude Code helps with building and review. The app itself is in German.

---

Better _iox300 ist ein unabhängiges Projekt und hat nichts mit Bosch zu tun. Bosch und Kiox sind Marken ihrer Inhaber. Kartendaten © OpenStreetMap-Mitwirkende.

Hier liegen nur die fertigen Testversionen, nicht der Quellcode. Meine zweite App, Better Screen Lock, folgt, sobald sie so weit ist.

zwozwoeins
