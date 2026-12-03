# Skript: Strukturierte Datentypen in C# (Arrays und Enums)

Stellen Sie sich ein Programm vor, das die Ergebnisse einer Prüfung speichert. Für fünf Studierende braucht es fünf Noten. Die Werte gehören zu derselben Prüfung und sollen gemeinsam ausgewertet werden. Trotzdem muss das Programm gezielt auf eine einzelne Note zugreifen können, etwa wenn bei der Eingabe ein Fehler unterläuft. Ein **Array** gibt dieser Sammlung einen gemeinsamen Namen und jeder Note einen eigenen Platz.

Bei einer Bestellung stellt sich eine andere Frage. Für die Kundin ist entscheidend, ob die Bestellung gerade neu ist, bearbeitet wird oder schon versendet wurde. Das Programm braucht dafür einen Wert, dessen Bedeutung sich direkt lesen lässt. Ein **Enum** definiert die Namen, die wir für solche Zustände verwenden. Der konkrete Bestellstatus steht anschließend in einer Variable dieses Typs.

Beim Lesen lohnt es sich, für jedes Beispiel zwei Fragen auseinanderzuhalten. Welche Informationen speichert das Programm gerade? Und welche Anweisung liest oder ändert diese Informationen als Nächstes? Beim Array können Sie die Plätze als kleine Tabelle aufzeichnen. Bei einer Schleife hilft es, nach jedem Durchlauf den Zähler und die geänderten Werte zu notieren. So lässt sich auch ein längeres Programm in kleinen Schritten nachvollziehen.

- **Abschnitte 2 und 3** erklären, wie Sie ein Array anlegen, einzelne Plätze lesen und Werte ändern.
- **Abschnitte 4 und 5** zeigen, wie Schleifen eine ganze Reihe oder eine Tabelle verarbeiten.
- **Abschnitte 6 und 7** führen benannte Zustände ein und zeigen, wie ein Konsolenprogramm aus einem Text die Position für einen Spielzug ermittelt.

Für die Beispiele reichen Variablen, Bedingungen, einfache Schleifen und die Konsolenausgabe. Probieren Sie die Beispiele mit Konsolenausgabe einzeln in einer C#-Konsolendatei aus. Viele Blöcke verwenden erneut Namen wie `noten` oder `matrix`, weil sie dieselbe Idee in einer anderen Form zeigen. Wenn ein Block auf einem vorherigen Beispiel aufbaut, steht das im Text. Ändern Sie beim Ausprobieren jeweils einen Wert oder eine Bedingung und vergleichen Sie Ihre Vorhersage mit der Ausgabe. [Arbeitsumgebung aus Termin 1](../Termin_1_Intro/Informatik_1_intro_script.md)

## 1. Problemstellung und Motivation

Bisher haben wir Werte wie eine ganze Zahl, einen Wahrheitswert oder einen Text in Variablen gespeichert. Für eine einzelne Angabe ist ein eigener Name sinnvoll. `temperatur` kann beispielsweise die aktuelle Messung bezeichnen. Zeichnet eine Wetterstation jede Stunde eine Temperatur auf, entsteht eine Messreihe. Bei der Auswertung wollen wir vielleicht eine bestimmte Stunde ansehen, den größten Wert finden oder alle Werte zusammen darstellen. Die Messungen brauchen dafür eine Reihenfolge und dieselbe Art von Zugriff.

Dasselbe Muster begegnet uns bei den Matrikelnummern eines Semesters, den Pixeln eines Bildes und den Noten einer Gruppe. In jedem Fall hat der einzelne Eintrag eine Bedeutung. Durch die Anordnung in einer gemeinsamen Struktur können wir zusätzlich beschreiben, welche Einträge zusammengehören und wie sie verarbeitet werden sollen.

### Viele Werte unter einem Namen

Für fünf Noten könnten wir fünf Variablen anlegen. Die Ziffer im Variablennamen hilft uns beim Lesen, etwa um `note1` und `note2` zu unterscheiden. In der Rechnung schreiben wir jeden der fünf Namen ausdrücklich hin.

```csharp
int note1 = 1;
int note2 = 3;
int note3 = 2;
int note4 = 1;
int note5 = 2;

Console.WriteLine(note1 + note2 + note3 + note4 + note5);
```

Die Ausgabe ist `9`. Kommt eine sechste Note hinzu, brauchen wir eine weitere Variable und einen zusätzlichen Summanden in der letzten Zeile. Bei 100 Noten müssten wir 100 Namen vergeben und jeden in der Rechnung aufführen. Wollten wir zusätzlich die kleinste Note finden, müssten wir die Namen auch in dieser Auswertung einzeln berücksichtigen. Die Anzahl der Noten würde so an mehreren Stellen im Programm stecken.

Mit einem **Array** (deutsch: Feld) bekommt die ganze Notenreihe einen Namen, etwa `noten`. Die Nummer eines Platzes kann dann als Zahl im Programm mitgeführt werden. Eine Schleife kann mit dem ersten Platz beginnen, denselben Rechenschritt an jedem weiteren Platz ausführen und am Ende der Reihe aufhören. Dadurch hängt die Anzahl der Wiederholungen von den Daten ab. Dieselbe Schleife lässt sich für ein Array mit fünf Noten und für ein Array mit 100 Noten verwenden.

## 2. Das Array (Feld)

Stellen Sie sich eine Reihe nummerierter Schubladen vor. Jede Schublade hat Platz für eine Note. Ein solcher Platz im Array heißt **Element**, seine Nummer heißt **Index**. Wenn Sie den Index kennen, können Sie den Platz direkt auswählen. Der dort gespeicherte Wert kann sich später ändern, etwa wenn eine Note korrigiert wird. Die Nummer des Platzes bleibt dabei dieselbe.

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Note | 1 | 3 | 2 | 1 | 2 |

- **Elementtyp.** Alle Plätze haben denselben deklarierten Typ. In einem `int`-Array speichern wir ganze Zahlen. Weil für jeden Platz dieselbe Regel gilt, kann das Programm mit jeder gelesenen Note rechnen. Die Namen der Studierenden würden wir beispielsweise in einem Array für Texte speichern.
- **Feste Länge.** Beim Erstellen steht fest, wie viele Plätze genau dieses Array hat. Danach können wir Werte auf den vorhandenen Plätzen austauschen. Falls mehr Plätze gebraucht werden, können wir ein größeres Array erstellen und die bisherigen Werte hineinkopieren.
- **Reihenfolge.** Wie beim String zählen wir in unseren Arrays ab `0`. In der Tabelle ist die dritte Note unter Index `2` abgelegt. Die Reihenfolge entsteht durch die Zuordnung zu den Plätzen, etwa durch die Reihenfolge bei der Eingabe.

Eine Reihe mit einem Index pro Element heißt **eindimensionales Array** oder **1D-Array**. Man kann sich den Index als Abstand vom ersten Platz merken. Der erste Platz ist null Schritte entfernt, der zweite einen Schritt. Umgekehrt entspricht Index `3` dem vierten Platz.

An den Indizes `0` und `3` steht in der Tabelle jeweils der Wert `1`. Wenn wir die vierte Note korrigieren, wählen wir Index `3`. Der gleiche Wert an Index `0` gehört zu einem anderen Eintrag und bleibt dabei erhalten. Diese Trennung zwischen Platz und Inhalt brauchen wir später bei jedem Lesen und Schreiben.

## 3. Eindimensionale Arrays (1D)

### 3.1 Eine Array-Variable deklarieren

Eine **Deklaration** legt den Typ und den Namen der Variable fest. Die eckigen Klammern hinter dem Elementtyp machen aus `int` den Array-Typ `int[]`.

```csharp
int note;     // Variable für eine ganze Zahl
int[] noten;  // Variable für ein Array aus ganzen Zahlen
```

Lesen Sie beide Zeilen von links nach rechts. `int note;` kündigt eine Variable für eine ganze Zahl an. `int[] noten;` kündigt eine Variable für eine ganze Reihe von Plätzen an, die jeweils eine ganze Zahl aufnehmen. `int` ist in der zweiten Zeile der **Elementtyp** und die leeren Klammern gehören zur Typangabe. Mit `string[]`, `double[]` oder `bool[]` lassen sich nach demselben Muster andere Elementtypen wählen.

Die Deklaration gibt dem Compiler den Typ und den Namen für die weitere Verwendung. Sie lässt offen, wie viele Plätze später gebraucht werden. Bis zur ersten Zuweisung gibt es für die lokale Variable `noten` noch keinen Wert, mit dem das Programm arbeiten kann. Wenn Sie versuchen, die Variable vorher zu lesen, meldet der Compiler einen Fehler. Im nächsten Schritt erzeugen wir das dazugehörige Array und weisen es der Variable zu.

### 3.2 Das Array erstellen

Mit `new` erstellen wir ein Array. In `new int[5]` steht die Anzahl der Plätze in den Klammern. Die Laufzeitumgebung legt das Array im verwalteten Speicher an, dem sogenannten *Heap*. Erst wenn der Ausdruck auf der rechten Seite ausgewertet ist, erhält `noten` durch die Zuweisung den Verweis auf das erstellte Array.

```csharp
int[] noten;
noten = new int[5];
```

Die Anzahl darf auch in einer schon vorhandenen Variable stehen, etwa als `new int[anzahl]`. Das ist hilfreich, wenn sich erst beim Ausführen des Programms ergibt, für wie viele Personen Noten erfasst werden. Sobald `new` ausgeführt wird, steht die Länge für das erstellte Array fest.

C# belegt beim Erstellen jeden Platz mit dem **Standardwert** des Elementtyps. Direkt nach der Zuweisung enthält `noten` somit fünf Nullen. Würden wir einen der Plätze unmittelbar danach lesen, bekämen wir dort bereits den Wert `0`. Dafür muss die Zuweisung an die lokale Variable bereits erfolgt sein, wie in Abschnitt 3.1 beschrieben.

| Elementtyp | Standardwert |
|---|---|
| `int`, `double` | `0` |
| `bool` | `false` |
| `char` | `'\0'` (das Nullzeichen) |
| `string` und andere Referenztypen | `null` |

Bei einem `string`-Platz bedeutet `null`, dass noch kein Text hinterlegt ist. `""` ist ein vorhandener Text mit Länge null. Bei einem `char`-Array belegt das Nullzeichen `'\0'` jeden Platz. Für ein sichtbares Platzhalterzeichen wie einen Punkt müssen Sie den Platz ausdrücklich mit `'.'` belegen.

Bei Zahlen hängt die Bedeutung des Standardwerts vom Anwendungsfall ab. Eine Temperatur von null Grad kann ein echtes Messergebnis sein. Eine `0` in der Notenreihe könnte nach unserer eigenen Vereinbarung für „noch keine Note vergeben“ stehen. Wenn Sie die `0` als Platzhalter verwenden, muss eine spätere Auswertung diese Bedeutung berücksichtigen. Andernfalls würde beim Durchschnitt auch ein noch nicht belegter Platz mitzählen.

### 3.3 Deklaration und Initialisierung verbinden

Wenn die Anzahl der Plätze beim Anlegen bekannt ist, können wir die Deklaration und die Zuweisung in einer Anweisung verbinden. Das ist nützlich, wenn der Platzbedarf schon feststeht und die konkreten Werte erst später eintreffen. Sind die Startwerte bereits bekannt, geben wir sie mit einem **Initialisierer** in geschweiften Klammern an. Beim Lesen eines Beispiels zeigt Ihnen der rechte Teil der Anweisung also entweder, wie viele Plätze vorbereitet werden, oder mit welchen Werten sie starten.

```csharp
int[] noten = new int[5];
string[] namen = { "Anna", "Ben", "Clara" };
```

Die erste Zeile hat die gleiche Wirkung wie die zwei Anweisungen aus Abschnitt 3.2. Das Array hat fünf Plätze für ganze Zahlen, die mit `0` beginnen. In der zweiten Zeile zählt C# drei durch Kommas getrennte Werte. Sie werden in der angegebenen Reihenfolge auf die Plätze mit den Indizes `0`, `1` und `2` verteilt. C# kennt den Elementtyp aus `string[]`. Bei dieser Deklaration kann daher der Zusatz `new string[]` vor den geschweiften Klammern entfallen.

Wenn wir beim Entwickeln im Initialisierer einen weiteren Namen aufführen, erzeugt diese Anweisung beim nächsten Ausführen ein Array mit vier Plätzen. So bleiben Anzahl und Startwerte bei dieser Schreibweise automatisch aufeinander abgestimmt.

### 3.4 Elemente lesen und ändern

Beim Zugriff steht der Index in eckigen Klammern hinter der Variable. In einem Ausdruck wie `namen[0]` wählt C# zuerst das Array aus, auf das `namen` verweist, und dann den Platz mit Index `0`. Über den Index können wir auf dieselbe Weise lesen wie bei den Strings aus Termin 5. Bei Arrays können wir auf diesem Weg auch einen Platz neu belegen. Dafür schreiben wir den Zugriff auf der linken Seite einer Zuweisung.

```csharp
string[] namen = { "Anna", "Ben", "Clara" };
string erstePerson = namen[0];
Console.WriteLine(erstePerson); // Anna

namen[1] = "Bob";
Console.WriteLine(namen[1]); // Bob
```

Gehen Sie die Anweisungen einzeln durch. In `string erstePerson = namen[0];` wird der Eintrag am Index `0` gelesen und in `erstePerson` gespeichert. `Console.WriteLine(erstePerson)` gibt daraufhin `Anna` aus. In der nächsten Zuweisung ist der Platz am Index `1` das Ziel. C# legt dort `"Bob"` ab und überschreibt damit den Wert `"Ben"`. Die letzte Ausgabe liest denselben Platz erneut und gibt den neuen Wert aus.

| Zustand | Index 0 | Index 1 | Index 2 |
|---|---|---|---|
| Vor der Zuweisung | Anna | Ben | Clara |
| Nach der Zuweisung | Anna | Bob | Clara |

Wenn Sie einen gelesenen Wert in einer eigenen Variable speichern, können Sie ihn später weiterverwenden. Schreiben Sie zum Beispiel nach der letzten Ausgabe `namen[0] = "Dana";`. Bei einer erneuten Ausgabe von `erstePerson` erscheint weiterhin `Anna`. Die Zuweisung hat den Eintrag im Array geändert. `erstePerson` enthält den Wert, der beim früheren Lesen gespeichert wurde.

#### Länge und gültige Indizes

`.Length` ist wie bei Strings eine Eigenschaft. Sie liefert die Anzahl der Elemente und wird ohne runde Klammern geschrieben. Bei drei Elementen brauchen wir drei verschiedene Nummern. Wenn die erste Nummer `0` ist, lauten die drei Indizes `0`, `1` und `2`. Allgemein liegt ein gültiger Index zwischen `0` und der Länge minus eins. Bei einem nicht leeren Array hat das letzte Element daher den Index `Length - 1`.

```csharp
string[] namen = { "Anna", "Ben", "Clara" };
Console.WriteLine(namen.Length);             // 3
Console.WriteLine(namen[namen.Length - 1]);  // Clara
```

Beim zweiten Aufruf wird zuerst die Rechnung in den eckigen Klammern ausgewertet. `namen.Length - 1` ergibt `3 - 1`, also `2`. Erst danach liest C# den Namen am Index `2` und übergibt `Clara` an die Konsolenausgabe. Hat das Array später mehr Einträge, führt derselbe Ausdruck zum dann aktuellen letzten Platz.

Bei `namen[3]` liegt der angeforderte Platz hinter dem Ende des Arrays. Auch `namen[-1]` liegt außerhalb des gültigen Bereichs. C# prüft beim Zugriff, ob der berechnete Index für das tatsächliche Array gültig ist. Ein ungültiger Index löst zur Laufzeit eine `IndexOutOfRangeException` aus. Unbehandelt beendet die Ausnahme das Konsolenprogramm.

Bei einem Array der Länge `0` wäre der berechnete letzte Index `-1`. Deshalb prüfen wir zuerst, ob überhaupt ein Element vorhanden ist. Der Zugriff steht im Zweig, der nur bei einer Länge größer als null ausgeführt wird.

```csharp
int[] werte = new int[0];
if (werte.Length > 0)
{
    Console.WriteLine(werte[werte.Length - 1]);
}
else
{
    Console.WriteLine("Das Array ist leer.");
}
```

Hier ist die Bedingung falsch und die Konsole gibt `Das Array ist leer.` aus. Ersetzen Sie `new int[0]` durch `new int[2]`. Jetzt ist die Bedingung wahr. Die Rechnung in den Klammern ergibt Index `1` und die Ausgabe lautet `0`, weil beide Plätze ihren Standardwert enthalten. In diesem Fall ist die ausgegebene Null ein **Inhalt**. Im ersten Fall bezeichnete die Null die **Anzahl der Plätze**.

### 3.5 Wie Arrays im Speicher liegen

Die Plätze eines Arrays liegen im Speicher hintereinander. Bei einem `int[]` belegt jeder Platz vier Byte. Stellen Sie sich den Speicher als nummerierte Folge von Bytes vor. Die **Startadresse** bezeichnet hier die Adresse des ersten Elements. In der Tabelle steht unter jedem Wert, wie viele Bytes zwischen dieser Startadresse und dem Beginn seines Platzes liegen.

| Index | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Wert | 12 | 25 | 18 | 31 |
| Abstand zur Startadresse | 0 Byte | 4 Byte | 8 Byte | 12 Byte |

Aus dem Index lässt sich die Adresse eines Elements direkt bestimmen.

> Adresse des Elements = Startadresse + Index × Größe eines Platzes

Für Index `3` zählt der Computer drei Plätze vom Anfang, also insgesamt zwölf Byte. Dort beginnt der Platz mit dem Wert `31`. Ob das Array vier oder vierhundert Plätze hat, ändert die Rechnung für diesen Zugriff nicht. Den direkten Zugriff über einen bekannten Index bezeichnet man als **wahlfreien Zugriff** (*random access*). Seine Laufzeit wächst mit der Anzahl der Plätze nicht, daher spricht man von **konstanter Zeit** (`O(1)`).

Wenn wir nur einen Inhalt kennen und seinen Platz erst finden wollen, brauchen wir einen anderen Schritt. Um etwa nach dem Wert `25` zu suchen, können wir die Plätze in Reihenfolge lesen und den jeweiligen Inhalt vergleichen. Wie viele Vergleiche nötig sind, hängt dann davon ab, wo der Wert steht oder ob er im Array vorkommt. Die Rechnung für die Adresse hilft jeweils beim Lesen eines bestimmten Platzes.

#### Zwei Variablen können auf dasselbe Array verweisen

Eine Array-Variable enthält eine **Referenz**, also einen Verweis auf das Array im Speicher. Zeichnen Sie beim folgenden Beispiel das Array als zwei Kästchen und die Variable `messwerte` als Pfeil auf diese Kästchen. Die Zuweisung an `dieselbenMesswerte` kopiert die Referenz. In der Zeichnung kommt ein zweiter Pfeil zum selben Array hinzu. Zu diesem Zeitpunkt gibt es zwei Variablen und ein Array.

```csharp
int[] messwerte = { 12, 25 };
int[] dieselbenMesswerte = messwerte;
dieselbenMesswerte[0] = 15;
Console.WriteLine(messwerte[0]); // 15
```

Die Zuweisung `dieselbenMesswerte[0] = 15;` folgt dem zweiten Verweis und ändert den ersten Platz. Die Konsolenausgabe folgt anschließend dem ersten Verweis und erreicht denselben Platz. Deshalb erscheint `15`. Wird einer der beiden Variablen später mit `new` ein weiteres Array zugewiesen, zeigt diese Variable auf das neue Array. Die andere Variable zeigt weiterhin auf das ursprüngliche.

Sollen zwei Arrays unabhängig voneinander bearbeitet werden, braucht jedes seine eigenen Plätze. Dazu können wir ein zweites Array anlegen, jeden Wert aus dem ersten Array lesen und ihn an den entsprechenden Platz im zweiten schreiben. Das Durchlaufen einer Reihe von Plätzen ist das Thema der nächsten Abschnitte.

## 4. Arrays durchlaufen

### 4.1 Mit `for` den Index mitverwenden

Wie bei einem String kann die Schleifenvariable alle gültigen Indizes abzählen. Der Kopf der `for`-Schleife enthält dafür drei Teile. `int i = 0` wird einmal beim Betreten der Schleife ausgeführt. `i < fruechte.Length` wird vor jedem Durchlauf geprüft. Nur bei einer wahren Bedingung wird der Block ausgeführt. Anschließend erhöht `i++` den Zähler um eins und die Bedingung wird erneut geprüft.

Im Block verwenden wir `i` auf zwei Arten. Die Ausgabe zeigt die Zahl selbst als Position. Der Ausdruck `fruechte[i]` verwendet dieselbe Zahl, um den zugehörigen Text aus dem Array zu lesen. Wenn `i` den Wert `1` hat, liest die Anweisung also den Platz mit der Banane.

```csharp
string[] fruechte = { "Apfel", "Banane", "Kirsche" };
for (int i = 0; i < fruechte.Length; i++)
{
    Console.WriteLine("Index " + i + ": " + fruechte[i]);
}
```

| `i` | `i < fruechte.Length` | Ausgabe |
|---|---|---|
| 0 | `true` | `Index 0: Apfel` |
| 1 | `true` | `Index 1: Banane` |
| 2 | `true` | `Index 2: Kirsche` |
| 3 | `false` | Schleife endet |

Die letzte Tabellenzeile zeigt die Prüfung, nach der die Schleife endet. Nach der Ausgabe der Kirsche erhöht `i++` den Zähler auf `3`. Die Bedingung `3 < 3` ist falsch, darum gibt es für dieses `i` keine Ausgabe und keinen Zugriff auf das Array. Würde die Bedingung stattdessen `i <= fruechte.Length` lauten, würde der Block auch für `i = 3` gestartet und der Zugriff wäre ungültig. Bei einem leeren Array beendet bereits die erste Prüfung `0 < 0` die Schleife.

Fügen Sie am Ende des Initialisierers `"Birne"` hinzu. Die Länge wird dadurch `4`. Derselbe Schleifenkopf zählt jetzt bis Index `3`, also kommt die Ausgabezeile `Index 3: Birne` dazu.

### 4.2 Mit `foreach` die Werte lesen

Aus Termin 5 kennen wir `foreach` für die Zeichen eines Strings. Auch beim Array lässt sich ein gemeinsamer Schritt für jeden Wert ausführen. Lesen Sie den Schleifenkopf als „Für jeden `string` `eineFrucht` im Array `fruechte` …“. Vor `in` geben wir Typ und Namen der Schleifenvariable an. Hinter `in` steht, woher die Werte kommen.

```csharp
string[] fruechte = { "Apfel", "Banane", "Kirsche" };
foreach (string eineFrucht in fruechte)
{
    Console.WriteLine("Leckere Frucht: " + eineFrucht);
}
```

Beim ersten Durchlauf ist `eineFrucht` der Text `"Apfel"`. Nach dem Block geht die Schleife automatisch zum nächsten Platz und setzt die Variable für den folgenden Durchlauf auf `"Banane"`. Nach `"Kirsche"` sind alle drei Plätze verarbeitet. Die Schreibweise eignet sich für Aufgaben, bei denen nur der aktuelle Wert gebraucht wird, etwa um jeden Namen zu begrüßen.

```text
Leckere Frucht: Apfel
Leckere Frucht: Banane
Leckere Frucht: Kirsche
```

Die Variable `eineFrucht` liefert für diesen Durchlauf einen Wert. C# erlaubt bei dieser Form von `foreach` keine Zuweisung an die Schleifenvariable. Soll ein bestimmter Platz im Array neu belegt werden, können wir seinen Index in einer `for`-Schleife mitführen und direkt an diesen Platz schreiben.

### 4.3 Mit `for` mehrere Elemente ändern

`for` eignet sich auch, wenn wir über den Index an eine Stelle im Array schreiben möchten. Im folgenden Beispiel lesen wir rechts den bisherigen Wert, addieren `1` und schreiben links das Ergebnis an dieselbe Stelle.

```csharp
int[] punkte = { 2, 4 };
for (int i = 0; i < punkte.Length; i++)
{
    punkte[i] = punkte[i] + 1;
}
```

| Zustand | Index 0 | Index 1 |
|---|---|---|
| Am Anfang | 2 | 4 |
| Nach dem Durchlauf mit `i = 0` | 3 | 4 |
| Nach dem Durchlauf mit `i = 1` | 3 | 5 |

Bei `i = 0` wird rechts zuerst `punkte[0]` gelesen. Der Wert ist `2`. Die Addition ergibt `3` und die Zuweisung links schreibt das Ergebnis zurück an Index `0`. Bei `i = 1` wiederholt die Schleife denselben Rechenschritt mit dem Wert `4` am zweiten Platz. Sie speichert dort `5`. Die Zuweisung arbeitet jeweils am gerade ausgewählten Platz. So lässt sich beispielsweise eine Korrektur auf alle gespeicherten Punktzahlen anwenden.

### 4.4 Ein Zwischenergebnis über mehrere Durchläufe behalten

Für manche Aufgaben verarbeiten wir mehrere Werte zu einem Ergebnis. Bei einer Summe soll jeder Durchlauf auf dem Ergebnis des vorherigen Durchlaufs aufbauen. Deshalb legen wir die Ergebnisvariable **vor** der Schleife an und starten bei `0`. Dieser Wert steht für die Summe vor dem ersten Messwert. Würden wir die Summe bei jedem Durchlauf wieder auf `0` setzen, ginge das bisherige Ergebnis verloren.

```csharp
int[] messwerte = { 7, 8 };
double summe = 0;
foreach (int messwert in messwerte)
{
    summe = summe + messwert;
}
Console.WriteLine(summe);
Console.WriteLine(summe / messwerte.Length);
```

Im ersten Durchlauf rechnet die rechte Seite `0 + 7` und speichert `7` in `summe`. Im zweiten Durchlauf liest sie diesen Zwischenstand, addiert `8` und speichert `15`. Sobald die Schleife endet, kann das Programm die fertige Summe ausgeben. Für den Durchschnitt teilt es die Summe anschließend durch die Anzahl der Messwerte. Die zweite Ausgabe ist `7,5` oder je nach Spracheinstellung `7.5`.

Bei `15 / 2` haben beide Zahlen den Typ `int`. Die ganzzahlige Division ergibt `7`. Der Typ einer Ergebnisvariable kann die Nachkommastelle nach dieser Division nicht wiederherstellen. Deshalb beginnt das Beispiel schon mit `double summe`. In `summe / messwerte.Length` rechnet C# dadurch auch mit der Länge als `double` und der Durchschnitt kann eine Nachkommastelle haben.

Bei einer leeren Messreihe bleibt die Summe `0` und die Länge ist ebenfalls `0`. Für einen fachlich sinnvollen Durchschnitt prüfen wir deshalb vor der Rechnung, ob ein Messwert vorliegt. Enthält ein Array Platzhalter für fehlende Messungen, muss die Anzahl im Nenner zu den Messungen passen, die tatsächlich in die Summe eingegangen sind.

## 5. Zweidimensionale Arrays (2D)

Ein Sitzplan hat Reihen mit jeweils gleich vielen Plätzen. Wenn Ihnen jemand nur „Platz links“ sagt, können Sie damit in jeder Reihe einen Platz finden. Erst die zusätzliche Angabe der Reihe bestimmt einen einzigen Sitz. Wir beschreiben diesen Platz mit zwei Zahlen. Die **Zeile** gibt an, in welcher Reihe wir suchen, und die **Spalte** gibt die Position innerhalb dieser Reihe an.

| | Spalte 0 | Spalte 1 | Spalte 2 |
|---|---|---|---|
| Zeile 0 | Anna | Ben | Clara |
| Zeile 1 | **Dana** | Emil | Fatima |

Dana sitzt in Zeile `1`, Spalte `0`. Beginnen Sie bei der oberen Zeile mit Index `0` und gehen Sie eine Zeile nach unten. In dieser Zeile wählen Sie den ersten Platz, weil die Spalte den Index `0` hat. Vertauschen Sie die beiden Zahlen, gelangen Sie in die obere Zeile an den zweiten Platz und finden dort Ben. Daher lohnt es sich, beide Zahlen beim Lesen immer als „Zeile, Spalte“ auszusprechen.

Ein **zweidimensionales Array** oder **2D-Array** speichert ein solches rechteckiges Gitter. Beispiele sind ein Schachbrett und ein Tic-Tac-Toe-Feld. Beide Spielfelder haben gleich viele Zeilen und Spalten. Für die folgenden Beispiele verwenden wir bewusst eine Tabelle mit zwei Zeilen und drei Spalten. So fallen vertauschte Koordinaten oder Schleifengrenzen leichter auf. In einem Quadrat liefern selbst vertauschte Längen dieselbe Zahl.

### 5.1 Ein 2D-Array deklarieren und füllen

An den Kommas in den eckigen Klammern des Typs erkennen wir die Anzahl der Dimensionen. `[]` steht für eine Dimension, `[,]` für zwei und `[,,]` für drei. In einer Deklaration wie `int[,] matrix` beschreibt das Komma also die Form des Arrays. Die Zahlen kommen erst auf der Seite hinzu, die das Array erstellt. `new int[2, 3]` legt zwei Zeilen mit jeweils drei Spalten an. Wie beim 1D-Array füllt C# jeden einzelnen Platz mit dem Standardwert seines Typs. Hier entstehen sechs Plätze mit dem Wert `0`.

```csharp
int[,] matrix = new int[2, 3];
```

Sind die Werte bekannt, geben wir jeder Zeile ein eigenes Paar geschweifte Klammern. Die äußeren Klammern gehören zum ganzen Array. Die Kommas zwischen den inneren Klammerpaaren trennen seine Zeilen. Innerhalb einer Zeile trennen weitere Kommas die einzelnen Werte.

```csharp
int[,] matrix =
{
    { 1, 2, 3 },
    { 4, 5, 6 }
};
```

Das erste innere Klammerpaar belegt Zeile `0` von links nach rechts. Deshalb steht die `1` in der ersten Spalte und die `3` in der letzten. Das zweite Klammerpaar füllt ebenso Zeile `1` mit den Werten `4`, `5` und `6`. C# liest aus der Anzahl der inneren Paare die Zeilenzahl und aus der Zahl der Werte pro Zeile die Spaltenzahl. Für das rechteckige Array muss jede Zeile gleich viele Werte enthalten.

### 5.2 Ein Feld lesen oder ändern

Für den Zugriff geben wir beide Indizes in denselben Klammern an. Der Ausdruck `matrix[1, 0]` meint die zweite Zeile und darin die erste Spalte.

```csharp
int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };
Console.WriteLine(matrix[1, 0]); // 4
matrix[1, 0] = 9;
Console.WriteLine(matrix[1, 0]); // 9
```

Die erste Ausgabe zeigt den Inhalt des ausgewählten Platzes, also `4`. Die anschließende Zuweisung verwendet dieselben Koordinaten und schreibt die `9` dorthin. Sie belegt genau ein Feld neu. Die Werte `5` und `6` rechts davon bleiben in ihren Spalten, und die nächste Ausgabe am selben Platz ist `9`. Wenn Sie beide Koordinaten zu `[0, 1]` vertauschen, greifen Sie auf den Platz mit dem Wert `2` zu.

### 5.3 Zeilen und Spalten zählen

Die Methode `GetLength` beantwortet die Frage, wie weit ein Index in einer bestimmten Dimension laufen darf. Als Argument übergeben wir die Nummer der Dimension. Die Nummerierung beginnt ebenfalls bei null. Bei unserem 2D-Array steht Dimension `0` für die Zeilen und Dimension `1` für die Spalten. Die Eigenschaft `.Length` liefert weiterhin die Gesamtzahl aller Elemente.

```csharp
int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };
Console.WriteLine(matrix.GetLength(0)); // 2 Zeilen
Console.WriteLine(matrix.GetLength(1)); // 3 Spalten
Console.WriteLine(matrix.Length);       // 6 Elemente insgesamt
```

Jeder Index muss kleiner sein als die Länge seiner eigenen Dimension. In der ersten Dimension sind also `0` und `1` gültig, in der zweiten `0`, `1` und `2`.

Die `0` in `GetLength(0)` bezeichnet die erste **Dimension** des Arrays. Beim Zugriff `matrix[0, 1]` bezeichnet die `0` den **Index** einer konkreten Zeile. Die Bedeutung ergibt sich also daraus, ob wir eine Länge abfragen oder einen Platz auswählen.

Mit `.Length` erfahren wir, dass die Matrix sechs Werte enthält. Daraus allein lässt sich die Form nicht ablesen. Eine Matrix mit drei Zeilen und zwei Spalten enthält ebenfalls sechs Werte. Würden wir bei der ersten Matrix die Gesamtzahl als Grenze für die Spalten verwenden, käme die Schleife in Zeile `0` schon bei `[0, 3]` an einen ungültigen Platz. Die Spalten enden dort bei Index `2`.

### 5.4 Ein 2D-Array zeilenweise durchlaufen

Wir wollen die Tabelle in derselben Form in der Konsole ausgeben. In jeder Ausgabezeile sollen die Werte aus einer Zeile der Matrix stehen. Die **äußere** `for`-Schleife wählt deshalb eine Zeile. Die **innere** `for`-Schleife durchläuft alle Spalten dieser Zeile. Bei jedem Feld hängt `Console.Write` den Wert und ein Leerzeichen an die aktuelle Ausgabezeile an. Erst wenn die innere Schleife fertig ist, beendet `Console.WriteLine()` die Ausgabezeile.

```csharp
int[,] matrix = { { 1, 2, 3 }, { 4, 5, 6 } };
for (int zeile = 0; zeile < matrix.GetLength(0); zeile++)
{
    for (int spalte = 0; spalte < matrix.GetLength(1); spalte++)
    {
        Console.Write(matrix[zeile, spalte] + " ");
    }
    Console.WriteLine();
}
```

| `zeile` | Zugriffe der inneren Schleife | Ausgabezeile |
|---|---|---|
| 0 | `[0, 0]` → `[0, 1]` → `[0, 2]` | `1 2 3` |
| 1 | `[1, 0]` → `[1, 1]` → `[1, 2]` | `4 5 6` |

Zu Beginn ist `zeile` gleich `0`. Für diese Zeile läuft `spalte` über die Werte `0`, `1` und `2`. Die Zugriffe ergeben der Reihe nach die Werte `1`, `2` und `3`. Nach `[0, 2]` erhöht die innere Schleife den Spaltenzähler auf `3`. Die Spaltenbedingung ist damit falsch und das Programm führt `Console.WriteLine()` aus.

Erst am Ende dieses äußeren Durchlaufs wird `zeile` auf `1` erhöht. Sobald die innere Schleife wieder erreicht wird, beginnt sie erneut mit `int spalte = 0`. Damit ist der nächste Zugriff `[1, 0]`. Nach der zweiten Ausgabezeile steigt der Zeilenindex auf `2` und die äußere Bedingung wird falsch. Die Tabelle ist vollständig ausgegeben.

Der innere Block ist die Stelle, an der wir ein einzelnes Feld verarbeiten. Beim Ausgeben lesen wir seinen Inhalt. Beim Vorbereiten des Tic-Tac-Toe-Felds können wir dort stattdessen einen Punkt oder ein Leerzeichen zuweisen. Die Schleifengrenzen und die Reihenfolge der Zugriffe ergeben sich in beiden Fällen aus der Form des Arrays.

## 6. Enums (Aufzählungstypen)

### 6.1 Magische Zahlen

Eine Bestellung kann neu, in Bearbeitung, versendet oder storniert sein. Für die Versandmeldung interessiert uns der aktuelle Zustand der Bestellung. Eine mögliche Vereinbarung wäre, mit `0` eine neue Bestellung zu bezeichnen, mit `1` eine Bestellung in Bearbeitung, mit `2` eine versendete und mit `3` eine stornierte. Unter dieser Vereinbarung kann ein `int` alle vier Zustände speichern.

```csharp
int status = 2;
if (status == 2)
{
    Console.WriteLine("Ihre Bestellung ist auf dem Weg!");
}
```

Die Bedingung im Beispiel ist wahr, weil `status` den Wert `2` enthält. Wer den Code später liest, muss die Zuordnung zwischen Zahl und Zustand kennen, um die Bedingung zu verstehen. Eine solche Zahl mit einer Bedeutung, die sich erst aus dem Kontext ergibt, nennt man **magische Zahl** (*magic number*). Wenn dieselbe Zuordnung an mehreren Stellen verwendet wird, müssen alle diese Stellen dieselbe Vereinbarung einhalten. Ein versehentliches `status = 5;` würde der Compiler akzeptieren, weil auch `5` eine ganze Zahl ist. In unserer Vereinbarung gibt es dafür aber keinen Bestellzustand.

Der Name `Versendet` drückt die fachliche Absicht direkt aus. Ein **Enum** bündelt solche Namen in einem eigenen Typ. Dann können wir in einer Variablendeklaration schon festhalten, dass es um einen Bestellstatus geht, und in Bedingungen den gewünschten Zustand beim Namen nennen.

### 6.2 Ein Enum definieren

Das Schlüsselwort `enum` leitet die Definition eines Aufzählungstyps ein. `Bestellstatus` ist der Name dieses Typs. Er kann später in einer Variablendeklaration an der Stelle stehen, an der wir bisher zum Beispiel `int` oder `string` geschrieben haben. Zwischen den geschweiften Klammern stehen die Namen der einzelnen Zustände. Sie sind festgelegte Werte des neuen Typs und werden durch Kommas getrennt.

```csharp
enum Bestellstatus
{
    Neu,            // 0
    InBearbeitung,  // 1
    Versendet,      // 2
    Storniert       // 3
}
```

Ohne eigene Zahlenangaben verwendet C# hier `int`-Werte ab `0` in der Reihenfolge der Definition. Damit sind `Neu` die `0`, `InBearbeitung` die `1`, `Versendet` die `2` und `Storniert` die `3` zugeordnet. Die Kommentare zeigen diese Zuordnung. Beim Schreiben der Programmlogik verwenden wir die Namen. Ein Vergleich mit `Versendet` lässt sich dann auch lesen, ohne die Zahlen der Definition nachzuschlagen.

Die Definition stellt den Typ und seine benannten Werte für das Programm bereit. Den konkreten Zustand einer Bestellung halten wir anschließend in einer Variable fest. Mehrere Bestellungen können deshalb gleichzeitig verschiedene Zustände desselben Typs haben. In unseren Konsolenprogrammen steht die Typdefinition in `Program.cs` unter den Anweisungen des Hauptprogramms. Das nächste Beispiel zeigt die komplette Datei in dieser Anordnung.

### 6.3 Einen Enum-Wert speichern und vergleichen

Mit `Bestellstatus.Versendet` wählen wir den Wert `Versendet` aus dem Typ `Bestellstatus`. Der Teil vor dem Punkt sagt, aus welchem Typ der Wert stammt. Der Teil nach dem Punkt nennt den konkreten Zustand. Die Entwicklungsumgebung kann nach dem Punkt die definierten Namen vorschlagen. So müssen wir einen Namen wie `InBearbeitung` bei der Verwendung nicht auswendig schreiben.

In der ersten Anweisung legt `Bestellstatus aktuellerStatus` den Typ und den Namen der Variable fest. Die Zuweisung mit `=` speichert ihren Startwert. Weiter unten liest die Bedingung den aktuellen Wert und prüft mit `==`, ob er dem benannten Zustand entspricht. Die Prüfung verändert den gespeicherten Status nicht.

```csharp
Bestellstatus aktuellerStatus = Bestellstatus.Versendet;
Console.WriteLine(aktuellerStatus); // Versendet
if (aktuellerStatus == Bestellstatus.Versendet)
{
    Console.WriteLine("Ihre Bestellung ist auf dem Weg!");
}

enum Bestellstatus
{
    Neu,
    InBearbeitung,
    Versendet,
    Storniert
}
```

`aktuellerStatus` speichert im Beispiel den Wert `Versendet`. Die erste Ausgabe steht vor der Bedingung und zeigt den Namen des gespeicherten Werts. Danach vergleicht C# den Wert mit `Bestellstatus.Versendet`. Weil beide Werte übereinstimmen, führt es auch die Anweisung im Block aus und gibt `Ihre Bestellung ist auf dem Weg!` aus.

Ändern Sie nur den Startwert auf `Bestellstatus.Neu`. Die erste Ausgabe zeigt nun `Neu`. Bei der Bedingung wird dieser gespeicherte Wert weiterhin mit `Bestellstatus.Versendet` verglichen. Die Bedingung ist diesmal falsch und der Block wird übersprungen.

Der Compiler prüft bei der Zuweisung, ob der Wert zum Typ der Variable passt. Eine direkte Zuweisung wie `aktuellerStatus = 5;` ist daher ein Compilerfehler. Durch eine ausdrückliche Umwandlung aus einer Zahl kann ein Enum auch einen Wert ohne definierten Namen erhalten. Das wird beispielsweise wichtig, wenn eine Zahl aus einer Datei kommt und in einen Bestellstatus umgewandelt werden soll. Dann muss das Programm die Bedeutung des eingelesenen Werts prüfen.

Die Prüfung des Typs und die Regeln für einen Zustandswechsel sind zwei verschiedene Aufgaben. `Bestellstatus.Storniert` ist ein benannter Wert des richtigen Typs. Ob eine schon versendete Bestellung noch storniert werden darf, hängt von den Regeln der Anwendung ab. Solche Regeln müssen wir mit Bedingungen im Programm festlegen.

### 6.4 Mit `switch` zwischen Fällen unterscheiden

`switch` eignet sich, wenn ein und derselbe Wert mehrere mögliche Reaktionen auslösen soll. In den runden Klammern steht der Wert, auf den das Programm reagieren soll. Jeder `case` nennt einen möglichen Wert und enthält die dazugehörigen Anweisungen. `default` greift, wenn keiner der aufgeführten Fälle passt. Mit `break` verlässt das Programm hier die `switch`-Anweisung und setzt seine Arbeit dahinter fort. Im vorherigen Beispiel können Sie die `if`-Anweisung durch diesen Block ersetzen.

```csharp
switch (aktuellerStatus)
{
    case Bestellstatus.Neu:
        Console.WriteLine("Ihre Bestellung wurde entgegengenommen.");
        break;
    case Bestellstatus.Versendet:
        Console.WriteLine("Ihre Bestellung ist auf dem Weg!");
        break;
    default:
        Console.WriteLine("Status: " + aktuellerStatus);
        break;
}
```

Bei `Bestellstatus.Versendet` führt das Programm direkt die Anweisung für diesen Fall aus. Sobald die Versandmeldung ausgegeben ist, verlässt es den Block durch das zugehörige `break`. Bei `Bestellstatus.Storniert` gibt es keinen eigenen Fall. Deshalb greift `default` und der Block gibt `Status: Storniert` aus. Für `InBearbeitung` greift derselbe Zweig. Beide sind benannte Werte des Enums und erhalten in diesem Beispiel dieselbe Art von Rückmeldung.

Das `if` aus Abschnitt 6.3 beantwortet die einzelne Frage „Ist die Bestellung versendet?“. Hier können wir für mehrere Zustände unterschiedliche Meldungen vorsehen. Soll zum Beispiel `InBearbeitung` ebenfalls einen eigenen Text erhalten, können wir dafür einen weiteren `case Bestellstatus.InBearbeitung:` ergänzen und ihm die gewünschte Ausgabe zuordnen.

## 7. Einen Spielzug als Text einlesen

### 7.1 Die Spielrunde wiederholen

`while` prüft vor jedem Durchlauf, ob eine Bedingung wahr ist. Im folgenden Beispiel setzen wir den Zähler einmal vor der Schleife und erhöhen ihn im Block. Das Programm prüft zuerst `1 <= 2` und gibt `1` aus. Dann erhöht es den Zähler auf `2`. Bei der nächsten Prüfung ist die Bedingung noch wahr und die Konsole gibt `2` aus. Wenn der Zähler danach den Wert `3` erreicht, ist die Bedingung falsch und das Programm verlässt die Schleife.

```csharp
int runde = 1;
while (runde <= 2)
{
    Console.WriteLine(runde);
    runde++;
}
```

Beim interaktiven Tic-Tac-Toe entspricht ein Durchlauf einem Zug. Zu Beginn zeigt das Programm den Stand des Felds und fragt den aktuellen Spieler nach seinen Koordinaten. Beim Einlesen wartet es, bis der Spieler seine Textzeile mit der Eingabetaste abschließt. Danach berechnet es aus der Eingabe die Position, schreibt das Spielzeichen an diese Stelle und speichert, wer als Nächstes dran ist. Im nächsten Durchlauf erscheint das geänderte Spielfeld in der Ausgabe.

Das Array und die Variable für den aktuellen Spieler gehören **vor** die Schleife. Das Feld wird einmal vorbereitet und anschließend über mehrere Züge hinweg weiterverwendet. Würde jedes Mal am Anfang der Schleife ein neues leeres Array angelegt, verschwänden die bisherigen Spielzeichen vor der nächsten Ausgabe. Würde der Startspieler im Block immer wieder auf `'X'` gesetzt, ginge der Wechsel zu `'O'` ebenfalls verloren.

Die erste Spielversion verwendet `while (true)`. Weil die Bedingung immer wahr ist, folgt auf jeden abgeschlossenen Zug wieder die nächste Runde. Während des Ausprobierens können Sie das Spiel in der Konsole mit Strg+C beenden.

### 7.2 Aus einer Eingabe zwei Array-Indizes machen

`Console.ReadLine()` liest eine ganze Zeile als Text ein. Bei der Eingabe `2 1` hat das Programm zunächst also einen zusammenhängenden Text mit drei Zeichen. Durch unser Eingabeformat bekommt die erste Zahl die Bedeutung „Zeile“ und die zweite Zahl die Bedeutung „Spalte“. Um beide Zahlen im Programm zu verwenden, teilen wir zuerst den Text und wandeln danach die Teile einzeln um.

In `Split(' ')` steht das Leerzeichen in einfachen Anführungszeichen, weil wir ein einzelnes Trennzeichen übergeben. Die Methode liefert ein `string[]`. In diesem Beispiel kommt zuerst `"2"` und danach `"1"`. Der Aufruf `int.Parse` macht aus jedem Teil eine ganze Zahl, mit der wir rechnen können. Das folgende Beispiel setzt den Ausgangstext direkt im Code fest. Dadurch lässt sich die Umrechnung separat ausprobieren, bevor sie Teil des Spiels wird.

```csharp
string eingabe = "2 1";
string[] teile = eingabe.Split(' ');
int zeile = int.Parse(teile[0]) - 1;
int spalte = int.Parse(teile[1]) - 1;
Console.WriteLine(zeile + ", " + spalte); // 1, 0
```

| Schritt | Zeile | Spalte |
|---|---|---|
| Textteile im Array | `teile[0]` ist `"2"` | `teile[1]` ist `"1"` |
| Zahlen nach `int.Parse` | `2` | `1` |
| Position um eins verringern | Index `1` | Index `0` |

Die Positionen im Spiel zählen für die Eingabe ab `1`. Der erste Platz hat als Array-Index den Wert `0`. Deshalb ziehen wir jeweils `1` ab. Der Zug `2 1` gehört in die zweite Zeile, dort an den ersten Platz. Im Code erreichen wir dieses Feld mit `spielfeld[zeile, spalte]`. Die Indizes `0` und `1` aus `teile[0]` und `teile[1]` wurden zuvor verwendet, um die beiden Textteile auszuwählen. Die berechneten Zahlen `1` und `0` bezeichnen danach eine Position im Spielfeld.

Für die erste Spielversion setzen wir zwei Zahlen von `1` bis `3` mit genau einem Leerzeichen dazwischen und einen Zug auf ein freies Feld voraus. Wenn das Spiel später auch Tippfehler behandeln soll, lohnt sich eine Prüfung in derselben Reihenfolge, in der das Programm die Eingabe verarbeitet.

1. Nach dem Aufteilen muss die Zahl der Textteile stimmen. Bei einer Eingabe von nur `2` gibt es keinen zweiten Teil. Bei `2  1` können durch die zusätzlichen Leerzeichen leere Textteile entstehen.
2. Die für Zeile und Spalte vorgesehenen Teile müssen Zahlen enthalten. Bei `2 a` gibt es zwei Teile, aber `int.Parse` kann aus `"a"` keine Zahl machen und löst eine Ausnahme aus.
3. Die berechneten Indizes müssen zum Spielfeld passen. Bei `4 1` lassen sich beide Zahlen lesen, aber `4 - 1` ergibt den Zeilenindex `3`. Ein Feld mit drei Zeilen endet beim Zeilenindex `2`.
4. Wenn die Position im Feld liegt, kann das Programm den Inhalt prüfen. Ein belegtes Feld liegt innerhalb der Indexgrenzen, darf nach den Spielregeln aber nicht noch einmal belegt werden.

Üben Sie Spielfeldausgabe und Zug zuerst mit gültigen Eingaben. [Aufgabe 7: Interaktives Tic-Tac-Toe](Aufgaben_7.md#aufgabe-7-interaktives-tic-tac-toe)

## 8. Werkzeugübersicht und Selbstkontrolle

| Was möchten Sie tun? | Schreibweise |
|---|---|
| Ein Array mit fünf ganzen Zahlen anlegen | `int[] noten = new int[5];` |
| Den letzten Eintrag eines nicht leeren Arrays lesen | `noten[noten.Length - 1]` |
| Alle Werte lesen, etwa für eine Ausgabe | `foreach` |
| Beim Durchlaufen den Index verwenden oder Elemente neu belegen | `for` |
| Zeilen und Spalten eines 2D-Arrays zählen | `matrix.GetLength(0)` und `matrix.GetLength(1)` |
| Einen benannten Zustand zuweisen | `aktuellerStatus = Bestellstatus.Versendet;` |

Beantworten Sie die Fragen zuerst ohne Ausführen. Bei einem Zugriff hilft es, die gültigen Indizes neben die gespeicherten Werte zu schreiben. Bei einer Schleife halten Sie zusätzlich fest, welchen Wert der Zähler bei jeder Prüfung hat. Prüfen Sie danach Ihre Vorhersage am jeweiligen Beispiel. Weicht die Ausgabe davon ab, suchen Sie in Ihrer Aufzeichnung den ersten Schritt, an dem sich Ihr erwarteter Wert vom tatsächlichen unterscheidet.

1. Welche Werte sind in `int[] zahlen = { 4, 9, 2 };` am ersten und am letzten gültigen Index gespeichert? Was passiert bei `zahlen[3]`?
2. Wie oft läuft der Block bei `for (int i = 0; i < zahlen.Length; i++)` für dasselbe Array? Wann ist die Bedingung zum ersten Mal falsch?
3. Wie viele Zeilen, Spalten und Elemente hat `new int[3, 2]`? Welche beiden Indizes hat das Feld in der letzten Zeile und letzten Spalte?
4. Welcher Zweig greift im `switch` aus Abschnitt 6.4 bei `Bestellstatus.InBearbeitung`?
5. Welche beiden Indizes ergeben sich aus der Spieleingabe `3 2`?

### Antworten zum Prüfen

1. Der Initialisierer enthält drei Werte. Deshalb reichen die Indizes von `0` bis `2`. Am ersten Platz steht `4`, am letzten `2`. Der Zugriff `zahlen[3]` verlangt einen vierten Platz und löst eine `IndexOutOfRangeException` aus.
2. Der Block läuft für `i = 0`, `i = 1` und `i = 2` jeweils einmal. Danach erhöht `i++` den Zähler auf `3`. Mit `zahlen.Length == 3` scheitert jetzt die Prüfung `3 < 3`.
3. Die erste Größenangabe ergibt drei Zeilen, die zweite zwei Spalten je Zeile. Das sind insgesamt sechs Elemente. Für das letzte Feld ziehen Sie von beiden Längen eins ab und erhalten die Indizes `[2, 1]`.
4. Es gibt eigene Fälle für `Neu` und `Versendet`. `InBearbeitung` passt zu keinem davon, deshalb greift `default`. Die Statusmeldung lautet `Status: InBearbeitung`.
5. Nach dem Aufteilen und Umwandeln stehen die Zahlen `3` für Zeile und `2` für Spalte fest. Ziehen Sie von beiden eins ab. Die Zeile hat den Index `2`, die Spalte den Index `1`.

Wenn Sie diese Fragen beantworten können, wenden Sie dieselben Schritte auf eigene Beispiele an. [Aufgaben zu Termin 7](Aufgaben_7.md)
