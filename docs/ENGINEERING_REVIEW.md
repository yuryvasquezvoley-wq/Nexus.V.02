# ENGINEERING REVIEW NEXUS

**Fecha:** 30 de noviembre de 2026  
**Repositorio revisado:** `yuryvasquezvoley-wq/Nexus.V.02`  
**Rama de trabajo:** `feature/nexus-windows-form`  
**Alcance:** evaluación del producto NEXUS. Este documento no evalúa el proyecto semestral del equipo.

## Resumen ejecutivo

NEXUS es un videojuego 2D de escritorio hecho con C# y Windows Forms. El repositorio contiene cuatro formularios, lógica de movimiento y combate, modelos para el estado de una partida y un repositorio C# que conecta con SQL Server usando `Microsoft.Data.SqlClient`. También incluye scripts para crear y revisar el esquema `NexusGame`.

La integración está implementada en el código: `Guardar`, `Cargar` y `Eliminar` ejecutan operaciones SQL con parámetros y transacciones. La evidencia local del proyecto reporta una compilación con cero errores y 60 advertencias. Sin embargo, el propio README indica que no se completó una prueba de guardado y recuperación contra LocalDB en ese entorno. Por eso, las funciones SQL de este informe se califican como **implementadas en código; prueba funcional completa pendiente** hasta repetir el flujo desde el juego conectado a una base real.

La propuesta de infraestructura es preliminar para una demostración pequeña: clientes Windows ejecutan el juego y una VM en Proxmox aloja SQL Server Express. La aplicación actual se conecta directamente a SQL Server. Antes de presentar el juego a usuarios externos, conviene agregar una capa de servicio entre el juego y la base para proteger credenciales y limitar el acceso.

## Misión 01 — Technical Assessment

Los siguientes cinco extractos son código real del repositorio. Los enlaces apuntan a los archivos y líneas correspondientes de esta rama.

### 1 Lógica de programación

**Ubicación:** [`Form4.cs`, movimiento de la nave](../NexusWindowsForm/Form4.cs#L193-L217)

```csharp
float dx = (teclas.Contains(Keys.D) ? 1 : 0) - (teclas.Contains(Keys.A) ? 1 : 0);
float dy = (teclas.Contains(Keys.S) ? 1 : 0) - (teclas.Contains(Keys.W) ? 1 : 0);
if (dx != 0 && dy != 0)
{
    dx *= 0.7071f;
    dy *= 0.7071f;
}

float velocidad = Math.Clamp(ClientSize.Width / 190f, 6.5f, 10f);
naveX += dx * velocidad;
naveY += dy * velocidad;
LimitarNave();
```

El método calcula la dirección según las teclas presionadas. La condición reduce el movimiento diagonal para que no sea más rápido que avanzar en una sola dirección; `Math.Clamp` limita la velocidad. Es importante para que la sección arcade se pueda controlar de forma predecible y para mantener la nave dentro de la pantalla.

### 2 Arreglos o colecciones

**Ubicación:** [`EstadoPartida.cs`, colecciones del estado](../NexusWindowsForm/Persistencia/EstadoPartida.cs#L17-L20) y [`RepositorioPartidasSql.cs`, recorrido de enemigos](../NexusWindowsForm/Persistencia/RepositorioPartidasSql.cs#L70-L94)

```csharp
public List<string> NucleosRecolectados { get; set; } = new();
public List<EstadoEnemigo> Enemigos { get; set; } = new();
public List<EstadoObjeto> Objetos { get; set; } = new();
public List<EstadoPortal> Portales { get; set; } = new();
```

Las listas representan cantidades variables de núcleos, enemigos, objetos y portales. `Guardar` recorre esas colecciones para insertar sus registros; `Cargar` las reconstruye desde SQL. Sin estas listas, el guardado solo conservaría los datos principales del cadete, no el resto del mundo.

### 3 Programación orientada a objetos

**Ubicación:** [`EstadoPartida.cs`, clases del modelo](../NexusWindowsForm/Persistencia/EstadoPartida.cs#L3-L25)

```csharp
public sealed class EstadoPartida
{
    public string NombreCadete { get; set; } = "CADETE";
    public int Edad { get; set; }
    public string Realidad { get; set; } = "REALIDAD 102";
    public float PosicionX { get; set; }
    public float PosicionY { get; set; }
    public int Vida { get; set; }
    public int Energia { get; set; }
    public int Conexion { get; set; }
    public int CelulasMedicas { get; set; }
    public float Resistencia { get; set; }
    public bool NaveReparada { get; set; }
    public bool RecuperacionUsada { get; set; }
    public List<string> NucleosRecolectados { get; set; } = new();
    public List<EstadoEnemigo> Enemigos { get; set; } = new();
    public List<EstadoObjeto> Objetos { get; set; } = new();
    public List<EstadoPortal> Portales { get; set; } = new();
}
```

`EstadoPartida` y `EstadoEnemigo` agrupan datos relacionados en clases con responsabilidades claras. La partida contiene una colección de objetos enemigo; el repositorio puede guardar y reconstruir esos objetos sin mezclar la estructura de datos con el dibujo del mapa.

### 4 Formularios y eventos de Windows Forms

**Ubicación:** [`Form2.cs`, conexión de eventos](../NexusWindowsForm/Form2.cs#L190-L212)

```csharp
relojMovimiento.Interval = 16;
relojMovimiento.Tick += (_, _) => ActualizarMovimiento();

btnGuardarPartida.Click += (_, _) => GuardarPartida();
btnCargarPartida.Click += (_, _) => CargarPartida();
KeyPreview = true;
KeyDown += Form2_KeyDown;
KeyUp += Form2_KeyUp;
```

Windows Forms responde a eventos, como el clic, la pulsación de una tecla y el `Tick` de un temporizador. El temporizador actualiza el movimiento aproximadamente cada 16 milisegundos; los botones llaman las funciones de guardar y cargar; `KeyDown` y `KeyUp` permiten registrar el movimiento del jugador.

### 5 Integración de C# con SQL Server

**Ubicación:** [`RepositorioPartidasSql.cs`, conexión y método Guardar](../NexusWindowsForm/Persistencia/RepositorioPartidasSql.cs#L20-L57)

```csharp
using SqlConnection conexion = new(CadenaConexionConfigurada);
conexion.Open();
using SqlTransaction transaccion = conexion.BeginTransaction(IsolationLevel.Serializable);

using (SqlCommand comando = new("""
    UPDATE dbo.Partida
       SET NombreCadete=@nombre, Edad=@edad, Realidad=@realidad,
           PosicionX=@x, PosicionY=@y, Vida=@vida, Energia=@energia,
           Conexion=@conexion, CelulasMedicas=@celulas, Resistencia=@resistencia,
           NaveReparada=@reparada, RecuperacionUsada=@recuperacion,
           FechaGuardado=SYSUTCDATETIME()
     WHERE SlotId=@slot;
    IF @@ROWCOUNT = 0
        INSERT dbo.Partida
            (SlotId, NombreCadete, Edad, Realidad, PosicionX, PosicionY,
             Vida, Energia, Conexion, CelulasMedicas, Resistencia,
             NaveReparada, RecuperacionUsada, FechaGuardado)
        VALUES
            (@slot, @nombre, @edad, @realidad, @x, @y, @vida, @energia,
             @conexion, @celulas, @resistencia, @reparada, @recuperacion,
             SYSUTCDATETIME());
    """, conexion, transaccion))
{
    comando.Parameters.AddWithValue("@slot", SlotId);
    comando.Parameters.AddWithValue("@nombre", estado.NombreCadete);
    comando.Parameters.AddWithValue("@edad", estado.Edad);
    comando.Parameters.AddWithValue("@realidad", estado.Realidad);
    comando.Parameters.AddWithValue("@x", estado.PosicionX);
    comando.Parameters.AddWithValue("@y", estado.PosicionY);
    comando.Parameters.AddWithValue("@vida", estado.Vida);
    comando.Parameters.AddWithValue("@energia", estado.Energia);
    comando.Parameters.AddWithValue("@conexion", estado.Conexion);
    comando.Parameters.AddWithValue("@celulas", estado.CelulasMedicas);
    comando.Parameters.AddWithValue("@resistencia", estado.Resistencia);
    comando.Parameters.AddWithValue("@reparada", estado.NaveReparada);
    comando.Parameters.AddWithValue("@recuperacion", estado.RecuperacionUsada);
    comando.ExecuteNonQuery();
}
```

El método abre una conexión y una transacción; los parámetros envían datos sin concatenarlos dentro del texto SQL. Actualiza el único espacio de guardado y lo inserta si aún no existe. El resto del método reemplaza, dentro de la misma transacción, los núcleos, enemigos, objetos y portales. Si falla una operación, el `catch` revierte la transacción.

### Estado técnico de la misión 01

| Conocimiento | Evidencia en NEXUS | Estado |
|---|---|---|
| Lógica de programación | Dirección, condiciones, límites y ciclos en movimiento, combate y colisiones | Implementado |
| Colecciones | Listas de núcleos, enemigos, objetos y portales | Implementado; falta comprobar su persistencia en una partida real |
| Programación orientada a objetos | Formularios, modelos `EstadoPartida` y `EstadoEnemigo`, y `RepositorioPartidasSql` | Implementado |
| Windows Forms y eventos | Clics, teclas, temporizadores y eventos de dibujo | Implementado |
| C# y SQL Server | `Microsoft.Data.SqlClient`, comandos parametrizados y transacciones | Implementado en código; prueba integral pendiente |

## Misión 02 — Database Assessment

### Esquema existente

El script [`01_crear_base.sql`](../database/sql/01_crear_base.sql) crea la base `NexusGame` y estas cinco tablas:

| Tabla | Información guardada | Claves y reglas relevantes |
|---|---|---|
| `dbo.Partida` | Cadete, edad, realidad, posición, vida, energía, conexión, células, resistencia, nave reparada, recuperación usada y fecha | Clave primaria `SlotId`; solo permite `SlotId = 1` |
| `dbo.NucleoPartida` | Identificadores de núcleos recuperados | Clave compuesta `(SlotId, NucleoId)` y clave foránea a `Partida` |
| `dbo.EnemigoPartida` | Identidad, realidad, posición, destino, vida, velocidad y estado del enemigo | Clave compuesta `(SlotId, EnemigoId)` y clave foránea a `Partida` |
| `dbo.ObjetoPartida` | Objetos que siguen en el mapa, su realidad, categoría e índice | Clave compuesta `(SlotId, Realidad, Tipo, Indice)` y clave foránea a `Partida` |
| `dbo.PortalPartida` | Realidad y posición de cada portal | Clave compuesta `(SlotId, Realidad)` y clave foránea a `Partida` |

No hay una tabla separada llamada `Jugadores`: los datos del cadete se guardan en `Partida`. Las claves foráneas vinculan los registros de detalle con el único espacio de guardado y el esquema declara borrado en cascada.

### Matriz CRUD

La matriz describe lo que está escrito en `RepositorioPartidasSql`. “Indirecto” significa que el método no ejecuta un `UPDATE` de esa tabla: guarda la nueva lista borrando e insertando sus filas dentro de la transacción.

| Tabla | Create | Read | Update | Delete | Estado de prueba |
|---|---|---|---|---|---|
| `Partida` | Sí, `INSERT` si no existe | Sí, `SELECT` en `Cargar` | Sí, `UPDATE` en `Guardar` | Sí, `Eliminar` | Implementado en código; prueba desde el juego pendiente |
| `NucleoPartida` | Sí, inserta los núcleos actuales | Sí, reconstruye la lista al cargar | Sí, indirecto al guardar la lista nueva | Sí, al reemplazar o eliminar partida | Implementado en código; prueba desde el juego pendiente |
| `EnemigoPartida` | Sí, inserta los enemigos actuales | Sí, reconstruye los enemigos al cargar | Sí, indirecto al guardar la lista nueva | Sí, al reemplazar o eliminar partida | Implementado en código; prueba desde el juego pendiente |
| `ObjetoPartida` | Sí, inserta los objetos actuales | Sí, reconstruye los objetos al cargar | Sí, indirecto al guardar la lista nueva | Sí, al reemplazar o eliminar partida | Implementado en código; prueba desde el juego pendiente |
| `PortalPartida` | Sí, inserta los portales actuales | Sí, reconstruye los portales al cargar | Sí, indirecto al guardar la lista nueva | Sí, al reemplazar o eliminar partida | Implementado en código; prueba desde el juego pendiente |
| `Jugadores` | N/A | N/A | N/A | N/A | No existe una tabla independiente; el cadete está en `Partida` |

### Qué hacen guardar y continuar

1. **Guardar desde el mapa:** `Form2.GuardarPartida()` construye el estado actual y llama a `RepositorioPartidasSql.Guardar`. El método valida los datos, actualiza o inserta `Partida` y reemplaza las filas de detalle dentro de una transacción. La operación se confirma solo al completar todo.
2. **Guardar desde el menú:** `Form1` conserva el estado de la sesión al regresar del mapa y lo envía al mismo repositorio. Se necesita haber iniciado o cargado una sesión; no hay guardado automático.
3. **Continuar:** `Form1` abre `Form2` con la carga habilitada. `Cargar()` lee primero `Partida` y luego las tablas de detalle. Si el slot no existe, devuelve `null`; si existe, reconstruye `EstadoPartida`.
4. **Eliminar:** `Eliminar()` borra primero las filas de detalle y después `Partida`, en una sola transacción.

### Scripts y comprobaciones

| Archivo | Uso |
|---|---|
| [`01_crear_base.sql`](../database/sql/01_crear_base.sql) | Crea `NexusGame`, tablas, claves y restricciones que falten. No migra automáticamente columnas de tablas antiguas. |
| [`02_prueba_esquema.sql`](../database/sql/02_prueba_esquema.sql) | Comprueba que existen las tablas e inserta registros de prueba dentro de una transacción que termina en `ROLLBACK`; no conserva esos registros. |
| [`03_consultas_verificacion.sql`](../database/sql/03_consultas_verificacion.sql) | Consulta el slot, cuenta filas por tabla, lista núcleos, enemigos, objetos y portales, valida rangos y ejecuta `DBCC CHECKCONSTRAINTS`. |

### Resultado y mejoras pendientes de base de datos

- **Implementado:** un slot de guardado, lectura y escritura de los datos principales y colecciones, eliminación transaccional, claves foráneas, restricciones de rango y consultas de verificación.
- **Pendiente de evidencia:** ejecutar el juego conectado a la instancia elegida; guardar, cerrar, continuar y comprobar que los mismos valores vuelven. El README registra que esta prueba real con LocalDB no se pudo completar en el entorno de desarrollo revisado.
- **Pendiente de diseño:** permitir varios espacios de guardado, si el juego lo necesita; hoy la restricción `SlotId = 1` fuerza una sola partida.
- **Pendiente de mantenimiento:** agregar un mecanismo de migraciones/versionado de esquema; `01_crear_base.sql` crea tablas faltantes, pero no cambia las columnas de una tabla existente.
- **Pendiente de pruebas:** agregar pruebas automatizadas para nombre/valores inválidos, rollback ante error, desconexión SQL y restauración de estado tras reiniciar.
- **Pendiente de operación:** documentar copias de seguridad y recuperación de `NexusGame` antes de una demostración en servidor.
- **Pendiente de seguridad:** la conexión actual es directa desde el cliente. Para usuarios externos, conviene poner una API propia entre el videojuego y SQL Server y guardar secretos solo en el servidor.

## Misión 03 — Infrastructure Request

Esta es una **solicitud preliminar** para un piloto académico pequeño. No es una aprobación de instalación ni una medición de carga; la asignación queda pendiente de autorización del docente y de una prueba en la VM.

| Pregunta | Solicitud preliminar para NEXUS |
|---|---|
| Componentes a instalar | En la VM: motor de base de datos SQL Server y base `NexusGame`. SSMS y `sqlcmd` son opcionales para administración y diagnóstico. El juego Windows Forms se instala en cada PC cliente, no como servicio en la VM. |
| Hipervisor | Proxmox VE; crear una VM aislada para la base, sin instalar el motor de SQL Server directamente en el host Proxmox. |
| Sistema operativo | Windows Server 2025 x64 con interfaz de escritorio para facilitar administración, o Windows Server 2022 x64 si esa es la imagen aprobada disponible. Ambos son compatibles con SQL Server 2025 Express según Microsoft. |
| Software del servidor | SQL Server 2025 Express (Database Engine). SSMS y `sqlcmd` solo si el responsable necesita herramientas de gestión. La app cliente requiere el runtime de escritorio de .NET 11 para Windows, salvo que se distribuya una versión autocontenida. |
| Recursos iniciales de la VM | 2 vCPU, 4 GB RAM y 60 GB de disco virtual. Son valores de partida para una base pequeña y pocos usuarios simultáneos; no son el mínimo oficial de Microsoft ni sustituyen mediciones. Mantener espacio para Windows, registros y copias de seguridad. |
| Motor y versión actuales del repositorio | SQL Server LocalDB usando `(LocalDB)\\MSSQLLocalDB`; el proyecto no fija la versión exacta del motor. Se puede identificar en SSMS con `SELECT @@VERSION;`. `Microsoft.Data.SqlClient` 6.1.3 es el controlador C# referenciado por el proyecto, no la versión del servidor. |
| Motor propuesto para la VM | SQL Server 2025 Express x64 para un piloto pequeño, si el docente aprueba esa versión. La edición Express es gratuita; Microsoft documenta un límite de 50 GB por base relacional y capacidad de hasta cuatro núcleos para esta edición. Si se requiere una versión distinta por imagen institucional, validar su compatibilidad antes de instalar. |
| Conexión de los clientes | PCs de la red del laboratorio se conectan al nombre/IP de la VM y al puerto TCP configurado para la instancia. Configurar `NEXUS_SQL_CONNECTION` en los clientes para reemplazar el valor localdb. Permitir el acceso solo desde la VLAN o subred del aula mediante el firewall. |
| Autenticación y protección | En un dominio administrado, preferir autenticación de Windows con cuentas limitadas. Si la red del laboratorio no tiene dominio, acordar con el administrador un método de credenciales con permisos mínimos; no publicar contraseñas en GitHub ni exponer SQL Server directamente a Internet. Para una versión comercial, interponer una API y mantener las credenciales SQL solo en el servidor. |
| Justificación | NEXUS tiene un slot y cinco tablas pequeñas con lecturas y escrituras puntuales al guardar/cargar. El tamaño del repositorio no justifica una VM grande al inicio. 2 vCPU, 4 GB y 60 GB permiten reservar margen para el sistema y respaldos; comprobar el uso real durante el piloto y ajustar después. |

### Condiciones para implementar la conexión remota

La cadena predeterminada del proyecto usa LocalDB, que es local a la PC. Para un servidor, `NEXUS_SQL_CONNECTION` debe apuntar a la instancia remota, por ejemplo:

```text
Data Source=tcp:<nombre-o-ip-del-servidor>,1433;Initial Catalog=NexusGame;Integrated Security=True;Encrypt=True;TrustServerCertificate=False;Connect Timeout=5
```

Esta variante requiere autenticación integrada que funcione en la red y un certificado SQL confiable. Si el entorno escolar no tiene dominio o certificados configurados, el docente y el administrador deben definir el mecanismo permitido antes de probar; no se debe resolver desactivando controles de seguridad para Internet. La cadena puede cambiar sin recompilar mediante la variable documentada en el README.

Antes de pedir la VM se necesita confirmar: disponibilidad de la imagen Windows Server, edición/versionado de SQL aprobado, nombre DNS o IP fija, subred permitida, puerto de instancia, identidad/autenticación, responsable de copias y ubicación de respaldos.

### Fuentes técnicas para la propuesta

- [Requisitos de hardware y software para SQL Server 2025 en Windows](https://learn.microsoft.com/en-us/sql/sql-server/install/hardware-and-software-requirements-for-installing-sql-server-2025?view=sql-server-ver17): requisitos oficiales de CPU, memoria, almacenamiento y sistemas operativos compatibles.
- [Ediciones y características compatibles de SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025?view=sql-server-ver17): límites de Express, LocalDB y casos de uso de cada edición.
- [Compatibilidad de .NET 11 con Windows](https://learn.microsoft.com/en-us/dotnet/core/install/windows): sistemas Windows admitidos por el SDK/runtime .NET actual.

## Verificación que debe completarse para presentar

1. En la misma instancia que utilizará el juego, ejecutar `database/sql/01_crear_base.sql` y después `database/sql/02_prueba_esquema.sql`.
2. En SSMS ejecutar `SELECT @@VERSION;` y anotar instancia, edición y versión reales.
3. Iniciar NEXUS, registrar el cadete, llegar al mapa, cambiar un valor visible y usar **Guardar partida**.
4. Ejecutar `database/sql/03_consultas_verificacion.sql`; revisar que `Partida` tenga una fila con `SlotId = 1`, y que los conteos e integridad coincidan con el estado del juego.
5. Cerrar NEXUS, elegir **Cargar partida** y confirmar que el nombre, realidad, vida, energía, núcleos y estado del mundo regresan.
6. Si algo falla, guardar el mensaje, corregirlo y repetir desde el paso 3. No reportar guardado/carga como aprobados hasta completar esta prueba.

## Entrega

Este documento cubre únicamente el repositorio NEXUS, como solicitó el estudiante. La actividad del proyecto semestral está fuera de este repositorio y debe documentarse por el equipo en su propio `ENGINEERING_REVIEW.md`. Después de publicar este archivo, copiar el enlace directo de GitHub y registrarlo individualmente en Moodle.

