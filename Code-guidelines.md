### Microsofts Vorlage

Die Code Richtlinien von Microsofts [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) gelten sofern unten  nicht anders spezifiziert.

### Besondere Regeln

Die folgenden Regeln werden in diesem Projekt verwendet:
- Es werden keine `#region` verwendet.
- Kommentare stehen immer über der Codezeile, die sie beschreiben, und hat eine Leerzeile oberhalb des Kommentars.
- Keine doppelten Leerzeilen innerhalb `.cs` Dateien.
- Variablen werden immer, wenn möglich, mit `var` und nicht mit Typisierung deklariert.
- Getter und Setter werden in der Syntax `{ get; set; }` geschrieben, ausser wenn es durch Frameworks erforderlich ist oder der Zugriff eingeschränkt wird.
- Felder werden in camelCase geschrieben und mit einem `_` vorangestellt.
- Asynchronen Funktionen werden nur dann mit dem Suffix `Async` versehen, wenn es eine mit dem selben Namen als synchrone Funktion gibt.