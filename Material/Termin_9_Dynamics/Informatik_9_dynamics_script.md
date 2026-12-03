# Skript: Dynamische Datentypen in C# (generische Collections)

Bei der Anmeldung zu einer Veranstaltung kennen wir zunächst drei Namen. Im Lauf des Tages kommen weitere hinzu. Für die Anwesenheitskontrolle wollen wir die Namen in Eingabereihenfolge durchgehen. Am Infopunkt kennen wir dagegen die Kurskennung und möchten den zugehörigen Raum finden. Beim Drucker interessiert uns vor allem, welcher Auftrag als Nächstes dran ist. In allen drei Fällen speichern wir mehrere Werte. Die Anforderungen unterscheiden sich darin, wie wir die Werte wiederfinden und in welcher Reihenfolge wir sie verarbeiten.

Eine **Collection** ist eine Sammlung von Werten. Die Collections dieses Termins können beim Hinzufügen wachsen. Wir bauen auf Arrays, Methoden und Schleifen auf. Zuerst untersuchen wir, was ein Array mit fester Länge beim Hinzufügen eines weiteren Werts erfordert. Danach lernen wir mit **Generics**, wie dieselbe Methode oder Sammlung mit verschiedenen Typen arbeiten kann.

- **Abschnitte 1 bis 3** führen vom Array über eine generische Methode zur `List<T>`.
- **Abschnitte 4 und 5** zeigen, wie Sie einen Wert über einen Schlüssel finden und wie Sie eindeutige Elemente in einer Menge verwalten.
- **Abschnitte 6 und 7** erklären, wie eine Warteschlange und ein Stapel die Reihenfolge der Verarbeitung festlegen.
- **Abschnitt 8** fasst die Unterschiede zusammen und enthält Fragen mit Antworten zur Selbstkontrolle.

Führen Sie die Programme einzeln in `Program.cs` eines C#-Konsolenprojekts aus. Ersetzen Sie bei einem Wechsel das bisherige Beispiel. Wo ein Block nur ein Ausschnitt ist, steht es im Text. Wenn Ihr Projekt die Namespaces (Namensräume) nicht automatisch importiert, setzen Sie die folgenden Zeilen jeweils an den Dateianfang. `System` enthält unter anderem `Console` und `Random`. In `System.Collections.Generic` liegen die Collection-Typen dieses Termins. [Arbeitsumgebung aus Termin 1](../Termin_1_Intro/Informatik_1_intro_script.md)

```csharp
using System;
using System.Collections.Generic;
```

## 1. Vom Array zur Collection mit veränderlicher Größe

### 1.1 Ein vierter Name für drei Plätze

Ein **Array** ist eine Reihe nummerierter Plätze. Aus Termin 7 kennen Sie den Zugriff ab Index 0. Die Länge steht fest, sobald das Array erstellt ist. Die Werte auf vorhandenen Plätzen können Sie austauschen. Wenn Sie bei einem Array mit drei Plätzen `namen[2] = "Dora";` schreiben, ersetzen Sie den dritten Namen. Für einen vierten Namen wäre Index 3 nötig. Der Zugriff auf diesen Index löst beim ursprünglichen Array eine `IndexOutOfRangeException` aus. [Arrays aus Termin 7](../Termin_7_Datentypen/Informatik_7_datentypen_script.md)

Wir können das Problem lösen, indem wir ein zweites Array mit vier Plätzen erstellen. Eine `for`-Schleife kopiert jeden bisherigen Namen an dieselbe Position im neuen Array. Anschließend belegen wir den letzten freien Platz und weisen das neue Array der bisherigen Variable zu.

```csharp
string[] namen = { "Anna", "Ben", "Clara" };
string[] groesser = new string[4];

for (int i = 0; i < namen.Length; i++)
{
    groesser[i] = namen[i];
}

groesser[3] = "Dora";
namen = groesser;

Console.WriteLine(namen.Length); // 4
Console.WriteLine(namen[3]);    // Dora
```

Die Schleife prüft `namen.Length`, weil sie aus dem ursprünglichen Array liest. Sie kopiert bei `i = 0`, `1` und `2`. Erst die anschließende Zuweisung `namen = groesser;` ändert, auf welches Array die Variable `namen` verweist. Falls eine andere Variable noch auf das alte Array verweist, hat sie weiterhin Zugriff auf dessen drei Plätze.

### 1.2 Feste Länge und veränderliche Anzahl

Ein Array ist geeignet, wenn wir beispielsweise sieben Messwerte für die sieben Wochentage verwalten. Seine Plätze liegen der Reihe nach im Speicher. Aus dem Index lässt sich der gesuchte Platz direkt bestimmen. Bei einer Anmeldung ist dagegen die Anzahl der Einträge veränderlich. Mit einem Array müssten wir selbst mitzählen, wie viele Plätze belegt sind, und bei Platzmangel ein größeres Array anlegen. Eine Liste übernimmt genau diese Verwaltung. Das Wort **dynamisch** bezieht sich hier auf die Anzahl der Einträge. Welchen Typ die Einträge haben, legen wir weiterhin im Code fest.

## 2. Generics

### 2.1 Eine Methode für Zahlen und Namen

Betrachten Sie zunächst die ersten Elemente zweier gefüllter Arrays.

```csharp
int[] zahlen = { 10, 20 };
int ersteZahl = zahlen[0];

string[] namen = { "Anna", "Ben" };
string ersterName = namen[0];

Console.WriteLine(ersteZahl);  // 10
Console.WriteLine(ersterName); // Anna
```

In beiden Fällen ist der Zugriff derselbe. Wir lesen den Eintrag an Index 0. Wenn wir diesen Schritt in eine Methode auslagern, geben wir den gelesenen Wert zurück. Für Zahlen würden wir `int[]` als Parametertyp und `int` als Rückgabetyp angeben. Für Namen bräuchten wir mit diesem Ansatz eine eigene Methode mit `string[]` und `string`.

Mit **Generics** können wir den Typ als Parameter behandeln. Wie bei einer Methode mit einem Wertparameter legen wir einen Teil erst beim Aufruf fest. Ein Wertparameter steht für einen Wert wie `10`. Ein **Typparameter** steht für einen Typ wie `int`. In der folgenden Definition führt `<T>` hinter dem Methodennamen den Typparameter `T` ein.

```csharp
T ErstesElement<T>(T[] werte)
{
    return werte[0];
}

int[] zahlen = { 10, 20 };
string[] namen = { "Anna", "Ben" };

int ersteZahl = ErstesElement<int>(zahlen);
string ersterName = ErstesElement<string>(namen);

Console.WriteLine(ersteZahl);  // 10
Console.WriteLine(ersterName); // Anna
```

Lesen Sie beim ersten Aufruf jede Stelle mit `T` als `int`. Die Methode erhält ein `int[]` und gibt ein `int` zurück. Beim zweiten Aufruf lesen Sie dieselben Stellen als `string`. Das Programm erhält dabei den ersten Namen als `string`. Ein Aufruf `ErstesElement<int>(namen)` passt nicht zur Typangabe und führt zu einem Compilerfehler. Die Methode setzt außerdem ein gefülltes Array voraus. Diese Bedingung betrifft den Inhalt zur Laufzeit und bleibt auch bei korrekten Typen wichtig.

C# kann den Typ bei diesem Beispiel auch aus dem übergebenen Array ableiten. `ErstesElement(zahlen)` funktioniert deshalb ebenfalls. Die ausgeschriebene Form zeigt, welcher Typ beim jeweiligen Aufruf für `T` eingesetzt wird. [Generische Typen und Methoden in C#](https://learn.microsoft.com/de-de/dotnet/csharp/fundamentals/types/generics)

### 2.2 Typparameter bei Collections

Auch eine Klasse kann Typparameter haben. Die allgemeine Schreibweise der Liste lautet `List<T>`. Daraus entstehen konkrete Typen wie `List<string>` für Namen oder `List<double>` für Messwerte. Für beide Typen stehen dieselben Methoden zur Verfügung. Beim Hinzufügen prüft der Compiler, ob der übergebene Wert zum gewählten Elementtyp passt. Diese Prüfung ist mit **Typsicherheit** gemeint.

Die spitzen Klammern gehören zur Typangabe. Bei `new List<string>()` geben sie den Elementtyp an. Die runden Klammern dahinter gehören zum Erstellen der Liste. Zum Vergleich geben die eckigen Klammern in `new string[3]` an, wie viele Plätze das Array beim Erstellen erhält. Bei einem Dictionary lernen Sie später zwei Typparameter kennen, weil der Schlüssel und der gespeicherte Wert verschiedene Typen haben können.

Ein Vorteil gegenüber älteren Sammlungen wie `ArrayList` zeigt sich bei Werttypen wie `int`. Eine Sammlung, die Werte als `object` aufnimmt, muss eine solche Zahl für die Speicherung als Objekt verpacken. Diesen Vorgang nennt man **Boxing**. Eine `List<int>` verwendet intern ein Array vom Typ `int[]` und kann ihre Zahlen direkt darin speichern.

## 3. Die dynamische Liste (`List<T>`)

### 3.1 Anlegen, anhängen und lesen

Eine **Liste** ist eine Folge, deren Länge sich beim Hinzufügen oder Entfernen ändert. Wie beim Array hat jeder Eintrag eine Position. Identische Werte können an mehreren Positionen stehen. Nach dem Anlegen mit `new List<string>()` ist die Liste leer. Jeder Aufruf von `Add(wert)` hängt einen Eintrag am Ende an.

```csharp
List<string> namen = new List<string>();
namen.Add("Anna");
namen.Add("Ben");
namen.Add("Clara");
namen.Add("Dora");

Console.WriteLine(namen.Count);            // 4
Console.WriteLine(namen[0]);               // Anna
Console.WriteLine(namen[namen.Count - 1]); // Dora
```

`Count` gibt die Zahl der enthaltenen Elemente an. Für die gefüllte Liste im Beispiel sind die Indizes 0 bis 3 gültig. Der Zugriff auf `namen[namen.Count]` würde eine `ArgumentOutOfRangeException` auslösen. Bei einer leeren Liste ist auch Index 0 ungültig. Wenn Sie den letzten Eintrag einer möglicherweise leeren Liste brauchen, prüfen Sie vorher `Count > 0`.

### 3.2 Eine Liste durchlaufen

Wenn Sie alle Werte in der aktuellen Reihenfolge lesen möchten, verwenden Sie `foreach`. Die Schleifenvariable `name` erhält in jedem Durchlauf einen Eintrag. Im folgenden Beispiel lautet die Ausgabe zuerst `Anna`, dann `Ben`. Bei einer leeren Liste wird der Schleifenblock übersprungen.

```csharp
List<string> namen = new List<string>();
namen.Add("Anna");
namen.Add("Ben");

foreach (string name in namen)
{
    Console.WriteLine(name);
}
```

Verwenden Sie `for`, wenn Sie beim Durchlaufen auch die Position brauchen. Wie beim Array beginnen Sie bei `i = 0`. Bei einer Liste lautet die Bedingung `i < namen.Count`. Eine Zuweisung wie `namen[i] = "Dora";` ersetzt dabei den vorhandenen Eintrag. Führen Sie Änderungen wie `Add` oder `Remove` vor oder nach einer `foreach`-Schleife über dieselbe Liste durch. Ändert sich die Liste währenddessen, kann der nächste Durchlauf eine `InvalidOperationException` auslösen.

### 3.3 Einfügen, entfernen und suchen

`Insert(index, wert)` fügt an der angegebenen Position ein. Die bisherigen Werte ab diesem Index rücken nach rechts. `RemoveAt(index)` entfernt auf dieselbe Weise gezielt nach Position. Danach rücken die folgenden Werte nach links. `Remove(wert)` sucht nach einem Wert, entfernt sein erstes Vorkommen und liefert `true`. Fehlt der Wert, liefert der Aufruf `false` und die Liste bleibt gleich.

```csharp
List<string> namen = new List<string>();
namen.Add("Anna");
namen.Add("Clara");
namen.Add("Anna");

namen.Insert(1, "Ben");
namen.Remove("Anna");
namen.RemoveAt(0);

foreach (string name in namen)
{
    Console.WriteLine(name);
}
```

| Schritt | Inhalt in Listenreihenfolge |
|---|---|
| Nach den drei `Add`-Aufrufen | Anna, Clara, Anna |
| Nach `Insert(1, "Ben")` | Anna, Ben, Clara, Anna |
| Nach `Remove("Anna")` | Ben, Clara, Anna |
| Nach `RemoveAt(0)` | Clara, Anna |

Ben steht nach dem Einfügen an Index 1. Sobald die erste Anna entfernt wird, rückt Ben an Index 0. Wenn Sie mehrere Änderungen planen, bestimmen Sie die Position für jeden Schritt aus dem aktuellen Zustand der Liste.

| Methode | Wirkung |
|---|---|
| `Contains(wert)` | Prüft, ob ein Wert vorkommt, und liefert `true` oder `false`. |
| `Sort()` | Sortiert die vorhandenen Einträge. Bei Zahlen ergibt sich standardmäßig die aufsteigende Reihenfolge. |
| `Clear()` | Entfernt alle Einträge. Danach ist `Count` gleich 0. |
| `ToArray()` | Erstellt ein neues Array mit den aktuellen Listeneinträgen. |

Probieren Sie die Methoden an einer `List<int>` mit den Werten 20, 10 und 30 aus. Vor dem Sortieren liefert der Index 0 den Wert 20, danach den Wert 10. Wenn Sie die sortierte Liste mit `ToArray()` kopieren und anschließend die Liste leeren, enthält das Array weiterhin drei Werte. `Clear()` verändert den Inhalt der Liste. Die reservierte Kapazität bleibt dabei erhalten.

### 3.4 Internes Array und Kapazität

Die Liste hält ihre Einträge in einem internen Array. **`Capacity`** gibt an, wie viele Plätze dieses Array bereitstellt. **`Count`** gibt an, wie viele dieser Plätze auf der Liste tatsächlich als Einträge belegt sind. Eine Liste mit `Count = 3` und `Capacity = 4` kann noch einen Wert anhängen, bevor sie ein neues Array benötigt. Für den Zugriff sind zu diesem Zeitpunkt nur die Indizes 0 bis 2 gültig.

```csharp
List<int> zahlen = new List<int>();
Console.WriteLine($"Count: {zahlen.Count}, Capacity: {zahlen.Capacity}");

for (int zahl = 10; zahl <= 50; zahl += 10)
{
    zahlen.Add(zahl);
    Console.WriteLine($"Count: {zahlen.Count}, Capacity: {zahlen.Capacity}");
}
```

| Schritt | `Count` | `Capacity` in diesem .NET-Beispiel | Interne Plätze |
|---|---:|---:|---|
| Leere Liste | 0 | 0 | — |
| Nach `Add(10)` | 1 | 4 | 10, frei, frei, frei |
| Nach `Add(30)` | 3 | 4 | 10, 20, 30, frei |
| Nach `Add(40)` | 4 | 4 | 10, 20, 30, 40 |
| Nach `Add(50)` | 5 | 8 | 10, 20, 30, 40, 50, frei, frei, frei |

Beim Einfügen der 50 ist das interne Array voll. Die Liste legt ein größeres Array an, kopiert die vier Elemente und hängt die 50 an. Das entspricht den Schritten aus Abschnitt 1.1. Die Liste legt in diesem Beispiel mehr Plätze an, als für den neuen Wert nötig sind. Die nächsten Einträge können den freien Platz nutzen. Die konkreten Kapazitätssprünge gehören zur Implementierung. Für Ihren Code ist entscheidend, dass die Liste bei Bedarf wächst. [Dokumentation zu `List<T>.Add`](https://learn.microsoft.com/de-de/dotnet/api/system.collections.generic.list-1.add?view=net-10.0)

### 3.5 Wie der Aufwand mit der Datenmenge wächst

Mit der **O-Notation** beschreiben wir hier, wie der Aufwand einer Operation mit der Zahl `n` der gespeicherten Elemente wächst. `O(1)` steht für konstanten Aufwand. `O(n)` steht für einen Aufwand, der höchstens linear wächst. Beides beschreibt das Verhalten bei wachsender Datenmenge und gibt keine Ausführungszeit in Sekunden an.

| Operation | Was passiert? | Aufwand |
|---|---|---|
| Element per Index lesen | Der passende Platz im Array ist direkt berechenbar. | O(1) |
| `Add` mit freiem Platz | Ein Wert wird am Ende eingetragen. | O(1) |
| `Add` bei vollem Array | Alle bisherigen Werte werden kopiert. | O(n) |
| Vorn einfügen oder löschen | Fast alle übrigen Werte verschieben sich. | O(n) |
| `Contains` | Die Werte werden der Reihe nach geprüft. Bei fehlendem Wert werden alle geprüft. | O(n) im ungünstigsten Fall |

Wenn die Kapazität beim Wachsen jeweils ungefähr verdoppelt wird, liegen zwischen zwei Kopiervorgängen immer mehr günstige `Add`-Aufrufe. Bei Kapazitäten 4, 8 und 16 werden bei den ersten beiden Erweiterungen zusammen 4 + 8 Einträge kopiert. Verteilt über die gesamte Folge von Einfügungen bleibt der Aufwand **pro Einfügung** konstant. Das nennt man **amortisiert O(1)**. Ein einzelner Aufruf kann trotzdem das Kopieren eines vollen Arrays auslösen.

Beim Löschen beeinflusst auch die Position den Aufwand. Für `RemoveAt(0)` rücken die anderen Einträge auf. Bei `RemoveAt(zahlen.Count - 1)` auf einer gefüllten Liste folgt kein weiterer Eintrag mehr. Die Suche mit `Remove(wert)` kann dagegen auch dann die ganze Liste durchlaufen, wenn der Wert ganz hinten steht.

`ToArray()` kopiert jeden Eintrag einmal und braucht daher `O(n)`. `Sort()` muss die relative Reihenfolge vieler Einträge bestimmen. Für die verwendete Sortierung gibt .NET einen Aufwand von `O(n log n)` an. Das wächst bei größeren Datenmengen stärker als das einmalige Durchlaufen der Liste. [Dokumentation zu `List<T>.Sort`](https://learn.microsoft.com/de-de/dotnet/api/system.collections.generic.list-1.sort?view=net-10.0)

Bearbeiten Sie jetzt die Aufgaben 1 und 2. Bei der zweiten Aufgabe hilft eine kleine Tabelle mit der aktuellen Note und dem bisherigen Wert von `summe`. Prüfen Sie vor der Division, ob es überhaupt Noten gibt. [Aufgaben zu Termin 9](Aufgaben_9.md)

## 4. Das Dictionary (`Dictionary<TKey, TValue>`)

### 4.1 Zu einer Kurskennung den Raum finden

Stellen Sie sich ein Kursverzeichnis vor. Die Person am Infopunkt nennt die Kennung `INF1`. Wir wollen wissen, in welchem Raum der Kurs stattfindet. Ein **Dictionary** speichert dafür Paare. Der **Schlüssel** (*Key*) bezeichnet den Eintrag, der **Wert** (*Value*) enthält die dazugehörige Information.

| Schlüssel | Wert |
|---|---|
| `"INF1"` | `"B204"` |
| `"MAT1"` | `"A101"` |
| `"PHY1"` | `"B204"` |

Jede Kurskennung kommt höchstens einmal vor. Zwei Kurse dürfen denselben Raum als Wert haben. Mit diesem Dictionary können wir von einer Kurskennung zu ihrem Raum gelangen. Um alle Kurse in einem bestimmten Raum zu finden, müssten wir die Werte durchsuchen oder eine passende Zuordnung in der anderen Richtung verwalten.

In `Dictionary<TKey, TValue>` steht der erste Typparameter für die Schlüssel und der zweite für die Werte. Im Kursverzeichnis sind beide Typen `string`. Ordnen wir einer ganzzahligen Matrikelnummer einen Namen zu, wäre der Typ `Dictionary<int, string>`.

### 4.2 Paare hinzufügen und lesen

`Add(schluessel, wert)` trägt ein neues Paar ein. Zum Lesen geben wir den Schlüssel in eckigen Klammern an. Diese Schreibweise heißt **Indexer**. Bei einer Liste steht in den Klammern die Position in der Folge. Beim Dictionary steht dort der Schlüssel. Auch bei ganzzahligen Schlüsseln bezeichnet die Zahl dann einen Schlüssel und kann zum Beispiel für eine Matrikelnummer stehen.

```csharp
Dictionary<string, string> raeume = new Dictionary<string, string>();
raeume.Add("INF1", "B204");
raeume.Add("MAT1", "A101");

Console.WriteLine(raeume["INF1"]); // B204
```

Zwei Fehlerfälle sind hier wichtig. Ein weiterer Aufruf `raeume.Add("INF1", "C105")` löst eine `ArgumentException` aus, weil `"INF1"` schon vorhanden ist. Beim Lesen von `raeume["PHY1"]` würde in diesem Beispiel eine `KeyNotFoundException` auftreten. Das Paar mit diesem Schlüssel wurde noch nicht angelegt.

### 4.3 Vor dem Zugriff prüfen

Wenn die Kurskennung beispielsweise aus einer Benutzereingabe stammt, kann sie fehlen. `ContainsKey(schluessel)` liefert `true`, wenn das Dictionary den Schlüssel enthält. In diesem Zweig können Sie den Wert lesen. Im anderen Zweig können Sie eine passende Meldung ausgeben.

```csharp
Dictionary<string, string> raeume = new Dictionary<string, string>();
raeume.Add("INF1", "B204");

string kurs = "INF1";
if (raeume.ContainsKey(kurs))
{
    Console.WriteLine(raeume[kurs]);
}
else
{
    Console.WriteLine("Kurs unbekannt");
}
```

Ersetzen Sie `"INF1"` in der Zuweisung an `kurs` durch `"PHY1"`. Die Bedingung ist dann falsch, und die Ausgabe lautet `Kurs unbekannt`. Setzen Sie `kurs` auf `"inf1"`, erhalten Sie dieselbe Meldung. Bei den hier verwendeten Standardvergleichen unterscheiden String-Schlüssel Groß- und Kleinbuchstaben.

Wenn Sie Prüfung und Lesezugriff in einem Aufruf verbinden wollen, können Sie `TryGetValue` verwenden. Der Aufruf liefert weiterhin ein `bool`. Der zusätzliche `out`-Parameter gibt den gefundenen Wert an den aufrufenden Code zurück. Im folgenden Ausschnitt ersetzen Sie die `if`-Anweisung des gerade gezeigten Programms. `out string? raum` deklariert die Variable `raum` für einen Text, der auch `null` sein darf. Bei einem fehlenden Schlüssel ist ihr Wert in diesem Beispiel `null` und der `else`-Zweig greift.

```csharp
if (raeume.TryGetValue(kurs, out string? raum))
{
    Console.WriteLine(raum);
}
else
{
    Console.WriteLine("Kurs unbekannt");
}
```

### 4.4 Werte ändern und das Dictionary durchlaufen

Steht der Schlüsselzugriff links von `=`, wird der Wert geschrieben. Die Zuweisung ersetzt bei einem vorhandenen Schlüssel den alten Wert. Bei einem neuen Schlüssel legt sie ein Paar an. Nutzen Sie `Add`, wenn Sie einen neuen Eintrag erwarten und ein doppelter Schlüssel als Fehler auffallen soll.

```csharp
Dictionary<string, string> raeume = new Dictionary<string, string>();
raeume.Add("INF1", "B204");

raeume["INF1"] = "C105";
raeume["PHY1"] = "B204";

foreach (KeyValuePair<string, string> eintrag in raeume)
{
    Console.WriteLine($"{eintrag.Key}: {eintrag.Value}");
}
```

Beim Durchlaufen liefert das Dictionary pro Durchlauf ein Paar vom Typ `KeyValuePair<TKey, TValue>`. Die beiden Typen entsprechen denen des Dictionarys. Über `Key` lesen Sie den Schlüssel und über `Value` den dazugehörigen Wert. Das Programm gibt die Zeilen `INF1: C105` und `PHY1: B204` aus. Die Reihenfolge der Paare ist vom Dictionary nicht garantiert. Wenn Sie nur Kurskennungen oder nur Räume durchlaufen möchten, stehen dafür `raeume.Keys` und `raeume.Values` zur Verfügung. `Remove(schluessel)` entfernt das Paar zum angegebenen Schlüssel und liefert, ob es vorhanden war.

### 4.5 Hintergrund: Hashing und Kollisionen

Eine Liste kann einen bekannten Index direkt verwenden. Bei einem Dictionary kennen wir beispielsweise den Text `"INF1"`. Um den dazugehörigen Wert zu finden, verwendet das Dictionary eine **Hash-Tabelle**. Eine **Hash-Funktion** berechnet aus dem Schlüssel einen ganzzahligen **Hashcode**. Damit wählt das Dictionary einen Bereich seiner internen Tabelle, den **Bucket**. Ein Bucket kann zu mehreren Einträgen führen.

Stellen Sie sich eine Tabelle mit acht Buckets vor. Im vereinfachten Beispiel wählen wir den Bucket mit dem Rest einer Division durch acht. Der Operator `%` liefert diesen Rest. Die folgenden Hashcodes sind frei gewählt und dienen nur zur Erklärung.

| Schlüssel | Beispiel-Hashcode | Bucket |
|---|---:|---:|
| `"INF1"` | 13 | `13 % 8 = 5` |
| `"PHY1"` | 21 | `21 % 8 = 5` |

Beide Schlüssel führen zu Bucket 5. Das ist eine **Kollision**. Das Dictionary prüft bei der Suche auch die Gleichheit der Schlüssel. So kann es die Werte der beiden Kurse weiterhin unterscheiden. Bei gut verteilten Hashcodes und ausreichend Platz muss es pro Suche im Mittel nur wenige Kandidaten prüfen. Deshalb ist der Zugriff im Mittel ungefähr `O(1)`. Wenn sich viele Schlüssel im selben Bucket sammeln, steigt der Aufwand. [Dokumentation zu `Dictionary<TKey, TValue>`](https://learn.microsoft.com/de-de/dotnet/api/system.collections.generic.dictionary-2?view=net-10.0)

## 5. Die Menge (`HashSet<T>`)

### 5.1 Eindeutige Werte speichern

Bei einer Anmeldung wird `"a@test.de"` zweimal eingegeben. Für die Anwesenheitsstatistik brauchen wir die Zahl der unterschiedlichen Adressen. In einer Liste könnten wir alle Eingaben speichern, einschließlich der Wiederholung. Eine **Menge** nimmt jeden Wert höchstens einmal auf. Dafür gibt es den Typ `HashSet<T>`.

```csharp
HashSet<string> emails = new HashSet<string>();

bool ersteEingabeNeu = emails.Add("a@test.de");
bool zweiteEingabeNeu = emails.Add("b@test.de");
bool dritteEingabeNeu = emails.Add("a@test.de");

Console.WriteLine(ersteEingabeNeu);              // True
Console.WriteLine(zweiteEingabeNeu);             // True
Console.WriteLine(dritteEingabeNeu);             // False
Console.WriteLine(emails.Count);                 // 2
Console.WriteLine(emails.Contains("b@test.de")); // True
```

`Add(wert)` liefert `true`, wenn der Wert aufgenommen wurde. Beim dritten Aufruf findet die Menge die Adresse bereits und liefert `false`. `Count` bleibt 2. `Contains(wert)` prüft die Mitgliedschaft. `Remove(wert)` entfernt einen vorhandenen Wert und liefert `true`. Wenn Sie die Menge mit `foreach` durchlaufen, erhalten Sie jeden gespeicherten Wert einmal. Eine feste Ausgabereihenfolge und einen Indexzugriff gibt es für die Menge nicht.

Wie das Dictionary verwendet das `HashSet<T>` Hashing. Bei der Menge wird der Wert selbst für die Suche verwendet. Ein zusätzliches Schlüssel-Wert-Paar ist dafür nicht nötig. Bei gut verteilten Hashcodes ist eine Mitgliedschaftsabfrage im Mittel ungefähr `O(1)`. Für `List<T>.Contains` kann eine erfolglose Suche dagegen alle Einträge prüfen. Der Unterschied betrifft das Wachstum des Aufwands, wenn die Sammlung größer wird. [Dokumentation zu `HashSet<T>`](https://learn.microsoft.com/de-de/dotnet/api/system.collections.generic.hashset-1?view=net-10.0)

### 5.2 Sechs verschiedene Lottozahlen ziehen

`Random` liefert Pseudozufallszahlen. Mit `zufall.Next(1, 50)` erhalten wir ganze Zahlen von 1 bis 49. Die untere Grenze kann vorkommen, die obere ist ausgeschlossen. Wir ziehen weiter, solange die Menge weniger als sechs Werte enthält.

```csharp
HashSet<int> lottozahlen = new HashSet<int>();
Random zufall = new Random();

while (lottozahlen.Count < 6)
{
    int zahl = zufall.Next(1, 50);
    lottozahlen.Add(zahl);
}

foreach (int zahl in lottozahlen)
{
    Console.WriteLine(zahl);
}
```

Angenommen, die ersten drei Ziehungen ergeben 12, 31 und wieder 12. Nach der ersten Ziehung ist `Count` gleich 1. Nach der zweiten ist `Count` gleich 2. Die dritte Ziehung ändert die Menge nicht. Darum kann die Schleife mehr als sechs Ziehungen benötigen. Sobald `Count` den Wert 6 erreicht, endet sie. Die Ausgabe enthält dann sechs unterschiedliche Zahlen. Ihre Reihenfolge wird durch das HashSet nicht garantiert.

### 5.3 Mengen miteinander vergleichen

Mit **Vereinigung**, **Schnittmenge**, **Differenz** und **symmetrischer Differenz** beantworten wir verschiedene Fragen über dieselben zwei Mengen. In der Tabelle beginnt jede Zeile wieder mit A = {1, 2, 3} und B = {2, 3, 4}.

| Operation | Welche Werte bleiben in A? | Aufruf | Neuer Inhalt von A |
|---|---|---|---|
| Vereinigung | Werte aus mindestens einer Menge | `a.UnionWith(b)` | {1, 2, 3, 4} |
| Schnittmenge | Werte aus beiden Mengen | `a.IntersectWith(b)` | {2, 3} |
| Differenz | Werte aus A, die in B fehlen | `a.ExceptWith(b)` | {1} |
| Symmetrische Differenz | Werte aus genau einer der beiden Mengen | `a.SymmetricExceptWith(b)` | {1, 4} |

Jeder Aufruf verändert die Menge, auf der die Methode aufgerufen wird. Im Beispiel ist das `a`. Die Menge `b` bleibt erhalten. Wenn Sie später mit der ursprünglichen Menge `a` weiterarbeiten wollen, können Sie sie mit `new HashSet<int>(a)` kopieren. Führen Sie die Mengenoperation dann auf der Kopie aus.

```csharp
HashSet<int> a = new HashSet<int>();
a.Add(1);
a.Add(2);
a.Add(3);

HashSet<int> b = new HashSet<int>();
b.Add(2);
b.Add(3);
b.Add(4);

a.IntersectWith(b);

foreach (int zahl in a)
{
    Console.WriteLine(zahl);
}
```

Die Ausgabe enthält 2 und 3. Ersetzen Sie den Aufruf `a.IntersectWith(b)` durch `a.ExceptWith(b)` und starten Sie das Programm erneut. Jetzt bleibt nur 1 übrig. Vertauschen Sie für die Differenz die Rollen mit `b.ExceptWith(a)` und geben Sie anschließend `b` aus. Dann bleibt nur 4 übrig. An diesem Beispiel sehen Sie, warum bei der Differenz die Reihenfolge der beteiligten Mengen wichtig ist.

Bearbeiten Sie jetzt die Aufgaben 3 bis 6. Prüfen Sie beim Dictionary, ob ein Aufruf einen Eintrag liest oder ändert. Schreiben Sie bei der Schnittmenge vorher auf, welche Werte in beiden Mengen vorkommen. [Aufgaben zu Termin 9](Aufgaben_9.md)

## 6. Die Warteschlange (`Queue<T>`)

### 6.1 Druckaufträge in Eingangsreihenfolge bearbeiten

Ein Drucker kann mehrere Aufträge annehmen, auch wenn er gerade beschäftigt ist. Neue Dokumente kommen hinten in die **Warteschlange**. Sobald der Drucker frei ist, nimmt er das vorderste Dokument. Diese Regel heißt **FIFO** (*First In, First Out*). Der Auftrag, der zuerst eingereiht wurde, wird zuerst entnommen.

```text
Entnehmen ← [Bericht.pdf] [Folien.pdf] [Notizen.pdf] ← Anstellen
              vorne                   hinten
```

| Methode | Was passiert? |
|---|---|
| `Enqueue(wert)` | Ein Wert kommt hinten dazu. |
| `Peek()` | Gibt den vordersten Wert zurück. Der Wert bleibt in der Queue. |
| `Dequeue()` | Gibt den vordersten Wert zurück und entfernt ihn. |

Der Unterschied zwischen `Peek` und `Dequeue` wird sichtbar, wenn wir den nächsten Auftrag zunächst anzeigen und ihn erst danach zur Bearbeitung entnehmen.

```csharp
Queue<string> auftraege = new Queue<string>();
auftraege.Enqueue("Bericht.pdf");
auftraege.Enqueue("Folien.pdf");

Console.WriteLine(auftraege.Peek());     // Bericht.pdf
Console.WriteLine(auftraege.Count);      // 2

string dokument = auftraege.Dequeue();
Console.WriteLine($"Drucke: {dokument}"); // Drucke: Bericht.pdf
Console.WriteLine(auftraege.Peek());      // Folien.pdf
Console.WriteLine(auftraege.Count);       // 1
```

Die erste Ausgabe ändert die Queue nicht. Deshalb liefert `Dequeue` ebenfalls `Bericht.pdf`. Nun rückt `Folien.pdf` in der logischen Reihenfolge an die erste Stelle.

### 6.2 Eine Queue abarbeiten

`Peek` und `Dequeue` lösen bei leerer Queue eine `InvalidOperationException` aus. Wenn wir alle Aufträge verarbeiten möchten, prüfen wir deshalb `Count > 0` vor jeder Entnahme. Jeder Durchlauf entnimmt genau einen Auftrag. Sobald keiner mehr vorhanden ist, endet die Schleife.

```csharp
Queue<string> auftraege = new Queue<string>();
auftraege.Enqueue("Bericht.pdf");
auftraege.Enqueue("Folien.pdf");

while (auftraege.Count > 0)
{
    string dokument = auftraege.Dequeue();
    Console.WriteLine($"Drucke: {dokument}");
}

Console.WriteLine(auftraege.Count); // 0
```

Die Ausgabe beginnt mit `Drucke: Bericht.pdf` und `Drucke: Folien.pdf`. Lassen Sie beide `Enqueue`-Zeilen weg. Nun ist die Bedingung bereits bei der ersten Prüfung falsch. Das Programm erreicht direkt die Ausgabe der 0.

### 6.3 Hintergrund: Ein Array als Ringpuffer

Bei einer Liste führt das Löschen an Index 0 dazu, dass die folgenden Elemente aufrücken. Eine `Queue<T>` in .NET verwendet intern ein Array und merkt sich die Position des vordersten Eintrags. Bei der Entnahme rückt diese Position um einen Platz weiter. Die anderen Werte müssen für diese Entnahme nicht verschoben werden. Erreicht das Ende der Queue das Ende des Arrays, kann es vorne frei gewordene Plätze wiederverwenden. Weil die Positionen nach dem letzten Platz wieder am ersten beginnen, spricht man von einem **Ringpuffer**. [Dokumentation zu `Queue<T>`](https://learn.microsoft.com/de-de/dotnet/api/system.collections.generic.queue-1?view=net-10.0)

## 7. Der Stapel (`Stack<T>`)

### 7.1 Zuletzt hinzugefügt, zuerst entnommen

Legen Sie Karte A auf den Tisch, dann B darauf und zuletzt C. Wenn Sie eine Karte vom Stapel nehmen, greifen Sie auf C zu. Danach liegt B oben. Ein **Stapel** arbeitet genau nach dieser Regel. Sie heißt **LIFO** (*Last In, First Out*).

```text
oben    C  ← als Nächstes dran
        B
unten   A
```

| Methode | Was passiert? |
|---|---|
| `Push(wert)` | Legt einen Wert oben auf den Stapel. |
| `Peek()` | Gibt den obersten Wert zurück. Der Wert bleibt auf dem Stack. |
| `Pop()` | Gibt den obersten Wert zurück und entfernt ihn. |

Eine Rückgängig-Funktion braucht die zuletzt ausgeführte Bearbeitung zuerst. Ein Editor kann deshalb zu jeder Änderung einen Eintrag auf den Stack legen. In einem echten Editor müsste dieser Eintrag auch die Daten enthalten, mit denen sich die Änderung zurücknehmen lässt. Im Beispiel speichern wir nur die Namen der Aktionen und sehen uns an, in welcher Reihenfolge der Stack sie liefert.

```csharp
Stack<string> aktionen = new Stack<string>();
aktionen.Push("Text schreiben");
aktionen.Push("Absatz löschen");

if (aktionen.Count > 0)
{
    string letzteAktion = aktionen.Pop();
    Console.WriteLine(letzteAktion); // Absatz löschen
}

if (aktionen.Count > 0)
{
    Console.WriteLine(aktionen.Peek()); // Text schreiben
}
```

Der erste Aufruf entnimmt `"Absatz löschen"`. Danach ist `Count` gleich 1. `Peek` liest `"Text schreiben"` und lässt den Eintrag oben liegen. Wie bei der Queue prüfen wir vor dem Zugriff, ob noch ein Eintrag vorhanden ist. Bei einem leeren Stack führen `Pop` und `Peek` zu einer `InvalidOperationException`. [Dokumentation zu `Stack<T>`](https://learn.microsoft.com/de-de/dotnet/api/system.collections.generic.stack-1?view=net-10.0)

### 7.2 Einen Stapel vollständig leeren

Wenn wir Werte nacheinander auf einen Stack legen und anschließend alle entnehmen, kehrt sich die Reihenfolge um. Das folgende Programm legt 1, 2 und 3 auf den Stapel. `Console.Write` schreibt jede entnommene Zahl direkt hinter die vorige Ausgabe. Das abschließende `Console.WriteLine()` fügt den Zeilenumbruch an.

```csharp
Stack<int> stapel = new Stack<int>();
stapel.Push(1);
stapel.Push(2);
stapel.Push(3);

while (stapel.Count > 0)
{
    Console.Write(stapel.Pop());
}

Console.WriteLine();
```

| Vor dem Durchlauf | Oben | `Count` | Ausgabe nach dem Durchlauf |
|---|---:|---:|---|
| 1. Durchlauf | 3 | 3 | `3` |
| 2. Durchlauf | 2 | 2 | `32` |
| 3. Durchlauf | 1 | 1 | `321` |

Bei der folgenden Prüfung ist `Count` gleich 0. Die Schleife endet. Ersetzen Sie gedanklich den Stack durch eine Queue. Wenn Sie dieselben Zahlen in derselben Reihenfolge mit `Enqueue` anstellen und mit `Dequeue` entnehmen, ergibt sich `123`. Bei beiden Strukturen steuern die Methoden, welcher Eintrag als Nächstes verfügbar ist.

Bearbeiten Sie jetzt die Aufgaben 7 und 8. Zeichnen Sie für den Drucker die Warteschlange und für das Wort den Stapel nach jedem Schritt auf. In der Wortaufgabe liefert `foreach` über einen `string` einzelne `char`-Werte. Für die verwendeten Buchstaben funktioniert das Umkehren auf dieser Ebene. [Zeichen und Strings aus Termin 5](../Termin_5_Strings/Informatik_5_strings_script.md) · [Aufgaben zu Termin 9](Aufgaben_9.md)

## 8. Werkzeugübersicht und Selbstkontrolle

Gehen Sie bei der Wahl einer Datenstruktur von der Operation aus, die das Programm regelmäßig ausführt. Benötigen Sie eine bestimmte Position, kennen Sie einen Schlüssel oder entscheidet die Reihenfolge des Einfügens, welcher Wert als Nächstes verarbeitet wird? Die folgende Übersicht verbindet diese Anforderungen mit der passenden Schreibweise.

| Was möchten Sie tun? | Datenstruktur | Häufiger Zugriff |
|---|---|---|
| Eine feste Anzahl nummerierter Plätze verwalten | Array `T[]` | `werte[index]`, `Length` |
| Eine Folge mit veränderlicher Anzahl verwalten | `List<T>` | `werte[index]`, `Add(wert)`, `Count` |
| Einen Wert zu einem Schlüssel finden | `Dictionary<TKey, TValue>` | `ContainsKey(schluessel)`, `[schluessel]` |
| Eindeutige Werte speichern und auf Mitgliedschaft prüfen | `HashSet<T>` | `Add(wert)`, `Contains(wert)` |
| Den zuerst eingereihten Eintrag zuerst bearbeiten | `Queue<T>` | `Enqueue(wert)`, `Dequeue()` |
| Den zuletzt abgelegten Eintrag zuerst bearbeiten | `Stack<T>` | `Push(wert)`, `Pop()` |