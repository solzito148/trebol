# ERP para redes de agencias de lotería: diseño del MVP

Fecha: 23/12/2026 · Estado: **para aprobación**

Cómo leerlo: **[Supuesto]** es algo que decidí por vos y podés corregir. **[Validar]** es algo que solo pueden confirmar vos, tu contador o el operador. Todos los importes y porcentajes son ficticios.

## 1. Qué se construye y para qué

Una aplicación web, en español, para administrar una red de sucursales. Casa central configura, controla y ve el consolidado; cada sucursal opera su día con autonomía limitada.

**Objetivo principal [Supuesto]:** que casa central sepa cada día, sin planillas, cuánto debería haber en cada sucursal, cuánto hay y cuánto se le debe a cada operador.

**Incluye el MVP:** sucursales y datos maestros, empleados y asignaciones, usuarios y permisos, juegos y operadores, ventas, premios, cajas, conciliación, rendiciones, tesorería básica, gastos, dashboard y auditoría.

**No incluye (Fase 2 y 3):** contabilidad formal, compras y proveedores, asistencia, vacaciones y sueldos, activos y mantenimiento, presupuesto, gestión documental completa, predicciones y asistentes de IA.

**Sería un fracaso, aunque funcione, si:**
- no se puede saber quién hizo un movimiento de dinero;
- cerrar la caja lleva más tiempo que hoy;
- un total del dashboard no se puede explicar con sus movimientos;
- alguna función solo se puede usar desde una PC.

## 2. Arquitectura

### Alternativas consideradas

| Opción | A favor | En contra |
|---|---|---|
| **Aplicación modular única (elegida)** | Una operación de dinero se guarda entera o no se guarda. Simple de instalar y mantener. | Exige disciplina para respetar los límites entre módulos. |
| Microservicios | Cada parte escala por separado. | Más costo y más puntos de falla, sin beneficio a esta escala. |
| Plataforma low-code | Primeras pantallas muy rápidas. | Difícil garantizar permisos finos, concurrencia e integridad del dinero. |

### Componentes

- **Pantallas:** aplicación web en React y TypeScript. Se usa desde el navegador en celular, iPad o PC, sin instalar nada; se puede agregar un ícono a la pantalla de inicio.
- **Servidor:** NestJS y TypeScript, con API versionada (`/api/v1`). Todos los permisos se validan acá; ocultar un botón nunca es el control.
- **Base de datos:** PostgreSQL.
- **Integraciones:** un adaptador por operador, con una interfaz común. El MVP trae carga manual, archivo CSV y un simulador rotulado "SIMULADO".
- **Archivos adjuntos:** almacenamiento separado de la base, con acceso según permisos.

### Reglas técnicas

- Importes en decimal exacto, nunca en punto flotante. Moneda y zona horaria configurables; una sola moneda en el MVP **[Supuesto]**.
- Cada operación de dinero lleva una clave única: reintentar no la duplica.
- Si dos personas editan el mismo registro, la segunda recibe un aviso y no pisa el cambio.
- Una empresa por instalación **[Supuesto]**.
- Requiere conexión; no hay modo sin internet **[Supuesto]**.
- Copia de seguridad diaria y prueba de restauración antes de salir a producción.

## 3. Modelo de datos

### Organización, personas y acceso

```mermaid
erDiagram
  REGION ||--o{ SUCURSAL : agrupa
  SUCURSAL ||--o{ TERMINAL : tiene
  OPERADOR ||--o{ TERMINAL : provee
  OPERADOR ||--o{ JUEGO : ofrece
  SUCURSAL ||--o{ SUCURSAL_JUEGO : habilita
  JUEGO ||--o{ SUCURSAL_JUEGO : habilitado
  JUEGO ||--o{ CONDICION_COMERCIAL : tiene
  SUCURSAL ||--o{ LICENCIA : posee
  EMPLEADO ||--o{ ASIGNACION_EMPLEADO : cumple
  SUCURSAL ||--o{ ASIGNACION_EMPLEADO : recibe
  EMPLEADO |o--o| USUARIO : accede
  USUARIO ||--o{ ASIGNACION_ROL : tiene
  ROL ||--o{ ASIGNACION_ROL : otorga
  ROL ||--o{ ROL_PERMISO : incluye
  PERMISO ||--o{ ROL_PERMISO : integra
  ASIGNACION_EMPLEADO |o--o{ ASIGNACION_ROL : origina
```

### Operación y dinero

```mermaid
erDiagram
  SUCURSAL ||--o{ CAJA : tiene
  CAJA ||--o{ SESION_CAJA : abre
  USUARIO ||--o{ SESION_CAJA : opera
  SESION_CAJA ||--o{ VENTA_TOTAL : declara
  SESION_CAJA ||--o{ PREMIO : paga
  SESION_CAJA ||--o{ GASTO : registra
  SESION_CAJA ||--o{ ARQUEO : cuenta
  LOTE_IMPORTACION ||--o{ VENTA_INFORMADA : contiene
  LOTE_IMPORTACION ||--o{ PREMIO_INFORMADO : contiene
  OPERADOR ||--o{ LOTE_IMPORTACION : informa
  CONCILIACION ||--o{ DIFERENCIA : detecta
  OPERADOR ||--o{ RENDICION : recibe
  RENDICION ||--o{ PAGO_RENDICION : cancela
  CUENTA_BANCARIA ||--o{ MOVIMIENTO_FONDOS : registra
  ASIENTO ||--|{ LINEA_ASIENTO : compone
  CUENTA_OPERATIVA ||--o{ LINEA_ASIENTO : imputa
```

### Datos clave

| Entidad | Datos principales | Restricción |
|---|---|---|
| Sucursal | código, nombre, región, datos fiscales, horarios, estado | Se inactiva, no se borra |
| Condición comercial | juego, sucursal (opcional), porcentaje, desde, hasta | Sin períodos superpuestos; la de sucursal gana a la general |
| Asignación de empleado | empleado, sucursal, función, principal, desde, hasta | Una sola principal vigente por empleado |
| Asignación de rol | usuario, rol, alcance (empresa, región o sucursal), desde, hasta, estado | Solo vale si está activa y dentro de fechas |
| Sesión de caja | caja, usuario, turno, fecha operativa, saldo inicial, estado | Una sola abierta por caja |
| Venta total | sesión, terminal, juego, importe | Única por sesión, terminal y juego |
| Lote de importación | operador, archivo, huella, origen, estado | El mismo archivo no se procesa dos veces |
| Premio | sesión, operador, juego, comprobante, importe, estado | Comprobante único por operador |
| Asiento | fecha, origen, asiento que anula (opcional) | Debe y haber iguales; no se edita ni se borra |

También existen: turno, función, política, solicitud de aprobación, notificación, adjunto, equipo registrado y registro de auditoría.

## 4. Reglas de negocio

### Registro de dinero

Cada operación genera un asiento interno balanceado. No reemplaza la contabilidad formal; es la fuente única de saldos y la base para la Fase 2.

Ejemplo de un turno, con comisión ficticia del 8%:

| Hecho | Debe | Haber | Importe |
|---|---|---|---:|
| Ventas | Caja | Operador a pagar | 820.000 |
| Comisión | Operador a pagar | Ingresos por comisiones | 65.600 |
| Premios pagados | Operador a pagar | Caja | 210.000 |
| Gastos menores | Gastos | Caja | 12.000 |
| Faltante autorizado | Diferencias de caja | Caja | 2.500 |

Resultado: con saldo inicial de 50.000, quedan **645.500** en caja y se le deben **544.400** al operador.

1. Los movimientos no se editan ni se borran. Se anulan con uno inverso, con motivo.
2. Si el día ya cerró, la corrección se registra con fecha actual y referencia al original.
3. La comisión usa la condición vigente en la fecha de la venta. Se registra al cerrar la caja. **[Validar]** cuándo se devenga según tu contador.
4. **Ventas no es ingreso.** El volumen apostado y las comisiones se muestran siempre por separado.
5. El premio pagado se descuenta de lo que se debe al operador. **[Validar]** con cada operador.

### Caja

6. No se opera sin caja abierta. Cada caja tiene un responsable por sesión.
7. Una terminal pertenece a una sola sesión a la vez. Al cambiar de cajero se cargan los totales de ese tramo.
8. Al cerrar: `saldo inicial + ventas + otros ingresos − cobros electrónicos − premios − gastos − retiros = efectivo esperado`.
9. Los cobros electrónicos (transferencia, QR, tarjeta) se informan por total y quedan como importe a cobrar. No los mencionaste; los agregué porque, si existen, toda caja daría faltante.
10. El cajero carga lo contado **antes** de ver lo esperado.
11. Toda diferencia queda registrada. Si supera la tolerancia, la caja queda "pendiente de autorización".
12. Si se supera el límite de efectivo, el sistema avisa y pide un retiro. No bloquea la venta.

### Ventas, conciliación y rendición

13. Hay dos versiones: lo **declarado** por la sucursal y lo **informado** por el operador. Solo lo declarado mueve saldos.
14. La conciliación compara ambas por terminal, juego y fecha. Una diferencia aceptada genera un ajuste aprobado. Si el operador informa en otro nivel, se compara al nivel más detallado que tengan en común.
15. Una importación se valida entera antes de aplicarse y muestra los errores por fila.
16. La rendición agrupa ventas, comisiones, premios y ajustes de un período. Pasa por: borrador, aprobada, pagada parcial, pagada.
17. Un hecho pertenece a una sola rendición. No se aprueba con diferencias abiertas, salvo excepción autorizada y con motivo.

### Fondos

18. Un envío de sucursal a casa central o al banco queda "en tránsito" hasta que quien recibe confirma el importe.
19. Los límites y tolerancias se configuran a nivel empresa y pueden ajustarse por región o sucursal. Gana el más específico.

### Aprobaciones

20. Nadie aprueba lo que cargó. Si el encargado operó como cajero, aprueba el supervisor.
21. Cada tipo de solicitud tiene tramos por importe: encargado, supervisor, casa central. Los importes son configurables. **[Validar]**
22. Mientras está pendiente, la operación no afecta saldos. La excepción es el conteo de caja, que se registra siempre.

## 5. Usuarios, roles y permisos

- **Empleado, usuario y asignación son cosas distintas.** Un empleado puede no tener acceso; un usuario externo puede no ser empleado.
- La asignación a una sucursal propone el rol. Al vencer, se corta ese acceso.
- La desvinculación bloquea el usuario y cierra sus sesiones; el historial queda.
- Los permisos se evalúan juntos por rol **y** alcance: ser encargado en Norte no agrega nada en Centro.
- Nadie se asigna roles. Administrador, tesorería y finanzas requieren una segunda persona. Hasta que exista un segundo administrador, el primero puede asignarlos a otros, con registro destacado en auditoría.
- El primer administrador se crea al instalar.

### Ingreso

**Se entra por Internet, desde cualquier lugar**, con una dirección web única para toda la red. Por estar expuesto a Internet:

- Todo viaja cifrado (HTTPS) y los intentos repetidos de ingreso se frenan.
- Cada persona ve sus sesiones abiertas y puede cerrarlas; un administrador puede cerrar las de un celular perdido.
- Un ingreso desde un equipo nuevo genera un aviso.
- Cada operación de dinero registra persona, equipo y hora.
- **[Supuesto]** Las cajas se pueden operar desde cualquier equipo. Por sucursal, se puede limitar a equipos registrados.

**[Supuesto] El equipo del mostrador puede ser compartido.** Es el caso más exigente y también sirve si cada uno usa el suyo.

- Cada persona entra con usuario y clave al comenzar el día.
- En un equipo registrado, puede volver a entrar con PIN de 6 dígitos durante esa jornada.
- Bloqueo tras 5 minutos sin uso y tras 5 PIN incorrectos; ahí pide la clave.
- Aprobar una operación pide de nuevo la clave o el PIN.
- Casa central usa segundo factor con aplicación de códigos.
- La invitación genera un enlace de un solo uso, que vence en 48 horas.

### Matriz inicial

V ver · C cargar o modificar · A aprobar · X ejecutar o cerrar · N anular · E exportar

| Perfil | Alcance | Sucursales | Personal | Usuarios | Operadores y juegos | Ventas y premios | Cajas | Conciliación y rendición | Tesorería | Gastos | Auditoría |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Administrador general | Empresa | VCE | V | VCAE | VC | V | V | V | V | V | VE |
| Gerente general | Empresa | VE | V | V | V | VAE | VAE | VAE | VAE | VAE | V |
| Administración y finanzas | Empresa | V | V | – | VC | VNE | VAE | VCAXE | VAE | VCAE | V |
| Recursos Humanos | Empresa | V | VCE | V | – | – | – | – | – | – | – |
| Supervisor regional | Región | V | V | – | V | VAE | VANE | V | V | VAE | – |
| Encargado | Sucursal | V | V | – | V | VCAN | VCAXN | V | VC | VCA | – |
| Cajero | Propia caja | – | – | – | V | VC | VCX | – | – | VC | – |
| Tesorería | Empresa | V | – | – | – | V | V | V | VCXE | V | – |
| Contador | Empresa | V | – | – | V | VE | VE | VE | VE | VE | – |
| Auditor | Empresa | VE | VE | VE | VE | VE | VE | VE | VE | VE | VE |

- El administrador configura, pero no carga ni aprueba dinero.
- El encargado ve los datos laborales de su equipo, no los personales sensibles.
- Toda exportación queda registrada.

## 6. Flujos principales

**Alta de empleado:** RR.HH. carga la ficha → lo asigna a una sucursal con función y fechas → el sistema propone el rol → si es sensible, aprueba otra persona → invitación → el empleado crea clave y PIN.

**Día de la sucursal:** abrir caja → cargar o importar ventas → registrar premios y gastos → contar → ver diferencia → autorizar si corresponde → caja cerrada.

**Premio:** cargar comprobante e importe → controlar que no esté pagado → si supera el límite, pedir autorización → pagar → queda pendiente de compensar con el operador.

**Conciliación y rendición:** importar informe del operador → comparar → resolver diferencias → armar rendición → aprobar → pagar → cerrar.

**Envío de fondos:** la sucursal registra el envío → en tránsito → tesorería o banco confirma → si el importe difiere, se abre una diferencia.

## 7. Navegación

```
Inicio            Dashboard (central) · Mi caja (cajero) · Mi sucursal (encargado)
Operación         Cajas · Ventas · Premios · Gastos
Control           Aprobaciones · Conciliación · Rendiciones
Tesorería         Posición · Envíos · Cuentas bancarias
Red               Regiones · Sucursales · Terminales · Licencias
Personas          Empleados · Asignaciones
Juegos            Operadores · Juegos · Condiciones comerciales
Configuración     Usuarios · Roles · Políticas · Auditoría
Barra superior    Selector de sucursal · Búsqueda · Notificaciones · Cambiar usuario
```

El menú y el selector muestran solo lo que la persona puede ver.

### Celular, iPad y PC

**Todas las funciones están disponibles en los tres.** Cambia la disposición, no lo que se puede hacer.

| | Celular | iPad | PC |
|---|---|---|---|
| Menú | Barra inferior con lo más usado y "Más" | Lateral plegable | Lateral fijo |
| Listados | Tarjetas con los datos clave; se tocan para ver el resto | Tabla con columnas principales | Tabla completa |
| Formularios | Una columna, por pasos | Dos columnas | Dos o más columnas |
| Filtros | Panel que se abre desde abajo | Panel lateral | Siempre visibles |
| Dashboard | Un indicador debajo del otro | Dos por fila | Cuatro por fila |

- Se ajusta solo al tamaño y al girar la pantalla, sin desplazamiento horizontal de la página.
- Botones de al menos 44 px y teclado numérico para importes.
- El comprobante de un premio o gasto se puede fotografiar con la cámara.
- Se prueba desde 360 px de ancho, en Safari (iPhone y iPad) y Chrome (Android y PC).

### Dashboard del MVP

| En el MVP | En Fase 2 |
|---|---|
| Sucursales y empleados activos, ventas, comisiones, premios, gastos | Rentabilidad con costos laborales y centrales |
| Resultado operativo: comisiones menos gastos y diferencias | Cumplimiento presupuestario |
| Efectivo disponible, cajas abiertas y cerradas, diferencias | Punto de equilibrio |
| Rendiciones pendientes, vencimientos de licencias, evolución | |

Se filtra por período, región, sucursal, juego y operador. Efectivo y gastos no dependen de un juego: con ese filtro se muestran como "no aplica". Cada número abre los movimientos que lo componen.

## 8. Historias de usuario y criterios de aceptación

### Etapa 1: estructura y seguridad

| # | Historia | Se acepta cuando |
|---|---|---|
| 1.1 | Como administrador, administro regiones, sucursales y terminales | Puedo crear, editar, inactivar y cambiar varias a la vez; no puedo borrar una con historial |
| 1.2 | Como RR.HH., asigno un empleado a varias sucursales con fechas | Hay una sola principal; veo el historial de traslados |
| 1.3 | Como empleado, veo solo lo que me corresponde | Pedir directamente al servidor datos de otra sucursal devuelve un rechazo |
| 1.4 | Como empleado asignado temporalmente, pierdo acceso al vencer | Al día siguiente de la fecha final no puedo consultar esa sucursal |
| 1.5 | Como administrador, cargo comisiones con vigencia | Dos períodos superpuestos se rechazan |
| 1.6 | Como cajero, cambio de usuario con PIN | Funciona solo en equipo registrado; cada acción queda a mi nombre |
| 1.7 | Como auditor, veo quién cambió qué | Aparecen valor anterior, nuevo, persona y fecha; nadie puede modificarlo |
| 1.8 | Como administrador, controlo licencias | Hay avisos a 60, 30 y 7 días del vencimiento |
| 1.9 | Como usuario, trabajo desde celular, iPad o PC | Cada historia de las tres etapas se completa en 360, 820 y 1440 px de ancho |

### Etapa 2: el día de la sucursal

| # | Historia | Se acepta cuando |
|---|---|---|
| 2.1 | Como cajero, abro y cierro mi caja | Dos aperturas simultáneas de la misma caja dejan una sola abierta |
| 2.2 | Como cajero, cargo totales por terminal y juego | Solo aparecen los habilitados; un duplicado se rechaza |
| 2.3 | Como cajero, registro un premio | El mismo comprobante no se paga dos veces, ni a la vez en dos sucursales |
| 2.4 | Como cajero, cuento el efectivo | No veo el esperado hasta confirmar; el ejemplo de la sección 4 da −2.500 |
| 2.5 | Como encargado, autorizo diferencias | No puedo aprobar la mía ni superar mi límite |
| 2.6 | Como encargado, anulo una carga errónea | Quedan el original, el inverso y el motivo |

### Etapa 3: casa central

| # | Historia | Se acepta cuando |
|---|---|---|
| 3.1 | Como finanzas, importo el informe del operador | Repetir el archivo no cambia nada; los errores se ven por fila |
| 3.2 | Como finanzas, concilio | Veo coincidencias, diferencias y faltantes de cada lado |
| 3.3 | Como finanzas, armo una rendición | El ejemplo de la sección 4 da 544.400 |
| 3.4 | Como tesorería, sigo los fondos | Lo enviado y no confirmado aparece en tránsito |
| 3.5 | Como gerente, veo el consolidado | Los totales coinciden con la suma de sus movimientos |

## 9. Dependencias

```mermaid
flowchart LR
  A[Usuarios, permisos y auditoria] --> B[Red, personas y juegos]
  A --> P[Aprobaciones]
  B --> D[Registro de dinero]
  D --> C[Cajas, ventas, premios y gastos]
  P --> C
  C --> E[Conciliacion y rendicion]
  C --> T[Tesoreria]
  T --> E
  E --> H[Dashboard]
  T --> H
```

## 10. Plan del MVP

| Etapa | Contenido | Al terminar podés |
|---|---|---|
| 1. Estructura y seguridad | Ingreso, permisos, red, empleados, juegos, comisiones, políticas, aprobaciones, auditoría | Cargar tu red real y dar acceso al personal |
| 2. Día de la sucursal | Registro de dinero, cajas, ventas, premios, gastos | Probar con una sucursal piloto |
| 3. Casa central | Importación, conciliación, rendiciones, tesorería, dashboard | Controlar toda la red |

Cada etapa se entrega con datos ficticios, pruebas automáticas y una guía de uso. Se prueban especialmente permisos entre sucursales, operaciones simultáneas, duplicados y cuadre de asientos.

## 11. Definiciones pendientes

| Tema | Quién lo define | Mientras tanto | Antes de |
|---|---|---|---|
| Qué informa cada operador, cómo y cuándo | Vos u operador | Totales por terminal, juego y fecha; CSV propio | Etapa 2 |
| Equipo compartido o individual en el mostrador | Vos | Compartido, con PIN | Etapa 1 |
| Operar cajas desde cualquier equipo o solo los registrados | Vos | Desde cualquiera | Etapa 2 |
| Cobros electrónicos | Vos | Total por sesión | Etapa 2 |
| Topes de premios, límites y tolerancias | Vos u operador | Valores ficticios configurables | Etapa 2 |
| Retenciones, impuestos y devengamiento | Contador | No se calculan | Etapa 3 |
| Plazos de rendición | Operador | Período configurable | Etapa 3 |
| Conservación de datos personales | Asesor legal | No se elimina nada | Producción |
| Lugar de alojamiento | Vos | Entorno de pruebas | Producción |

## 12. Qué queda a criterio de quien construye

Librerías puntuales, nombres internos, diseño visual detallado y formato de las guías. No puede cambiar por su cuenta las reglas de la sección 4 ni los permisos de la sección 5.
