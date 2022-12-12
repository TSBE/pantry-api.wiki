### <img src="https://static.cdnlogo.com/logos/c/27/c.svg" alt="csharp logo" width="50px" height="50px" /> Programmiersprache - C\#

Diese Anwendung verwendet eine Web-API als Backend die in [C#](https://docs.microsoft.com/en-us/dotnet/csharp/) geschreiben ist.
C# ist eine Programmiersprache auf der .NET-Plattform, für Webanwendungen wird oft ASP.NET Core verwendet. Die API wird als eine RESTful-Schnittstelle erstellt, die mittels JSON Daten über HTTP Mehtoden austauscht.

Die neueste Version von .NET, die vollständig veröffentlicht wurde, ist .NET 7, die C# 11 als die aktuellste Sprachversion enthält
Für die Anwendung wird wenn möglich auf diese Version zurückgegriffen.

----

### <img src="https://www.nuget.org/Content/gallery/img/logo-og-600x600.png" alt="nuget package manager logo" width="50px" /> Paketmanager - NuGet

Der Paketmanager [NuGet](https://www.nuget.org/) ist der Standard im Ecosystem von .NET-Anwendungen. Für die Softwarebibliotheken wird dieser selbst für das Framework verwendet.

Die aktuellste NuGet-Version, ist momentan die Version `6.3.1`, gemäss [Nuget.org](https://www.nuget.org/downloads).

----

### <img src="https://upload.wikimedia.org/wikipedia/commons/a/ab/Swagger-logo.png" alt="swagger logo" width="50px" /> API Dokumentation - Swagger

Für eine aktuelle Schnittstellen Dokumentation wird auf den OpenAPI Standard und das Tool [Swagger](https://swagger.io/) gesetzt. Dies erlaubt uns, eine Live-Dokumentation der implementierten Schnittstelle zu generieren. Dies wird möglich wenn man den Code mit der XML Kommentar notation kommentiert.

Die aktuellste Version ist laut [NuGet-Seite](https://www.nuget.org/packages/swashbuckle.aspnetcore.swagger/) `6.4.0`, die auch mit unserer Anwendung kompatibel ist.

----

### <img src="https://www.nuget.org/profiles/xunit/avatar?imageSize=128" alt="xunit logo" width="50px" heigth="50px" /> Testen - Xunit

Für die Unittests und Integrationstests wird das [xUnit](https://www.nuget.org/packages/xunit) Framework eingesetzt, da es noch mehr funktionalitäten als MS-Test zur verfügung stellt.

Für die bessere lesbarkeit der Tests wird noch auf die Erweiterungen [FluentAssertions](https://www.nuget.org/packages/FluentAssertions) zurückgegriffen.
Damit wir den abhängikeiten im Code, für unsere Tests, abstrahieren können wird auf [NSubstitute](https://www.nuget.org/packages/NSubstitute) gesetzt.

Weitere Informationen dazu finden sind im Testing dokumentiert.

----

### <img src="https://wiki.postgresql.org/images/a/a4/PostgreSQL_logo.3colors.svg" alt="postgresql logo" width="50px" height="50px"/> Datenbank - PostgreSQL

Für die Datenhaltung wird auf eine SQL-Datenbank gesetzt. Spezifischer wird [PostgreSQL](https://www.postgresql.org) genutzt. Diese Datenbank läuft in einem eigenständigen Container bei Infomaniak. Für einen bequemen Datenbankzugriff wird, [Entity Framework](https://learn.microsoft.com/en-us/ef/) Core (EF) als Object Relational Mapper (ORM), benutzt. Es wird auf Model-First für die erstellung der Datenbankdefinition gesetzt. Das Datenbankschema kann in Form von C#-Klassen geschrieben werden und mit hilfe von Konfigurationsdefinitionen können die Bezihungen zwischen den Klassen definiert werden. Diese Definition ermöglicht Entity Framework die nötigen Data Definition Language (DDL) Skripte zu erstellen.  

----

### <img src="https://avatars.githubusercontent.com/u/2824157?s=200&v=4" alt="auth0 logo" width="50px" /> Login - Auth0

Für die Integration von Auth0 in unserem Backend wird auf [Microsoft.AspNetCore.Authentication.JwtBearer](https://www.nuget.org/packages/Microsoft.AspNetCore.Authentication.JwtBearer) gesetzt.

----
