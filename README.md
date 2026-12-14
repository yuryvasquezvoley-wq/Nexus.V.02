# NEXUS — Windows Forms

Videojuego 2D de escritorio desarrollado en C# con Windows Forms. Incluye registro del cadete, exploración de dos realidades, enemigos y combate, recursos, secuencia arcade y persistencia de una partida mediante SQL Server.

## Release Candidate

**Versión objetivo:** `v1.0.0-rc.1`  
**Rama de trabajo:** `feature/nexus-windows-form`

Esta rama se prepara para pruebas externas (QA). La RC1 debe evaluarse siguiendo [la guía de instalación y pruebas](docs/QA_RC1.md). No se debe considerar validado el guardado/cargado con SQL Server hasta completar la prueba integral en una instancia disponible.

## Descarga — Última versión gg

**Paquete más reciente para Windows x64:** [Descargar “Última versión gg” desde GitHub Actions](https://github.com/yuryvasquezvoley-wq/Nexus.V.02/actions/runs/48865037505).

En la sección **Artifacts** de esa ejecución, descarga **“Última versión gg”**. El ZIP descargado por GitHub contiene el paquete `Última versión gg.zip`, que incluye `NexusWindowsForm.exe` y sus dependencias. Esta compilación corresponde al commit `1b6c0ba1e8bfe62109c54628627e46360d7e1736` de la rama `feature/nexus-windows-form`.

> Nota: GitHub Actions conserva este artefacto hasta el 10 de enero de 2027. Para una publicación permanente en Releases se debe adjuntar el ZIP como activo de una Release.

### Instalación y ejecución

1. Descarga el artefacto **“Última versión gg”** desde el enlace anterior.
2. Abre el ZIP descargado y extrae el archivo interno `Última versión gg.zip`.
3. Extrae el contenido de ese segundo ZIP en una carpeta de Windows.
4. Ejecuta `NexusWindowsForm.exe`.

El paquete es autocontenido para Windows x64 e incluye el runtime de .NET. SQL Server sigue siendo un requisito independiente para guardar, cargar y eliminar partidas.

## Requisitos

- Windows 10/11 de 64 bits.
- .NET 11 SDK para compilar. El paquete descargable es autocontenido e incluye el runtime necesario.
- Visual Studio con la carga **Desarrollo de escritorio de .NET**, o CLI de .NET 11.
- SQL Server LocalDB o una instancia SQL Server accesible para guardar, cargar y eliminar la partida.
- SQL Server Management Studio o `sqlcmd` para ejecutar y verificar los scripts SQL (opcional).

## Instalación, configuración y compilación

Clona el repositorio y entra a su carpeta:

```powershell
git clone https://github.com/yuryvasquezvoley-wq/Nexus.V.02.git
cd Nexus.V.02
git checkout feature/nexus-windows-form
```

Abre `Nexus.V.02.slnx` en Visual Studio, establece `NexusWindowsForm` como proyecto de inicio y ejecuta con F5. Desde PowerShell también puedes compilar:

```powershell
dotnet restore .\Nexus.V.02.slnx
dotnet build .\Nexus.V.02.slnx -c Release
```

El ejecutable de compilación se genera dentro de `NexusWindowsForm\bin\Release\net11.0-windows\`.

Para publicar una carpeta autocontenida para Windows x64:

```powershell
dotnet publish .\NexusWindowsForm\NexusWindowsForm.csproj -c Release -r win-x64 --self-contained true -o .\publish\win-x64
```

Ejecuta `publish\win-x64\NexusWindowsForm.exe`. La publicación autocontenida incluye el runtime de .NET, pero SQL Server sigue siendo un requisito independiente para las operaciones de persistencia.

## Configuración de SQL Server

El juego utiliza por defecto LocalDB:

```text
Data Source=(LocalDB)\MSSQLLocalDB;Initial Catalog=NexusGame;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=5
```

Desde la raíz del repositorio, crea la base y ejecuta la prueba de esquema:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -i "database\sql\01_crear_base.sql"
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -i "database\sql\02_prueba_esquema.sql"
```

Para utilizar otra instancia, configura la variable de entorno antes de abrir el juego. Ejemplo para una instancia local:

```powershell
$env:NEXUS_SQL_CONNECTION = "Data Source=localhost;Initial Catalog=NexusGame;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=5"
```

La cadena debe corresponder a una instancia existente, con la base `NexusGame` creada y permisos para la cuenta que ejecuta el juego. No publiques contraseñas, tokens ni cadenas de conexión con credenciales en GitHub. Para una instancia remota, el administrador debe habilitar y proteger el acceso de red; no expongas SQL Server directamente a Internet.

## Funcionalidades disponibles

- Menú principal, registro de cadete e introducción de misión.
- Exploración y cambio entre REALIDAD 102 y REALIDAD 999.
- Movimiento, obstáculos, enemigos, encuentros y combate.
- Gestión de vida, energía, conexión, células médicas y núcleos.
- Secuencia arcade de meteoritos.
- Guardar, continuar/cargar y eliminar el único espacio de partida en SQL Server.
- Persistencia de datos principales, núcleos, enemigos, objetos y portales.

## Operaciones CRUD y persistencia

El repositorio `RepositorioPartidasSql` implementa creación/actualización al guardar, lectura al cargar y eliminación del espacio guardado. Las operaciones SQL usan parámetros y transacciones. Para las colecciones relacionadas, guardar reemplaza sus filas dentro de la misma transacción.

La base contiene cinco tablas: `Partida`, `NucleoPartida`, `EnemigoPartida`, `ObjetoPartida` y `PortalPartida`. El esquema actual permite **un solo espacio de guardado (SlotId = 1)**. El juego no realiza guardado automático: el usuario debe utilizar los controles de guardar.

## Datos de prueba para QA

No existe inicio de sesión ni usuario/contraseña de aplicación. Para probar el registro, se puede utilizar el cadete ficticio:

- Nombre: `Cadete QA`
- Edad: `20`

Realiza las pruebas de guardado en una base de datos de prueba, nunca sobre datos personales o una base compartida sin autorización. Pasos y resultados esperados: [docs/QA_RC1.md](docs/QA_RC1.md).

## Limitaciones conocidas y pendientes

- El guardado utiliza un solo slot; no hay selección de múltiples partidas.
- No existe guardado automático.
- Guardar/cargar/eliminar requiere que SQL Server esté disponible y que la conexión esté correctamente configurada.
- La revisión técnica anterior pudo compilar el proyecto, pero no logró completar la prueba integral de guardar, cerrar y continuar contra SQL Server. Esa validación queda como pendiente de QA y está registrada en GitHub Issues.
- La compilación anterior reportó advertencias de NuGet (`NU1900`) al no poder consultar el feed de vulnerabilidades; revisar el resultado en el entorno de QA.
- La aplicación es de escritorio para Windows; no es una aplicación web ni ofrece instalador MSI en esta entrega.

## Documentación del proyecto

- [Guía de QA RC1: instalación, ejecución y casos de prueba](docs/QA_RC1.md)
- [Arquitectura y flujo](docs/ARQUITECTURA.md)
- [Reconstrucción limpia y SQL](docs/RECONSTRUCCION.md)
- [Pruebas y depuración](docs/PRUEBAS_DEBUGGING.md)
- [Evidencias para enviar](docs/EVIDENCIAS_PARA_ENVIAR.md)
- [Scripts SQL](database/sql/)
- [Engineering Review](ENGINEERING_REVIEW.md)

## Estructura principal

- `NexusWindowsForm/Form1.cs`: menú principal.
- `NexusWindowsForm/Form2.cs`: registro, mapa, controles, encuentros, recursos y persistencia.
- `NexusWindowsForm/Form3.cs`: historia de misión.
- `NexusWindowsForm/Form4.cs`: secuencia arcade.
- `NexusWindowsForm/Persistencia/`: modelo de estado, reglas y repositorio SQL.
- `database/sql/`: creación, prueba y verificación del esquema.
- `NexusWindowsForm/Resources/`: recursos gráficos y de audio.
- `docs/`: arquitectura, configuración, pruebas y evidencias.
