# Echo – Nachmach-Spiel

Browser-Spiel: Ein kurzer Sound wird abgespielt, der Spieler macht ihn mit der eigenen Stimme nach, das Spiel bewertet die Ähnlichkeit mit 1–100 Punkten. Erst Einzelspieler, später Multiplayer.

Sprache der Oberfläche und der Kommunikation mit dem Nutzer: **Deutsch**. Der Nutzer ist kein Entwickler – Änderungen in einfachen Worten erklären. Er testet vor allem am Android-Handy (Chrome) und am PC.

## Stand

`index.html` ist der Prototyp aus dem Chat: eine einzelne Datei ohne Build-Schritt und ohne Abhängigkeiten (HTML, CSS und JS inline). Alles läuft im Browser, es gibt keinen Server.

- **Sounds:** 37 Stück, alle per Web Audio API selbst erzeugt (`SOUNDS`-Array, Bausteine `osc`, `notes`, `pling`, `blip`, `noise`, `filt`, `lfo`). `getBuf()` gleicht die Lautstärke an. Eigene Sounds laden gibt es nicht mehr (keine Auswahl mehr).
- **Hauptmenü:** allein oder zu zweit (mit Namen), 1/3/5/10 Sounds (zu zweit: pro Spieler). Einstellungen in localStorage `echo-cfg`.
- **Durchgang:** Sounds werden zufällig gezogen, keiner doppelt. Zu zweit abwechselnd, jeder bekommt andere Sounds (gegen Abhören). Jeder Sound wird nur einmal gehört (kein „Nur anhören“). Wird nichts gehört, darf man die Runde wiederholen.
- **Ablauf einer Runde:** „Sound abspielen“ → Countdown 3-2-1 → Aufnahme (MediaRecorder) → Auswertung → Ergebnis mit Teilwerten und Kurvenvergleich → „Weiter“.
- **Endauswertung:** Tabelle je Sound, Summe und Durchschnitt; zu zweit nebeneinander mit Sieger.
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
- **Verlauf:** Die letzten 20 Durchgänge liegen in localStorage unter `echo-runs`.

## Wichtig

- **Rechte:** Das Repo ist öffentlich. Keine urheberrechtlich geschützten Sounds einchecken (Nintendo-Sounds, Songs, Meme-Zitate). Stattdessen selbst erzeugte Sounds, eigene Aufnahmen oder CC0-Sounds verwenden.
- Mobile first (Android Chrome), große Touch-Ziele.

## Nächste Schritte (Vorschlag)

1. GitHub Pages aktivieren und am Handy mit echter Stimme testen.
2. Bewertung mit echten Aufnahmen kalibrieren (Feedback vom Nutzer: zu streng oder zu großzügig pro Sound).
3. Code in Module aufteilen (Audio, Analyse, Oberfläche), sobald die Datei zu groß wird. Ohne Build-Schritt bleiben, solange es geht.
4. ~~Spielmodus mit mehreren Runden~~ (erledigt). Offen: Sound-Pakete, noch mehr Sounds.
5. Multiplayer: Räume mit Code und Echtzeit-Abgleich (z. B. Supabase oder Firebase). Jeder nimmt lokal auf, nur die Punkte werden synchronisiert.
