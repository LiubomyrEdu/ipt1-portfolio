**Erstellungsdatum:** 

*30/11/26*  

**Datum der letzten Aktualisierung:** 

*14/12/26*  

#### 1. Ziel
**Aufgabe:** Mensa-Erweiterung  
*Ich muss ein Programm in C# erstellen, das den Mensa-Rabatt berechnet.*
___
#### 2. Erstellungsprozess:
###### Nach dem EVA-Prinzip wurden die Hauptaufgaben definiert
- Der Benutzer gibt den **Produktnamen**, den **Preis in CHF** mit zwei Nachkommastellen und die **Anzahl der Produkte** für den Kauf ein
- Der Benutzer erhält einen Rabatt abhängig von der Warenmenge

###### Grundstruktur des Programms wurde erstellt:
- Variablen zur Datenspeicherung
- Eingabeaufforderung an den Benutzer für Namen, Preise und Anzahl der Produkte
- Berechnung des Rabatts abhängig von der Kaufmenge

###### Aktualisierung:
- Code-Optimierung, Kürzung unnötiger Teile
- Erstellung einer separaten Klasse `Produkt`
- Erstellung einer Liste, die der Verkäufer vor Arbeitsbeginn ausfüllen kann
- Aktualisierung des Designs der Nachrichten- und Belegausgabe
- Hinzufügen von Textkürzung (Textabschneiden)
- Ersetzen der `while`-Schleife für `Menge` durch eine `do-while`-Schleife
___
##### Neue geplante Funktionen:
- Trennung des Arbeitsbereichs von Verkäufer und Kunde
- Erstellung eines Konten- und Registrierungssystems
- Einführung einer "Bibliothek", eines Ortes, an dem bereits erfasste Produkte im System gespeichert bleiben
___
#### 3. Reflexion & Erkenntnisse
- **Was lief gut:** Die Erstellung des Basisteils des Programms, dies hat nicht viel Zeit in Anspruch genommen
- **Herausforderungen:**

| LS  | Datum      | Was lief gut                                                                               | Herausforderungen                                                                   | Komplexität* | Notizen                                                                                                             |
| --- | ---------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------- |
| 1   | *12/10/26* | "Programmieren"                                                                            | Debugging                                                                           | 2            |                                                                                                                     |
| 2   | *19/10/26* | Zu verstehen, wie Git/GitHub funktioniert                                                  | Die Befehle zu merken                                                               | 5            |                                                                                                                     |
| 3   | *26/10/26* | Für mich war es einfach                                                                    | -                                                                                   | 1            | Dank Obsidian wusste ich bereits, wie man mit `.md` - Dateien arbeitet                                              |
| 4   | *02/11/26* | Das Wesen des Prinzips zu verstehen                                                        | Im Text identifizieren                                                              | 3            | Schwierigkeiten gab es aufgrund der Sprache                                                                         |
| 5   | *09/11/26* | Für mich war es einfach                                                                    | -                                                                                   | 1            | Das hatten wir schon einmal durchgemacht                                                                            |
| 6   | *16/11/26* | Die Programmbasis erstellen                                                                | Das Programm modifizieren (Debugging, Verbesserung der Funktionalität, Fehlersuche) | 4            | Eine der interessantesten Aufgaben                                                                                  |
| 7   | *23/11/26* | Die Logik zu verstehen                                                                     | Wie funktioniert die `do while` - Schleife                                          | 2            | Ich war mit diesem Thema bereits teilweise vertraut                                                                 |
| 8   | 30/11/26   | Die Erstellung des Basisteils des Programms, dies hat nicht viel Zeit in Anspruch genommen | Das System zum Kürzen von Text, damit es das Design nicht verändert                 | 4            |                                                                                                                     |
| 9   | 14/12/26   | Aktualisierung der `Menge`-Schleife                                                        | Zusätzliche Fehlerüberprüfung                                                       | 3            | Das Problem muss behoben werden, bei dem der Benutzer den Editor verlassen kann, ohne ein Produkt erstellt zu haben |


Der Komplexitätsgrad wird wie folgt berechnet: 1 – sehr einfach, 5 – sehr schwierig

Das Datumsformat *02/11/26* ist möglicherweise ungenau
