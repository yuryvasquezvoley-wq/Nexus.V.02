# NEXUS — Guía de instalación y pruebas QA RC1

**Producto:** NEXUS (Windows Forms / C#)  
**Versión candidata:** v1.0.0-rc.1  
**Rama:** feature/nexus-windows-form  
**Alcance:** exclusivamente el videojuego NEXUS y su persistencia SQL Server.

## 1. Requisitos del equipo de pruebas

- Windows 10/11 x64.
- .NET 11 Desktop Runtime x64 para ejecutar; .NET 11 SDK para compilar.
- Para persistencia: SQL Server LocalDB o una instancia SQL Server accesible.
- Para preparar la base: SQL Server Management Studio o herramienta `sqlcmd`.

NEXUS no requiere usuario ni contraseña de aplicación. La cuenta de Windows que ejecuta el juego debe tener permisos en la base SQL configurada.

## 2. Obtener e iniciar el proyecto

```powershell
git clone https://github.com/yuryvasquezvoley-wq/Nexus.V.02.git
cd Nexus.V.02
git checkout feature/nexus-windows-form
dotnet restore .\Nexus.V.02.slnx
dotnet build .\Nexus.V.02.slnx -c Release
```

En Visual Studio, abre `Nexus.V.02.slnx`, selecciona `NexusWindowsForm` como proyecto de inicio y presiona F5. Por CLI, inicia el ejecutable generado en `NexusWindowsForm\bin\Release\net11.0-windows\`.

Para crear una publicación autocontenida:

```powershell
dotnet publish .\NexusWindowsForm\NexusWindowsForm.csproj -c Release -r win-x64 --self-contained true -o .\publish\win-x64
```

Luego ejecuta `publish\win-x64\NexusWindowsForm.exe`.

## 3. Preparar SQL Server

Con LocalDB instalado, ejecuta desde la raíz:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -i "database\sql\01_crear_base.sql"
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -i "database\sql\02_prueba_esquema.sql"
```

Si se utiliza otra instancia, configura `NEXUS_SQL_CONNECTION` antes de iniciar NEXUS:

```powershell
$env:NEXUS_SQL_CONNECTION = "Data Source=localhost;Initial Catalog=NexusGame;Integrated Security=True;TrustServerCertificate=True;Connect Timeout=5"
```

La base debe llamarse `NexusGame` y contener las cinco tablas del script. No compartas credenciales reales ni habilites el servidor SQL para Internet. Utiliza una base de pruebas.

## 4. Datos de prueba

- Nombre del cadete: **Cadete QA**
- Edad: **20**
- No hay credenciales de inicio de sesión.
- Utiliza un espacio de guardado de prueba; el sistema solo dispone de `SlotId = 1`.

## 5. Casos de prueba

Marca cada caso después de ejecutarlo. Registra resultado, equipo, fecha y evidencia.

| ID | Prueba | Procedimiento | Resultado esperado |
|---|---|---|---|
| QA-01 | Inicio | Abrir NEXUS desde el ejecutable | Aparece el menú principal sin excepción |
| QA-02 | Registro | Iniciar juego e ingresar Cadete QA, edad 20 | Se acepta el registro y se muestra la introducción |
| QA-03 | Formularios | Avanzar desde la historia al mapa | El formulario de mapa aparece y responde |
| QA-04 | Movimiento | Usar W, A, S, D y probar límites/obstáculos | El cadete se mueve y respeta límites y obstáculos |
| QA-05 | Recursos | Recoger recursos y utilizar una célula médica cuando corresponda | HUD y cantidades reflejan los cambios |
| QA-06 | Combate | Acercarse a un enemigo y probar atacar/escapar | Se abre el encuentro y las opciones responden |
| QA-07 | Cambio de realidad | Utilizar un portal disponible | Cambia la realidad y se actualiza el mapa |
| QA-08 | Guardar | Con SQL conectado, guardar desde el mapa | Se confirma el guardado sin error |
| QA-09 | Persistencia | Cerrar el juego y elegir cargar/continuar | Se recuperan cadete, realidad, recursos y estado guardado |
| QA-10 | CRUD - actualizar | Cambiar el estado, guardar otra vez y consultar SQL | Los datos reflejan el último guardado |
| QA-11 | CRUD - eliminar | Usar Eliminar partida desde el menú y confirmar | Se elimina el slot y sus registros relacionados |
| QA-12 | Sin partida | Después de eliminar, intentar cargar | Se informa que no hay partida guardada, sin cierre inesperado |
| QA-13 | SQL desconectado | Detener SQL o usar una cadena de conexión inválida y probar guardar | Se informa el problema; la aplicación no debe cerrarse inesperadamente |
| QA-14 | Cierre | Salir desde el menú y cerrar formularios | La aplicación termina correctamente |

**Importante:** QA-08 a QA-12 son pruebas esenciales de persistencia. La existencia de métodos CRUD en el código no sustituye la ejecución de estos casos contra SQL Server.

## 6. Verificación de la base

Después de guardar, ejecuta:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -d NexusGame -i "database\sql\03_consultas_verificacion.sql"
```

Comprueba que `dbo.Partida` contiene el registro `SlotId = 1` y que las tablas de detalle contienen los datos correspondientes a la partida. Después de eliminar, verifica que el slot y sus detalles ya no existan.

## 7. Funcionalidades incluidas

- Registro de cadete, menú e introducción.
- Dos realidades explorables, movimiento y obstáculos.
- Enemigos, encuentros, combate y recursos.
- Secuencia arcade.
- Persistencia SQL de la partida y sus colecciones.
- Acciones para guardar, cargar/continuar y eliminar el slot.

## 8. Limitaciones conocidas

- Un solo espacio de guardado.
- No hay guardado automático.
- La persistencia depende de SQL Server y de una cadena de conexión válida.
- La prueba integral guardar-cerrar-continuar no quedó demostrada en el Engineering Review; QA debe ejecutarla y registrar evidencia.
- Aplicación de escritorio Windows; no incluye cliente web ni instalador MSI.
- No se incluyen credenciales de prueba porque el juego no implementa autenticación de usuarios.

## 9. Registro de resultado QA

Completar por el estudiante que realiza las pruebas:

- Equipo / sistema operativo:
- Fecha y hora:
- Commit o versión probada:
- Casos aprobados:
- Casos fallidos:
- Pasos para reproducir cada error:
- Capturas o evidencias:
- Observaciones:

No marques un caso como aprobado si no se ejecutó. Los defectos encontrados deben registrarse como GitHub Issues con pasos para reproducirlos.
