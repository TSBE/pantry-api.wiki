### Ordner

```shell
pantry-api
 ┣ 📂src
 ┃ ┣ 📂Pantry.Common
 ┃ ┣ 📂Pantry.Core
 ┃ ┃ ┣ 📂Mappers
 ┃ ┃ ┣ 📂Persistence
 ┃ ┃ ┃ ┣ 📂Configurations
 ┃ ┃ ┃ ┣ 📂Entities
 ┃ ┃ ┃ ┃ ┗ 📜Device.cs
 ┃ ┃ ┃ ┣ 📂Enums
 ┃ ┃ ┃ ┃ ┗ 📜DevicePlatformType.cs
 ┃ ┃ ┃ ┣ 📂Migrations
 ┃ ┃ ┃ ┃ ┗ 📜AppDbContextModelSnapshot.cs
 ┃ ┃ ┃ ┗ 📜AppDbContext.cs
 ┃ ┣ 📂Pantry.DockerCompose
 ┃ ┃ ┗ 📜docker-compose.yml
 ┃ ┣ 📂Pantry.Features
 ┃ ┗ 📂Pantry.Service
 ┣ 📂tests
 ┃ ┣ 📂Pantry.Tests.Common
 ┃ ┃ ┗ 📜IntegrationTestWebApplicationFactoryBase.cs
 ┃ ┗ 📂Pantry.Tests.Component
 ┃ ┃ ┣ 📂Integration
 ┃ ┃ ┃ ┗ 📜SwaggerFixture.cs
 ┃ ┃ ┣ 📂Unit
 ┃ ┃ ┃ ┗ 📜CreateDeviceCommandHandlerFixture.cs
 ┣ 📜Pantry.sln
```

### Erklärung

Alle Ordner innerhalb der `pantry-api` Solution sind jeweils eigene C#-Projekte mit eigenen Abhängigkeiten (Projekt Referenzen).

- **ROOT**<br />
Beinhaltet die Solution, Readme und Code-Richtlinien.
- **src**<br />
Unter diesem Ordner sind alle Projekte für die Applikation zu finden.
- **tests**<br />
Hier sind alle Test und deren Hilfsprojekte zu finden.

#### Src

- **Pantry.Common**<br />
Allgemeine Hilfsdateien.
- **Pantry.Core**<br />
Datenbank relevante Dateien von Entity Framework.
- **Pantry.DockerCompose**<br />
Docker Compose Projekt für die lokale Ausführung des Projekts.
- **Pantry.Features**<br />
Dieser Ordner enthält die meisten Daten. Unteranderem die API-Controller die Models für Response, Request und deren Validierung. Zudem sind dann noch die Objekt-Mapper Definitionen zu finden. Für die Datenkommunikation wird auf ein Message Bus gesetzt, hierfür sind die Commands/Querys und deren Handler hier implementiert. Ausser dem WebFeature können hier auch noch weitere Features definiert sein. (z.B. aufruf einer externen API)
- **Pantry.Service**<br />
Hier ist das Konsolen Projekt für die Webanwendung zu finden mit dem Einstigspunkt.

#### Tests

- **Pantry.Tests.Common**<br />
Hilfsdateien für die Tests
- **Pantry.Tests.Component**<br />
Hier sind die Unit- & Integrationstests zu finden
