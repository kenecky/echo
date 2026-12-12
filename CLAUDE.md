# Echo – Nachmach-Spiel

Browser-Spiel: Ein kurzer Sound wird abgespielt, der Spieler macht ihn mit der eigenen Stimme nach, das Spiel bewertet die Ähnlichkeit mit 1–100 Punkten. Erst Einzelspieler, später Multiplayer.

Sprache der Oberfläche und der Kommunikation mit dem Nutzer: **Deutsch**. Der Nutzer ist kein Entwickler – Änderungen in einfachen Worten erklären. Er testet vor allem am Android-Handy (Chrome) und am PC.

## Stand

`index.html` ist der Prototyp aus dem Chat: eine einzelne Datei ohne Build-Schritt und ohne Abhängigkeiten (HTML, CSS und JS inline). Alles läuft im Browser, es gibt keinen Server.

- **Sounds:** werden per Web Audio API selbst erzeugt (`SOUNDS`-Array): Level-Up, Sirene, Boing, Ding-Dong, Fallende Bombe, Mini-Melodie, Herzschlag. Eigene Sounds kann man per Datei laden.
- **Ablauf einer Runde:** Sound anhören → Countdown 3-2-1 → Aufnahme (MediaRecorder) → Auswertung → Ergebnis mit Teilwerten und Kurvenvergleich.
- **Zeitachse / Wellenform (vom Nutzer so gewünscht, nicht ändern ohne Rückfrage):**
  - Die Nulllinie liegt in der Mitte, die Ausschläge gehen gespiegelt nach oben und unten, Balken nach Lautstärke.
  - Ein pinker Abspielstrich läuft von links nach rechts über die gesamte Zeitachse.
  - Vor und nach dem Sound liegen je `PAD = 1.5` s Ruhe, damit der Sound mittig steht und der Spieler Vorlauf hat.
  - Beim Anhören ist die Wellenform vorher grau zu sehen und wird gelb, sobald der Strich darüberläuft.
  - Bei der Aufnahme liegt die Original-Wellenform grau im Hintergrund, genau an derselben Stelle. Die Stimme des Spielers zeichnet sich gelb darüber. Die große Anzeige zählt den Vorlauf herunter und zeigt dann „Jetzt!“.
- **Bewertung:** `analyze()` + `score()`, rein in JS, Mono-Signal mit 22 050 Hz.
  - Merkmale je Frame (1024er Fenster, Hop 256): Lautstärke (RMS, dB), Tonhöhe (YIN, 70–1600 Hz, relativ zum Median, also tonartunabhängig), Nulldurchgangsrate als Maß für den Klang.
  - Stille am Anfang und Ende wird abgeschnitten. Die zeitliche Ausrichtung macht DTW.
  - Gewichtung: Melodie 55 % (skaliert damit, wie viel Tonhöhe das Original überhaupt hat), Lautstärkeverlauf 25 %, Timing 12 %, Klang 8 %. Danach eine Kurve `^0.8`, das Ergebnis wird auf 1–100 begrenzt.
  - Bisher nur mit künstlichen Signalen getestet, noch nicht mit echten Stimmen. Falsche Versuche bekommen noch eher zu viele Punkte.
- **Mikrofon:** braucht HTTPS oder localhost. In der claude.ai-Artefakt-Vorschau ist es gesperrt, deshalb gibt es dort als Ausweg einen Datei-Upload (`capture`).
- **Verlauf:** Die letzten 20 Versuche liegen in localStorage unter dem Schlüssel `nachmach-hist`.

## Wichtig

- **Rechte:** Das Repo ist öffentlich. Keine urheberrechtlich geschützten Sounds einchecken (Nintendo-Sounds, Songs, Meme-Zitate). Stattdessen selbst erzeugte Sounds, eigene Aufnahmen oder CC0-Sounds verwenden.
- Mobile first (Android Chrome), große Touch-Ziele.

## Nächste Schritte (Vorschlag)

1. GitHub Pages aktivieren und am Handy mit echter Stimme testen.
2. Bewertung mit echten Aufnahmen kalibrieren (Feedback vom Nutzer: zu streng oder zu großzügig pro Sound).
3. Code in Module aufteilen (Audio, Analyse, Oberfläche), sobald die Datei zu groß wird. Ohne Build-Schritt bleiben, solange es geht.
4. Spielmodus: mehrere Runden mit Gesamtpunkten, mehr Sounds und Sound-Pakete.
5. Multiplayer: Räume mit Code und Echtzeit-Abgleich (z. B. Supabase oder Firebase). Jeder nimmt lokal auf, nur die Punkte werden synchronisiert.
