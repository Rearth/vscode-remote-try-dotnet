# Aufgaben zu Termin 9 – Dynamische Datentypen

## Aufgabe 1 – To-do-Liste

1. Erstellen Sie eine `List<string>` namens `aufgaben` und fügen Sie „Lernen“, „Einkaufen“ und „Schlafen“ hinzu.
2. Entfernen Sie „Schlafen“ mit `Remove`.
3. Fügen Sie „Programmieren“ mit `Insert` an Index 0 ein.
4. Sagen Sie die Reihenfolge voraus und überprüfen Sie sie mit einer `foreach`-Ausgabe.

---

## Aufgabe 2 – Notendurchschnitt

1. Speichern Sie `1.3`, `2.7`, `1.0` und `4.0` in einer `List<double>` namens `noten`.
2. Beginnen Sie mit `double summe = 0;` und addieren Sie in einer `foreach`-Schleife jede Note.
3. Teilen Sie die Summe durch `noten.Count`, wenn die Liste mindestens eine Note enthält. Geben Sie bei einer leeren Liste „Keine Noten vorhanden“ aus.
4. Testen Sie beide Fälle. Lassen Sie für den zweiten Test die `Add`-Aufrufe weg.

---

## Aufgabe 3 – Raum für einen Kurs finden

1. Speichern Sie die Paare `"INF1"` → `"B204"` und `"MAT1"` → `"A101"` in einem `Dictionary<string, string>`.
2. Speichern Sie die gesuchte Kurskennung in einer Variable `kurs`.
3. Prüfen Sie mit `ContainsKey`, ob der Kurs bekannt ist. Geben Sie den Raum oder „Kurs unbekannt“ aus.
4. Testen Sie zuerst mit `"MAT1"` und danach mit `"PHY1"`.

---

## Aufgabe 4 – Preisliste aktualisieren

1. Speichern Sie in einem `Dictionary<string, double>` die Preise für „Apfel“ (`0.99`), „Brot“ (`2.50`) und „Kaffee“ (`4.00`).
2. Lesen Sie den Brotpreis über den Schlüssel und geben Sie ihn aus.
3. Setzen Sie den Kaffeepreis per Zuweisung auf `4.50`.
4. Geben Sie mit `foreach` alle Produktnamen und ihre aktuellen Preise aus.

---

## Aufgabe 5 – Doppelte E-Mail-Adressen erkennen

1. Erstellen Sie ein `HashSet<string>` namens `emails`.
2. Fügen Sie `"a@test.de"`, dann `"b@test.de"` und dann noch einmal `"a@test.de"` hinzu.
3. Geben Sie bei jedem `Add` aus, ob der Wert neu war.
4. Geben Sie am Ende `Count` aus. Vergleichen Sie die Zahl der Eingaben mit der Zahl der gespeicherten Adressen.

---

## Aufgabe 6 – Gemeinsame Interessen

1. Befüllen Sie ein `HashSet<string>` namens `gruppe1` mit „Sport“, „Musik“ und „Reisen“.
2. Befüllen Sie `gruppe2` mit „Musik“, „Lesen“ und „Sport“.
3. Bilden Sie mit `gruppe1.IntersectWith(gruppe2)` die Schnittmenge.
4. Sagen Sie voraus, welche Interessen in `gruppe1` bleiben. Überprüfen Sie das Ergebnis mit einer `foreach`-Ausgabe.

---

## Aufgabe 7 – Druckaufträge abarbeiten

1. Erstellen Sie eine `Queue<string>` und stellen Sie „Dokument1.pdf“ und „Dokument2.pdf“ an.
2. Geben Sie mit `Peek` aus, welches Dokument als Nächstes dran ist. Prüfen Sie mit `Count`, dass beide Aufträge vorhanden sind.
3. Holen Sie mit `Dequeue` den ersten Auftrag ab und geben Sie „Drucke: “ mit dem Dateinamen aus.
4. Geben Sie den jetzt vordersten Auftrag aus.

---

## Aufgabe 8 – Ein Wort umdrehen

1. Erstellen Sie einen `Stack<char>`.
2. Durchlaufen Sie den String `"HALLO"` mit `foreach` und legen Sie jedes Zeichen mit `Push` auf den Stapel.
3. Holen Sie in einer `while`-Schleife Zeichen mit `Pop` ab, solange `Count > 0` gilt.
4. Geben Sie jedes Zeichen mit `Console.Write` direkt hinter dem vorherigen aus.

**Kontrolle:** Die Ausgabe lautet `OLLAH`.
