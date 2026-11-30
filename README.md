# NEXUS — Windows Forms

Juego 2D en C# y Windows Forms con registro de cadete, mapa, realidades, combate, secuencia espacial y persistencia de una partida en SQL Server.

## Descarga directa

[⬇ Descargar NEXUS para Windows x64 (ZIP)](https://github.com/yuryvasquezvoley-wq/Nexus.V.02/releases/download/v1.0.1/NEXUS-v1.0.1-win-x64.zip)

El enlace apunta directamente al ZIP adjunto a la versión **v1.0.1**. La versión más reciente v1.0.2 no tiene un ZIP adjunto, por eso el enlace anterior que usaba `releases/latest/download` devolvía «página no encontrada».

La descarga es un paquete ZIP. Extrae su contenido y ejecuta `NexusWindowsForm.exe`. El juego requiere **.NET 11 Desktop Runtime x64**. Para guardar o cargar partidas, configura SQL Server y crea la base de datos con `database/sql/01_crear_base.sql`.

## Requisitos

- Windows 10/11.
- .NET 11 Desktop Runtime x64 para ejecutar el ZIP.
- Para abrir y compilar el código: Visual Studio con la carga **Desarrollo de escritorio de .NET** y el SDK .NET 11.
- SQL Server LocalDB (incluido normalmente con Visual Studio) o una instancia SQL Server accesible para guardar y cargar partidas.
- SQL Server Management Studio es opcional, útil para ejecutar los scripts y revisar las evidencias.

## Abrir, compilar y ejecutar

Abre `Nexus.V.02.slnx` en Visual Studio, selecciona `NexusWindowsForm` como proyecto de inicio y ejecuta. También puedes compilar desde la raíz:

```powershell
dotnet build Nexus.V.02.slnx
```

## Crear la base de datos

En una consola con `sqlcmd` y acceso a LocalDB, desde la raíz del repositorio:

```powershell
sqlcmd -S "(localdb)\\MSSQLLocalDB" -E -i "database\\sql\\01_crear_base.sql"
sqlcmd -S "(localdb)\\MSSQLLocalDB" -E -i "database\\sql\\02_prueba_esquema.sql"
```

NEXUS usa por defecto:

```text
Data Source=(LocalDB)\\MSSQLLocalDB;Initial Catalog=NexusGame;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=5
```

Para otra instancia, define `NEXUS_SQL_CONNECTION` antes de iniciar el juego. Ejemplo para PowerShell:

```powershell
$env:NEXUS_SQL_CONNECTION = "Data Source=localhost;Initial Catalog=NexusGame;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=5"
```

Después, puedes guardar/cargar desde los botones del mapa o desde el menú principal. **GUARDAR PARTIDA** en el menú conserva en SQL el estado de la sesión al volver desde el mapa; **CARGAR PARTIDA** abre directamente el último guardado y **ELIMINAR PARTIDA** borra el slot y sus datos relacionados en una transacción. Se necesita iniciar o cargar una sesión antes de guardar desde el menú. La partida no se guarda automáticamente.

## Base de código

- `NexusWindowsForm/Form1.cs`: menú y música.
- `NexusWindowsForm/Form2.cs`: registro y, después del inicio, mapa, controles, encuentros, recursos y guardado/carga.
- `NexusWindowsForm/Form3.cs`: historia de misión y continuación hacia el mapa.
- `NexusWindowsForm/Form4.cs`: secuencia arcade de meteoritos.
- `NexusWindowsForm/Persistencia/`: modelo de estado, reglas simples y repositorio SQL Server.
- `database/sql/`: creación del esquema, prueba transaccional y consultas de verificación.
- `NexusWindowsForm/Resources/`: gráficos y audio del juego.
- `docs/`: arquitectura, configuración, pruebas y evidencia.

## Documentos

- [Arquitectura y flujo](docs/ARQUITECTURA.md)
- [Reconstrucción limpia y SQL](docs/RECONSTRUCCION.md)
- [Pruebas y depuración](docs/PRUEBAS_DEBUGGING.md)
- [Evidencias que debes enviar](docs/EVIDENCIAS_PARA_ENVIAR.md)
- [Consultas SQL de verificación](database/sql/03_consultas_verificacion.sql)
- [Evaluación de ingeniería](ENGINEERING_REVIEW.md)

## Estado de verificación en este entorno

Se compiló y empaquetó el juego para Windows x64 desde la rama `feature/nexus-windows-form`, commit `805944f`. NuGet mostró el aviso `NU1900` porque no pudo consultar los datos de vulnerabilidad del feed durante la compilación. No se completó una prueba de guardado y carga contra SQL Server en este entorno; ese flujo depende de que cada equipo configure y tenga disponible su instancia. La versión empaquetada para descargar está en la GitHub Release [NEXUS v1.0.1](https://github.com/yuryvasquezvoley-wq/Nexus.V.02/releases/tag/v1.0.1).
