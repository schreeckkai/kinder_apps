# 🧒 Kinder-Apps

Kleine Spiele und Apps für meine Tochter und die Patenkinder. Jede App ist eine einzelne HTML-Datei: herunterladen, im Browser öffnen, losspielen. Läuft offline auf Handy, Tablet und Computer, ohne Installation und ohne Werbung.

## 🚗 Parkplatz-Puzzle

[`Parkplatz_Puzzle.html`](Parkplatz_Puzzle.html) – Parkplatz-Schiebepuzzle im Rush-Hour-Prinzip: Autos und Lkw können nur vorwärts und rückwärts fahren. Schiebe sie so hin und her, dass das rote Auto die Ausfahrt rechts erreicht.

- **360 Level** in 6 Stufen (Warm-up → Fuchs → Profi → Knifflig → Schwer → Meister), alle per BFS-Solver generiert und garantiert lösbar
- Fahrzeuge mit dem Finger ziehen oder antippen und mit Pfeiltasten fahren
- Sterne pro Level, Zug-zurück-Button, Neustart, Fortschritt wird automatisch im Browser gespeichert
- Sound (abschaltbar), Konfetti beim Sieg 🎉

## 🦉 Zahlenblöcke & Recheneule

[`Zahlenbloecke_Recheneule.html`](Zahlenbloecke_Recheneule.html) – Lernapp-Welt für die 1. Klasse mit 6 Spielen, gebaut nach den besten Ideen aus internationalen Mathe-Schulbüchern (siehe [mathe-buecher-der-welt/](mathe-buecher-der-welt/)):

- 🇸🇬 **Zerlege-Insel**: Number Bonds wie in Singapur – Zahlen zerlegen, Zahlenhaus, „verliebte Zahlen“ zur 10
- 🇳🇱 **Zahlenstrahl-Sprünge**: der Frosch springt Plus- und Minusaufgaben, Stufe 3 mit leerem Zahlenstrahl wie in den Niederlanden
- 🇯🇵 **Abakus-Abenteuer**: Soroban-Perlen schieben, Zahlen bis 20, Zehnerübergang
- 🇺🇸 **Recheneules Fragerunde**: Number Talks – erst rechnen, dann den eigenen Rechenweg wählen, die Eule erklärt ihn
- 🇺🇸 **Bilder-Rätsel**: erst schätzen, dann antippen und nachzählen, Profi-Stufe mit Fünfer-Reihen
- 🌍 **Muster-Legemeister**: Formenmuster und Zahlenfolgen fortsetzen

Jedes Spiel hat 3 Level, Sterne werden gesammelt, die Recheneule liest jede Anweisung vor (abschaltbar), Fortschritt wird im Browser gespeichert. Abgestimmt auf den Lehrplan Mathematik Klasse 1 in Rheinland-Pfalz (Zahlenraum 20, Zahlzerlegungen, Plus/Minus am Zahlenstrahl, Tausch- und Umkehraufgaben, Muster).

## 🏁 Mathe-Rennen

[`Mathe_Rennen.html`](Mathe_Rennen.html) – Schnell-Entscheidungs-Rennen für die 1. Klasse mit der Retrowave-Grafik aus dem großen Mathe-Racer: Vor jedem der 10 Tore erscheint eine Aufgabe, und das Auto muss schnell in die Spur mit der richtigen Antwort gelenkt werden. Richtig bedeutet Vollgas, falsch heißt: Der Rivale zieht vorbei. Wer zuerst im Ziel ist, gewinnt.

- 5 Strecken: ➕ Plus bis 10, ➕ Plus bis 20 (mit Zehnerübergang), ➖ Minus bis 20, ⚖️ Welche Zahl ist am größten?, 🎲 Alles gemischt
- 3 Tempi: Entspannt, Normal, Turbo
- Steuern mit den ◀ ▶ Buttons, den Pfeiltasten oder durch Tippen auf die Spur
- Jede Aufgabe wird vorgelesen (abschaltbar über den 🔊 Knopf)
- Autos als Vektorgrafik mit Neon-Rückleuchten und Auspuffflammen, sie neigen sich beim Spurwechsel

### Direkt spielen über GitHub Pages

1. Im Repository **Settings → Pages** öffnen
2. Bei **Source** den Branch `main` und das Root-Verzeichnis wählen
3. Danach sind die Apps erreichbar unter:
   `https://schreeckkai.github.io/kinder_apps/Parkplatz_Puzzle.html`
   `https://schreeckkai.github.io/kinder_apps/Zahlenbloecke_Recheneule.html`
   `https://schreeckkai.github.io/kinder_apps/Mathe_Rennen.html`

Alternativ: Datei über den Direktlink öffnen, `Raw`-Ansicht wählen, herunterladen und im Browser öffnen.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
