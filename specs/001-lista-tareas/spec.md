# Feature Specification: Lista de tareas local

**Feature Branch**: `001-fix-invoice-export`  
**Created**: 2026-04-29  
**Status**: Draft  
**Input**: User description: "Construye una app de lista de tareas para un solo usuario. El usuario puede crear tareas con titulo y descripcion opcional. Puede marcar tareas como completadas y eliminarlas. Las tareas se muestran en una lista dividida en dos secciones: pendientes y completadas. La interfaz debe ser simple, rapida y funcionar completamente en el navegador con persistencia en base de datos local."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Crear y ver tareas (Priority: P1)

Como usuario unico, quiero crear tareas con titulo y descripcion opcional, y verlas en una lista dividida en pendientes y completadas.

**Why this priority**: Es el flujo central para capturar y organizar tareas.

**Independent Test**: Se puede probar creando tareas nuevas y verificando que aparezcan en Pendientes con su titulo y descripcion.

**Acceptance Scenarios**:

1. **Given** la lista esta vacia, **When** creo una tarea con titulo, **Then** la tarea aparece en la seccion Pendientes.
2. **Given** una tarea nueva con descripcion, **When** guardo la tarea, **Then** se muestra el titulo y la descripcion en Pendientes.

---

### User Story 2 - Completar tareas (Priority: P2)

Como usuario, quiero marcar tareas como completadas para separar lo pendiente de lo terminado.

**Why this priority**: Permite seguimiento de progreso y reduce la carga visual de pendientes.

**Independent Test**: Se puede probar marcando una tarea pendiente como completada y verificando que se mueva de seccion.

**Acceptance Scenarios**:

1. **Given** una tarea en Pendientes, **When** la marco como completada, **Then** se mueve a la seccion Completadas.

---

### User Story 3 - Eliminar tareas (Priority: P3)

Como usuario, quiero eliminar tareas que ya no necesito para mantener la lista limpia.

**Why this priority**: Evita acumulacion de tareas obsoletas y mejora la usabilidad.

**Independent Test**: Se puede probar eliminando una tarea y verificando que desaparezca de la lista.

**Acceptance Scenarios**:

1. **Given** una tarea en Pendientes o Completadas, **When** la elimino, **Then** la tarea deja de mostrarse.

---

### Edge Cases

- Que pasa cuando el usuario intenta guardar una tarea sin titulo?
- Como se maneja una descripcion muy larga sin afectar la lista?
- Que ocurre si se intenta eliminar una tarea que ya no existe en la lista?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permitir crear tareas con titulo obligatorio y descripcion opcional.
- **FR-002**: El sistema MUST mostrar las tareas en dos secciones: Pendientes y Completadas.
- **FR-003**: El usuario MUST poder marcar una tarea pendiente como completada.
- **FR-004**: El usuario MUST poder eliminar cualquier tarea visible.
- **FR-005**: El sistema MUST persistir las tareas localmente en el navegador del usuario.
- **FR-006**: El sistema MUST recuperar todas las tareas persistidas al recargar la pagina.
- **FR-007**: El sistema MUST funcionar completamente en el navegador sin dependencias de servidor para las funciones de tareas.
- **FR-008**: El sistema MUST mantener una interfaz simple y de respuesta rapida durante las operaciones basicas.

### Key Entities *(include if feature involves data)*

- **Tarea**: Representa un item de la lista con atributos clave: id, titulo, descripcion opcional, estado (pendiente o completada), fecha de creacion, fecha de completado (si aplica).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Los usuarios pueden crear una tarea y verla en la lista en menos de 1 segundo en condiciones normales.
- **SC-002**: Al menos el 95% de los usuarios completan el flujo crear-marcar-eliminar sin ayuda en pruebas guiadas.
- **SC-003**: El 100% de las tareas persistidas se recuperan correctamente despues de recargar la pagina.
- **SC-004**: El tiempo promedio para marcar una tarea como completada es menor a 2 segundos desde la accion del usuario.

## Assumptions

- El alcance es para un solo usuario en un solo dispositivo, sin sincronizacion entre dispositivos.
- No se requieren categorias, etiquetas, recordatorios ni fechas de vencimiento en esta version.
- Se asume que el usuario utiliza un navegador moderno con almacenamiento local disponible.
- No se incluye autenticacion ni gestion de cuentas de usuario.
