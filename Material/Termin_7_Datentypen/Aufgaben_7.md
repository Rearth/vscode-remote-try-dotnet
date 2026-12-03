## Aufgabe 1: Einkaufsliste

Erstellen Sie ein Array und füllen Sie seine Plätze einzeln.

1. Erstellen Sie ein `string`-Array `einkaufsliste` mit vier Plätzen.
2. Weisen Sie über die Indizes der Reihe nach `"Milch"`, `"Brot"`, `"Butter"` und `"Eier"` zu.
3. Geben Sie das Element an der dritten Stelle aus.

Die erwartete Ausgabe ist `Butter`.

---

## Aufgabe 2: Lottozahlen

Initialisieren Sie ein Array mit bekannten Werten und ändern Sie danach einen Eintrag.

1. Erstellen Sie ein `int`-Array `lottozahlen` mit den Werten `4, 8, 15, 16, 23, 42`. Verwenden Sie die Schreibweise mit `{ }`.
2. Ändern Sie die zweite Zahl auf `9`.
3. Geben Sie die erste und die letzte Zahl aus. Berechnen Sie den letzten Index mit `.Length`.

Die erwartete Ausgabe ist zuerst `4`, dann `42`.

---

## Aufgabe 3: Alle Personen begrüßen

1. Erstellen Sie ein `string`-Array `freunde` mit drei Namen.
2. Geben Sie mit `foreach` für jeden Namen eine Begrüßung in einer eigenen Zeile aus.
3. Verwenden Sie das Format `Hallo, Anna!` mit dem jeweiligen Namen.

---

## Aufgabe 4: Notendurchschnitt berechnen

1. Erstellen Sie ein `int`-Array `testNoten` mit den Werten `1, 3, 2, 1, 4`.
2. Legen Sie vor der Schleife eine `double`-Variable `summe` mit dem Startwert `0` an.
3. Addieren Sie in einer `for`-Schleife jede Note zu `summe`. Geben Sie die Summe nach der Schleife aus.
4. **Bonus:** Geben Sie auch den Durchschnitt aus (`summe / testNoten.Length`).

Die Summe ist 11, der Durchschnitt 2,2.

---

## Aufgabe 5: Tic-Tac-Toe-Feld

1. Erstellen Sie ein zweidimensionales `char`-Array `spielfeld` mit drei Zeilen und drei Spalten.
2. Füllen Sie das Feld mit Punkten (`'.'`). Platzieren Sie dann `'X'` in der Mitte und `'O'` oben links.
3. Geben Sie das Feld mit zwei verschachtelten `for`-Schleifen aus.

**Erwartete Ausgabe**

```text
O . .
. X .
. . .
```

---

## Zusatzaufgabe: Sitzplan

1. Legen Sie mit einem zweidimensionalen `int`-Array einen Sitzplan mit zwei Zeilen und vier Spalten an. Eine `0` steht für einen freien Platz, eine `1` für einen belegten.
2. Belegen Sie den vierten Platz in der ersten Zeile und den ersten Platz in der zweiten Zeile.
3. Geben Sie beide Zeilen mit verschachtelten Schleifen aus.

**Erwartete Ausgabe**

```text
0 0 0 1
1 0 0 0
```

---

## Aufgabe 6: Ampelsteuerung

1. Definieren Sie den Typ `Ampelphase` mit den Werten `Rot`, `Gelb` und `Gruen`. Setzen Sie die Typdefinition in `Program.cs` unter die Anweisungen des Hauptprogramms.
2. Erstellen Sie im Hauptprogramm die Variable `aktuellePhase` vom Typ `Ampelphase`. Weisen Sie ihr `Ampelphase.Gruen` zu.
3. Prüfen Sie mit `if`, ob die Ampel grün ist. Geben Sie in diesem Fall `Du darfst gehen!` aus.
4. Testen Sie Ihr Programm auch mit `Ampelphase.Rot`. In diesem Fall bleibt die Ausgabe leer.

---

## Aufgabe 7: Interaktives Tic-Tac-Toe

Bauen Sie das Feld aus Aufgabe 5 zu einem einfachen Spiel aus, bei dem zwei Personen abwechselnd ein Zeichen setzen.

### Spielfeld und Schleife vorbereiten

1. Erstellen Sie ein zweidimensionales `char`-Array `spielfeld` mit drei Zeilen und drei Spalten. Füllen Sie es mit Leerzeichen (`' '`).
2. Legen Sie eine `char`-Variable `aktuellerSpieler` an. Starten Sie mit `'X'`.
3. Starten Sie mit `while (true)` eine Schleife und geben Sie darin das Feld mit zwei verschachtelten `for`-Schleifen aus.

### Einen Zug einlesen und ausführen

Ergänzen Sie nach der Spielfeldausgabe in derselben Schleife die folgenden Schritte.

1. Fragen Sie den aktuellen Spieler nach Zeile und Spalte. Beide Positionen liegen zwischen `1` und `3` und werden mit genau einem Leerzeichen eingegeben, etwa `2 1`. Lesen Sie die Zeile mit `Console.ReadLine()`.
2. Zerlegen Sie die Eingabe mit `Split(' ')` und wandeln Sie die Teile mit `int.Parse` um. Ziehen Sie von beiden Zahlen `1` ab, um die Array-Indizes zu erhalten.
3. Setzen Sie das Spielzeichen an die berechnete Position im Feld. Wechseln Sie mit `if` und `else` zwischen `'X'` und `'O'`.

Für diese Version können Sie gültige Eingaben auf freie Felder voraussetzen. Beenden Sie das Spiel in der Konsole mit Strg+C.

Zum Testen spielt `X` den Zug `2 1`, danach spielt `O` den Zug `1 3`. Anschließend steht `X` in der zweiten Zeile links und `O` in der ersten Zeile rechts.

Das Skript zeigt an einem kurzen Beispiel, wie aus `2 1` die Indizes `1` und `0` entstehen. [Einen Spielzug als Text einlesen](Informatik_7_datentypen_script.md#7-einen-spielzug-als-text-einlesen)
