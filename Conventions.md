# Commit-Nachricht

_Dies ist ein Ausschnitt, aus [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary)._


Um einheitliche Commit-Nachrichten für das gesamte Projekt zu erhalten, wird das folgende Commit-Muster verwendet:
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Commit-Nachrichten sind in drei Teile aufgeteilt:
1. `<type>`: Welche Art von Commit. (z.B. `fix` `feat`)
2. `<scope>`: Geltungsbereich in Klammern. (z.B. `(api)` `(db)`)
3. `<description>`: Ist eine kurze Zusammenfassung der Codeänderungen (z.B. `fix foo to enable bar`)

Komplettes Beispiel:
```
fix: fix foo to enable bar

This fixes the broken behavior of the component by doing xyz. 

BREAKING CHANGE
Before this fix foo wasn't enabled at all, behavior changes from <old> to <new>

Closes #123
```

### Typ
Der Commit-Typ kann Folgendes beinhalten:

* **feat**: mit den Änderungen wird eine neue Funktion eingeführt
* **fix**: eine Fehlerbehebung wurde durchgeführt
* **chore**: Änderungen, die sich nicht auf eine Fehlerbehebung oder eine neue Funktion beziehen und keine src- oder Testdateien verändern (z.B. Aktualisierung von Bibliotheken)
* **refactor**: refaktorisierter Code, der weder einen Fehler behebt noch eine Funktion hinzufügt
* **docs**: Aktualisierungen der Dokumentation wie z.B. die README oder andere Markdown-Dateien
* **style**: Änderungen, die sich nicht auf die Bedeutung des Codes auswirken und wahrscheinlich mit der Formatierung des Codes zu tun haben, wie z.B. Leerzeichen, fehlende Semikolons, usw.
* **test**: Einfügen neuer oder Korrigieren früherer Tests
* **perf**: Leistungsverbesserungen
* **ci**: Änderungen an den CI/CD-Konfigurationsdateien und -Skripten
* **build**: Änderungen, die das Build-System oder externe Abhängigkeiten betreffen
* **revert**: macht eine frühere Übertragung rückgängig



# Git Branches
Das folgende Muster wird für Branches verwendet:
```
<type>/<ticket>-<titel>
```

Beispiele:
```
fix/#418-tee-pot
perf/#404-not-found
ci/#42-works-on-my-machine
```