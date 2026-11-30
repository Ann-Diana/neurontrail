<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/logo-dark.svg">
  <img src="bilder/logo-light.svg" alt="NeuronTrail" height="80">
</picture>

[English](README.md) · **Deutsch**

**Ein Mitmachlabor, in dem du ein echtes, trainiertes neuronales Netz veränderst und siehst, was passiert.**

### ▶ Ausprobieren: [neurontrail.app](https://neurontrail.app)

Im Browser, ohne Anmeldung und ohne Vorwissen. Funktioniert auch auf dem Handy. Auch auf [Englisch](https://neurontrail.app/en/).

[![Titelbild: zwei Fahrzeuge mit schaukelnder Ladung auf einer leuchtenden Strecke](bilder/titelbild.png)](https://neurontrail.app)

---

## Worum es geht

Ein kleines neuronales Netz steuert ein Fahrzeug, an dem eine Ladung schaukelt. Auf der Strecke „Schwingende Ladung“ gibt das Netz zu früh Gas, und nach 0,8 Sekunden kippt die Ladung.

**Deine Aufgabe:** Verändere eine einzige Zahl im Netz, damit die Ladung heil im Ziel ankommt.

Zwei Fahrzeuge fahren nebeneinander: Blau mit dem Original, Gold mit deiner Änderung. Nach jedem Test erklärt das Labor in wenigen Schritten, *warum* die Fahrt so verlaufen ist. Es nennt dafür die echten Zahlen aus dem Netz.

[![Die Startansicht mit Aufgaben und Fahrbahn](bilder/start.png)](https://neurontrail.app)

## Kein ausgedachtes Spiel

Hinter dem Labor steht ein echtes, vorab trainiertes Netz:

- **7 Sensoren → 8 Neuronen → 3 Aktionen** (Bremsen, Rollen, Gas geben)
- **91 gelernte Zahlen**: 80 Gewichte und 11 Bias-Werte. Sie entscheiden zehnmal pro Sekunde, was das Fahrzeug tut.
- **1.400 Lernschritte** Training: Das Netz hat gelernt, einen regelbasierten Fahrer nachzumachen. Das Training dauerte 1,3 Sekunden.
- **Jede Testfahrt wird neu berechnet.** Der Server rechnet beide Fahrten Schritt für Schritt mit dem Netz, nichts davon ist eine vorbereitete Animation.

Im Netzbild kannst du jeden Sensor, jedes Neuron und jede Aktion antippen. Ein Steckbrief zeigt dann, worauf ein Neuron reagiert, wo es gerade steht und wofür es stimmt.

![Netzbild mit allen Verbindungen, daneben Steckbrief und Regler für die gewählte Verbindung](bilder/netz-und-steckbrief.png)

## Warum hat das (nicht) geklappt?

Nach jedem Test steht oben, was passiert ist, und darunter, warum: Schritt für Schritt mit den echten Werten aus dem Netz. Zwei Diagramme zeigen dazu den Vorsprung von „Gas geben“ und die Neigung der Ladung.

![Ergebnis eines Versuchs: „Noch nicht – aber besser“, mit Begründung in vier Schritten](bilder/versuch-mit-begruendung.png)

## Aufgaben

1. **Rette die Ladung.** Eine einzige Zahl ändern, damit die Ladung ankommt. Drei Tipps helfen, wenn du nicht weiterkommst.
2. **Hält deine Lösung?** Dieselbe Änderung auf vier fast gleichen Starts. Eine Lösung für einen einzigen Start ist noch keine gute Lösung.

★ **Zum Vergleich:** eine Fahrt, die von Anfang an gelingt.

Mit dem Schalter „Mit Details“ öffnet sich zusätzlich eine Lupe für einzelne Rechenschritte.

## Was das Labor zeigt – und was nicht

Es zeigt, wie eine einzelne Zahl die Entscheidungen eines kleinen Netzes verändert, und auch, wo eine einzelne Zahl nicht mehr reicht. Ein Beispiel dafür findest du unter „Fragen zum Labor“. Es zeigt nicht, dass sich ein Netz selbst verbessert. Die Fahrten sind vereinfachte Simulationen und lassen sich nicht auf echte Fahrzeuge übertragen.

## Datenschutz

Keine Anmeldung, kein Tracking, keine eigenen Cookies. Dein Fortschritt bleibt in deinem Browser. Einzelheiten stehen in der [Datenschutzerklärung](https://neurontrail.app/datenschutz).

## Rückmeldungen

Hast du eine Idee, eine Frage oder einen Fehler gefunden? Eröffne hier ein [Issue](../../issues) oder schreib an [neurontrail@outlook.de](mailto:neurontrail@outlook.de).

---

© 2026 Annette-D. Majchrowicz · [Impressum](https://neurontrail.app/impressum) · [Datenschutz](https://neurontrail.app/datenschutz)
