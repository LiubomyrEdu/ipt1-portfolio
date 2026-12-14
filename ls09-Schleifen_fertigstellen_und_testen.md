#### Test-8.1.1 - Add Product

| input | expected      | result                                                       |
| ----- | ------------- | ------------------------------------------------------------ |
| 0     | error message | Fehler 2.1: Bitte wählen Sie 1 oder 2                        |
| -3    | error message | Fehler 2.1: Bitte wählen Sie 1 oder 2                        |
| 4     | error message | Fehler 2.1: Bitte wählen Sie 1 oder 2                        |
| abc   | error message | Fehler 1.1: Ungültige Eingabe! Bitte geben Sie eine Zahl ein |

#### Test-8.1.2 - Add Product-Price

| input     | expected      | result                   |
| --------- | ------------- | ------------------------ |
| 0         | error message | Fehler: Ungültiger Preis |
| -3        | error message | Fehler: Ungültiger Preis |
| 23.333333 |               | 23.33 CHF                |
| abc       | error message | Fehler: Ungültiger Preis |

#### Test-8.1.3 - Produktnummer

| input | expected      | result                                                       |
| ----- | ------------- | ------------------------------------------------------------ |
| 0     | error message | Fehler 3.1: Produkt nicht gefunden                           |
| -3    | error message | Fehler 3.1: Produkt nicht gefunden                           |
| 4     | error message | Fehler 3.1: Produkt nicht gefunden                           |
| abc   | error message | Fehler 1.3: Ungültige Eingabe! Bitte geben Sie eine Zahl ein |

#### Test-8.1.4 - Menge

| input | expected      | result                      |
| ----- | ------------- | --------------------------- |
| 0     | error message | Fehler 1.4: Ungültige Menge |
| -3    | error message | Fehler 1.4: Ungültige Menge |
| abc   | error message | Fehler 1.4: Ungültige Menge |
