# Elicitación de Requisitos — Software de Bitácoras

## Introducción

Documento de elicitación de requisitos para una aplicación de gestión de proyectos personales, orientada a un único usuario (sin registro/autenticación de usuarios). El sistema permite crear proyectos y gestionarlos mediante dos modalidades: **bitácora** o **modelo Kanban**. Las bitácoras deben poder exportarse a formato **LaTeX**.

## Objetivo general

Diseñar un sistema que permita al usuario crear y administrar proyectos, registrando su avance mediante bitácoras de actividad o tableros Kanban, con capacidad de exportación de bitácoras a LaTeX para su uso académico/formal (ej. informes de práctica, trabajo de título).

## Alcance

- Aplicación de un solo usuario (single-user), sin roles ni autenticación.
- Gestión de múltiples proyectos.
- Cada proyecto soporta ambos modos de gestión (bitácora y Kanban); el usuario selecciona en cuál opera desde la UI.
- Exportación de bitácoras a fragmento de código LaTeX (no documento completo).
- Exportación/backup de proyectos.
- App de escritorio con Tauri, funcionamiento 100% offline, backend local.
- Fuera de alcance: colaboración multiusuario, sincronización en la nube, notificaciones, integraciones externas, historial de movimientos Kanban.

## Actores del sistema

| Actor | Descripción |
|---|---|
| Usuario | Persona única que crea, gestiona y exporta sus proyectos. No requiere login. |

## Modelado de datos

### Proyecto

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID/int | Interno |
| título | texto | Obligatorio |
| descripción | texto | Obligatorio |
| fecha_inicio | fecha | Obligatorio |
| fecha_término | fecha | Obligatorio |
| estado_progreso | enum/texto | Ej. no iniciado, en curso, finalizado |
 
Un proyecto no elige un modo único de forma excluyente: contiene datos de bitácora y de Kanban simultáneamente. El modo es una preferencia de vista/operación en la UI, no una restricción de datos.

### Entrada de bitácora

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID/int | Interno |
| proyecto_id | FK | Relación con proyecto |
| fecha | fecha | Obligatorio |
| descripción_actividad | texto | Obligatorio |
| horas_dedicadas | numérico | Obligatorio |
| observaciones | texto | Opcional |
| clasificación_id | FK | Opcional, referencia a clasificación personalizada |
 
- Edición y eliminación de entradas: permitidas, pero deben poder **habilitarse/deshabilitarse desde la configuración del sistema** (ej. modo "bitácora bloqueada" para evitar alterar el registro histórico).

### Clasificación personalizada

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID/int | Interno |
| proyecto_id | FK | Las clasificaciones son específicas por proyecto |
| nombre | texto | Ej. "Reunión", "Desarrollo", "Investigación" |
| color (opcional) | texto | Para diferenciación visual en UI |
 
Se gestionan desde un apartado independiente de la aplicación, en el contexto del proyecto seleccionado.

### Modelo Kanban

| Campo | Tipo | Notas |
|---|---|---|
| id | UUID/int | Interno |
| proyecto_id | FK | Relación con proyecto |
| columna | enum fijo | "Por hacer" / "En proceso" / "Completado" |
| título | texto | Obligatorio |
| descripción | texto | Opcional |
| prioridad | enum | Ej. baja/media/alta |
 
No se requiere historial de movimientos entre columnas.

### Exportación a Latex

- El resultado es un **fragmento de código LaTeX** (no un documento `.tex` completo ni PDF compilado), listo para **copiar al portapapeles**.
- Se exporta el **proyecto completo** (todas las entradas de bitácora del proyecto).
- El usuario puede **seleccionar el formato de salida**:
  - Tabla cronológica (una fila por entrada: fecha, actividad, horas, observaciones).
  - Secciones por fecha (un bloque/sección por cada fecha con sus entradas).
- Kanban no se exporta a LaTeX (solo bitácora).

### Persistencia

- Base de datos local **SQLite**.
- La aplicación cuenta con un **backend local** que se levanta automáticamente al iniciar la app (no requiere configuración manual del usuario).
- Frontend construido con **Tauri** (app de escritorio nativa, empaquetando frontend web + backend local).
- Funcionamiento **100% offline**.
- Se requiere función de **exportación e importación de proyectos** como mecanismo de backup/restauración, en formato **JSON estructurado 1:1 con el esquema de la base de datos** (un objeto por proyecto, con arreglos anidados para entradas de bitácora, tarjetas Kanban y clasificaciones). Un archivo exportado debe poder **reimportarse sin transformación manual** y restaurar el proyecto tal como estaba.

## Requisitos funcionales

| ID | Requisito |
|---|---|
| RF-01 | El sistema debe permitir crear un nuevo proyecto con título, descripción, fecha de inicio, fecha de término y estado de progreso. |
| RF-02 | El sistema debe permitir editar y eliminar un proyecto existente. |
| RF-03 | El usuario debe poder seleccionar, desde la UI, si opera un proyecto en modo bitácora o modo Kanban. |
| RF-04 | El sistema debe permitir crear, editar y eliminar entradas de bitácora (fecha, descripción de actividad, horas dedicadas, observaciones opcionales). |
| RF-05 | La edición y eliminación de entradas de bitácora debe poder activarse/desactivarse desde la configuración del sistema. |
| RF-06 | El sistema debe permitir crear, editar y asignar clasificaciones personalizadas a entradas de bitácora, específicas por proyecto. |
| RF-07 | Las clasificaciones deben gestionarse desde un apartado independiente de la aplicación. |
| RF-08 | El sistema debe permitir crear, editar y eliminar tarjetas Kanban con título, descripción y prioridad. |
| RF-09 | Las tarjetas Kanban deben poder moverse entre las columnas fijas: Por hacer, En proceso, Completado. |
| RF-10 | El sistema debe permitir exportar la bitácora completa de un proyecto como fragmento de código LaTeX. |
| RF-11 | El usuario debe poder elegir el formato de exportación LaTeX: tabla cronológica o secciones por fecha. |
| RF-12 | El fragmento LaTeX generado debe poder copiarse al portapapeles con un solo clic. |
| RF-13 | El sistema debe permitir exportar un proyecto (con sus entradas de bitácora, tarjetas Kanban y clasificaciones) como archivo **JSON** estructurado 1:1 con el esquema de la base de datos. |
| RF-14 | El sistema debe permitir importar un archivo JSON exportado y restaurar el proyecto directamente en la base de datos, sin pasos de transformación manual. |

## Requisitos no funcionales

| ID | Requisito |
|---|---|
| RNF-01 | El sistema no debe requerir registro ni autenticación de usuario. |
| RNF-02 | La aplicación debe funcionar completamente offline. |
| RNF-03 | El backend local debe iniciarse automáticamente al abrir la aplicación, sin intervención del usuario. |
| RNF-04 | Los datos deben persistir localmente en SQLite entre sesiones. |
| RNF-05 | El fragmento LaTeX generado debe tener sintaxis válida y compilable dentro de un documento mayor. |
| RNF-06 | La aplicación debe distribuirse como app de escritorio empaquetada con Tauri. |
| RNF-07 | La interfaz debe permitir alternar entre modo bitácora y modo Kanban de forma clara y sin pérdida de datos del otro modo. |

## Supuestos y restricciones

- Aplicación de uso estrictamente personal (un único usuario, sin multiusuario, sin sincronización en la nube).
- Un mismo proyecto conserva datos de bitácora y de Kanban en simultáneo; el modo elegido en la UI solo determina la vista/interacción activa.
- El fragmento LaTeX exportado no incluye preámbulo de documento (`\documentclass`, paquetes, etc.); se asume que el usuario lo integra en un documento LaTeX existente.

## Glosario

- **Bitácora:** registro cronológico de entradas de actividad asociadas a un proyecto.
- **Kanban:** modelo de gestión visual basado en columnas fijas (Por hacer, En proceso, Completado) y tarjetas.
- **Clasificación:** etiqueta personalizada, definida por proyecto, para categorizar entradas de bitácora.
- **Fragmento LaTeX:** bloque de código LaTeX (tabla o secciones) sin preámbulo de documento, pensado para copiar y pegar.