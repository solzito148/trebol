# Sistema Integral de Gestión de Agencias de Lotería

Especificación maestra original del producto. Las decisiones posteriores están en el [diseño del MVP](superpowers/specs/2026-12-23-erp-agencias-loteria-design.md).

## 1. Objetivo

Diseñar y desarrollar una aplicación web ERP para administrar integralmente una red de agencias de lotería, denominadas sucursales, bajo un modelo de administración centralizada y operación descentralizada.

El sistema deberá permitir gestionar, controlar, supervisar y consolidar las operaciones comerciales, administrativas, financieras y de recursos humanos de múltiples sucursales desde una plataforma única.

Debe ser modular, escalable, parametrizable, seguro y auditable.

## 2. Modelo organizacional

Contemplar la siguiente estructura jerárquica:

- Empresa o casa central.
- Regiones o zonas.
- Sucursales.
- Terminales.
- Empleados.
- Usuarios y roles.

Cada sucursal deberá funcionar como una unidad operativa y un centro de responsabilidad económica, permitiendo obtener resultados individuales y consolidados.

## 3. Módulos funcionales

### 3.1. Administración Centralizada de Sucursales

Desarrollar un módulo central desde el cual se pueda:

- Crear, modificar, activar e inactivar sucursales.
- Administrar datos identificatorios, comerciales, fiscales y de contacto.
- Definir regiones, zonas y agrupaciones.
- Asignar responsables y supervisores.
- Configurar horarios de funcionamiento.
- Administrar terminales y equipamiento.
- Asignar empleados a sucursales.
- Administrar licencias, habilitaciones y vencimientos.
- Configurar políticas operativas.
- Definir límites de caja y niveles de autorización.
- Administrar los juegos y operadores habilitados.
- Consultar el estado operativo de cada sucursal.
- Realizar configuraciones individuales o masivas.
- Visualizar indicadores individuales y consolidados.
- Mantener un historial auditable de modificaciones.

### 3.2. Recursos Humanos

- Maestro centralizado de empleados.
- Datos personales y laborales.
- Asignación de empleados a una o múltiples sucursales.
- Definición de sucursal principal y secundarias.
- Asignaciones permanentes y temporales.
- Administración de roles y funciones.
- Gestión de horarios y turnos.
- Registro de asistencia y ausencias.
- Gestión de vacaciones y licencias.
- Historial de traslados y asignaciones.
- Distribución de costos laborales entre sucursales.
- Integración con sistemas externos de liquidación de haberes.

La relación entre empleados y sucursales deberá ser de muchos a muchos, con vigencia temporal.

### 3.3. Gestión de Juegos y Operadores

- Maestro de organismos y operadores de lotería.
- Catálogo de juegos.
- Configuración de juegos habilitados por sucursal.
- Administración de condiciones comerciales.
- Configuración de comisiones.
- Historial de condiciones comerciales con vigencia.
- Identificación de terminales asociadas a cada operador.

### 3.4. Gestión de Ventas

- Registro e importación de operaciones realizadas en sistemas autorizados de lotería.
- Identificación por sucursal, juego, operador, terminal, empleado y turno.
- Importaciones manuales y automatizadas.
- Validación de registros duplicados.
- Consulta de ventas históricas.
- Consolidación diaria, mensual y anual.
- Distinción entre volumen de apuestas, comisiones e ingresos propios de la empresa.

### 3.5. Gestión de Premios

- Registro de premios pagados.
- Control de premios pendientes de liquidación.
- Identificación de sucursal, empleado, juego y operador.
- Circuitos de autorización.
- Conciliación con los organismos correspondientes.
- Registro de diferencias y excepciones.
- Historial de operaciones.

### 3.6. Gestión de Cajas

- Apertura y cierre de cajas.
- Asignación de cajas por sucursal, empleado y turno.
- Registro de saldo inicial.
- Registro de ingresos y egresos.
- Registro de gastos menores.
- Registro de premios pagados.
- Arqueos de caja.
- Cálculo de diferencias.
- Autorización de ajustes.
- Control de límites de efectivo.
- Historial de movimientos.
- Monitoreo centralizado de cajas abiertas y cerradas.

### 3.7. Conciliaciones, Liquidaciones y Rendiciones

- Conciliación entre ventas, premios, cajas y registros de operadores.
- Determinación de diferencias.
- Liquidación de comisiones.
- Rendiciones por sucursal y operador.
- Control de saldos pendientes.
- Gestión de excepciones.
- Circuitos de aprobación.
- Registro de evidencias.
- Seguimiento centralizado de rendiciones pendientes.

### 3.8. Tesorería

- Administración de cuentas bancarias.
- Posición diaria de efectivo.
- Depósitos y transferencias.
- Movimientos de fondos entre sucursales y casa central.
- Solicitudes de fondos.
- Conciliaciones bancarias.
- Control de disponibilidad financiera.
- Flujo de fondos proyectado y real.

### 3.9. Contabilidad

- Plan de cuentas.
- Registración contable.
- Cuentas a pagar y cobrar.
- Centros de costo.
- Imputaciones por sucursal.
- Devengamientos.
- Períodos contables.
- Balances y estados de resultados.
- Integración automática con los módulos operativos.
- Exportación e integración con sistemas contables externos.

### 3.10. Compras y Gastos

- Maestro de proveedores.
- Solicitudes y órdenes de compra.
- Registro de facturas.
- Gastos recurrentes.
- Alquileres y servicios.
- Imputación de gastos por sucursal.
- Distribución de gastos centrales.
- Circuitos de aprobación.
- Seguimiento presupuestario.

### 3.11. Activos y Mantenimiento

- Inventario de activos.
- Asignación de activos a sucursales.
- Administración de terminales y equipos.
- Traslados de activos.
- Mantenimiento preventivo y correctivo.
- Registro de incidentes.
- Historial de intervenciones.
- Control de garantías y vencimientos.

### 3.12. Control de Gestión

- Presupuesto por sucursal.
- Comparación real versus presupuesto.
- Rentabilidad individual y consolidada.
- Evolución de ingresos, comisiones y gastos.
- Costos directos e indirectos.
- Distribución de costos de casa central.
- Punto de equilibrio.
- Comparaciones entre sucursales.
- Análisis de productividad.

### 3.13. Gestión Documental y Cumplimiento

- Repositorio documental.
- Documentación de empleados.
- Contratos comerciales.
- Habilitaciones y licencias.
- Alertas de vencimiento.
- Documentación de proveedores.
- Evidencias de controles y auditorías.
- Control de versiones y permisos de acceso.

## 4. Seguridad y perfiles de usuario

Implementar un modelo de seguridad basado en roles y alcance organizacional.

Contemplar inicialmente los siguientes perfiles:

- Administrador general.
- Gerente general.
- Responsable de administración y finanzas.
- Responsable de Recursos Humanos.
- Supervisor regional.
- Encargado de sucursal.
- Cajero.
- Responsable de tesorería.
- Contador.
- Auditor.

Permitir la configuración granular de permisos para visualizar, crear, modificar, aprobar, ejecutar, anular y exportar información.

Un usuario podrá tener distintos roles en diferentes sucursales.

Implementar segregación de funciones, restricciones de acceso por sucursal y trazabilidad de operaciones.

## 5. Dashboard ejecutivo

Desarrollar un tablero principal para casa central que permita visualizar:

- Sucursales activas.
- Ventas totales.
- Ingresos por comisiones.
- Premios pagados.
- Rentabilidad por sucursal.
- Disponibilidad de efectivo.
- Cajas abiertas y cerradas.
- Diferencias de caja.
- Rendiciones pendientes.
- Gastos operativos.
- Cumplimiento presupuestario.
- Empleados activos.
- Alertas operativas.
- Vencimientos de habilitaciones.
- Evolución histórica de los principales indicadores.

Incorporar filtros globales por período, región, sucursal, juego y operador.

Permitir navegar desde los indicadores consolidados hasta las operaciones individuales que los componen.

## 6. Componentes transversales

Todos los módulos deberán compartir:

- Datos maestros centralizados.
- Motor de flujos de aprobación.
- Gestión de usuarios y permisos.
- Sistema de notificaciones.
- Registro de auditoría.
- Gestión documental.
- Búsqueda global.
- Parametrización centralizada.
- Importación y exportación de datos.
- APIs de integración.
- Gestión de errores y excepciones.

## 7. Diseño de interfaz

Desarrollar una interfaz moderna, profesional y orientada a la gestión empresarial.

Características:

- Menú lateral desplegable organizado por módulos.
- Dashboard ejecutivo como pantalla inicial.
- Selector global de sucursal.
- Vista consolidada de casa central.
- Tablas con filtros, búsqueda, ordenamiento y paginación.
- Formularios de alta y modificación.
- Acciones masivas.
- Indicadores gráficos interactivos.
- Notificaciones y alertas.
- Navegación entre registros relacionados.
- Diseño responsive para computadoras, tablets y teléfonos.
- Interfaz completamente en español.

Utilizar un diseño visual original, consistente y profesional, priorizando la claridad, la usabilidad y la eficiencia operativa.

## 8. Arquitectura técnica

Implementar una arquitectura modular con separación de frontend, backend, base de datos y servicios de integración.

Requisitos:

- Base de datos relacional.
- Autenticación segura.
- Autorización validada en el backend.
- Integridad referencial.
- APIs versionadas.
- Validaciones de datos.
- Manejo de concurrencia.
- Control de duplicados.
- Integridad de transacciones financieras.
- Registro de auditoría.
- Copias de seguridad.
- Pruebas automatizadas.
- Documentación técnica y funcional.

Los módulos deben compartir servicios y datos maestros, evitando duplicación de información y lógica de negocio.

No asumir la disponibilidad de APIs externas. Cuando no se cuente con documentación técnica de un proveedor, utilizar adaptadores e interfaces de prueba claramente identificados.

## 9. Estrategia de implementación

### Fase 1: MVP

- Administración centralizada de sucursales.
- Datos maestros.
- Usuarios, roles y permisos.
- Gestión de empleados y asignaciones.
- Gestión de juegos y operadores.
- Ventas.
- Premios.
- Cajas y arqueos.
- Conciliaciones y rendiciones.
- Tesorería básica.
- Gastos por sucursal.
- Dashboard centralizado.
- Auditoría.

### Fase 2: Gestión integral

- Contabilidad completa.
- Compras y proveedores.
- Recursos Humanos ampliado.
- Activos y mantenimiento.
- Presupuesto y control de gestión.
- Gestión documental y cumplimiento.

### Fase 3: Inteligencia y automatización

- Automatización de conciliaciones.
- Detección de anomalías.
- Alertas inteligentes.
- Proyecciones financieras.
- Analítica predictiva.
- Asistentes de inteligencia artificial para consultas de gestión.

## 10. Instrucciones para el desarrollo

Antes de comenzar a programar:

1. Elaborar el diseño funcional.
2. Definir la arquitectura técnica.
3. Diseñar el modelo de datos y el diagrama entidad-relación.
4. Definir las reglas de negocio.
5. Documentar los principales flujos operativos.
6. Elaborar la matriz de roles y permisos.
7. Diseñar el mapa de navegación.
8. Definir las historias de usuario y criterios de aceptación.
9. Identificar dependencias entre módulos.
10. Presentar el plan de implementación del MVP.

Una vez aprobado el diseño, desarrollar la solución incrementalmente.

No construir únicamente un prototipo visual. Implementar funcionalidades reales, persistencia de datos, operaciones CRUD, validaciones, circuitos de aprobación, seguridad y reglas de negocio.

Utilizar datos ficticios para las demostraciones.

No inventar requisitos regulatorios, integraciones ni reglas contables. Identificar y documentar toda definición pendiente de validación.

El sistema tendrá como principio rector la administración centralizada, la autonomía operativa controlada de las sucursales y la visión consolidada del negocio.

## Orden de construcción recomendado

| Orden | Componente | Prioridad |
|---|---|---|
| 1 | Arquitectura y modelo de datos | Crítica |
| 2 | Administración centralizada de sucursales | Crítica |
| 3 | Empleados, asignaciones y seguridad | Crítica |
| 4 | Operación diaria de las agencias | Alta |
| 5 | Gestión financiera y conciliaciones | Alta |
| 6 | Reporting y control de gestión | Alta |
| 7 | Módulos administrativos complementarios | Media |
| 8 | Inteligencia artificial y automatización | Evolutiva |

La tecnología de desarrollo, la normativa jurisdiccional y las integraciones con los operadores de lotería quedan abiertas, porque dependen del entorno real de implementación.
