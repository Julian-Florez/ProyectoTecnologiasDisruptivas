<!--
Sync Impact Report

- Version change: [CONSTITUTION_VERSION] (placeholder) -> 1.0.0
- Modified principles:
	- [PRINCIPLE_1_NAME] -> "Stack y Dependencias (NO NEGOCIABLE)"
	- [PRINCIPLE_2_NAME] -> "Reglas de Código (NO NEGOCIABLE)"
	- [PRINCIPLE_3_NAME] -> "Pruebas y Cobertura (NO NEGOCIABLE)"
	- [PRINCIPLE_4_NAME] -> "Tipado Estricto y Seguridad"
	- [PRINCIPLE_5_NAME] -> "Simplicidad y Separación de Responsabilidades"
- Added sections: Stack y Herramientas; Flujo de Desarrollo y Gates; Alcance
- Removed sections: none
- Templates requiring updates:
	- .specify/templates/plan-template.md: ⚠ pending
	- .specify/templates/spec-template.md: ⚠ pending
	- .specify/templates/tasks-template.md: ⚠ pending
- Follow-up TODOs:
	- RATIFICATION_DATE: TODO(RATIFICATION_DATE): confirmar fecha de ratificación
	- Actualizar plantillas mencionadas para reflejar requisitos de testing y stack

--> 

# ProyectoTecnologiasDisruptivas Constitution

## Core Principles

### Stack y Dependencias (NO NEGOCIABLE)
El proyecto USARÁ obligatoriamente: Next.js 14 (App Router), TypeScript en modo estricto,
Prisma ORM, SQLite para desarrollo y Tailwind CSS para estilos. Cualquier desviación debe
ser aprobada explícitamente mediante una enmienda a esta constitución.

### Reglas de Código (NO NEGOCIABLE)
- Nunca usar `any` en TypeScript; optar por tipos exactos o utilidades genéricas bien justificadas.
- Variables de entorno deben almacenarse en el archivo `.env` y cargarse vía la configuración
	estándar (no hardcodear secretos ni valores de configuración en el código fuente).
- Componentes deben declarar `props` con tipado explícito; separar lógica (services/hooks)
	de presentación (componentes UI).

### Pruebas y Cobertura (NO NEGOCIABLE)
- Frameworks obligatorios: `Jest` + `React Testing Library`.
- Requisitos de pruebas:
	- Toda función de servicio: test unitario.
	- Toda API Route: test de integración.
	- Componentes críticos: tests de renderizado con RTL.
	- Cobertura mínima del proyecto: 80%.
	- Tests deben ejecutarse antes de cada commit (gated via pre-commit / CI).

### Tipado Estricto y Seguridad
- Favorecer tipos inmutables y DTOs claros entre capas (API → servicios → DB).
- Validar y sanear entradas en el borde (API routes) y no confiar en el cliente.

### Simplicidad y Separación de Responsabilidades
- Preferir implementaciones simples y revisables; evitar optimizaciones prematuras.
- Cada módulo/fichero debe tener una única responsabilidad bien definida.

## Stack y Herramientas
El proyecto seguirá estas herramientas y convenciones:

- Frontend: Next.js 14 App Router, TypeScript (strict), React.
- ORM: Prisma (SQLite en desarrollo; migraciones versionadas).
- Estilos: Tailwind CSS.
- Testing: Jest + React Testing Library; cobertura >= 80%.
- Linter/Formatter: ESLint + Prettier (configuración obligatoria de repositorio).
- Entornos: `.env` para variables locales; secretos en proveedor externo fuera de este alcance.

## Flujo de Desarrollo y Gates
- Pre-commit/CI: ejecutar linter, tests y verificación de cobertura mínima.
- PRs deben incluir:
	- Descripción concisa del cambio
	- Pruebas que demuestran la corrección
	- Evidencia de que `npm run build` o `pnpm build` funciona localmente
- Merge sólo si la pipeline pasa y hay al menos una revisión aprobatoria.

## Alcance de la Versión (v1)
Aplicación mínima: lista de tareas para un único usuario, sin autenticación. Persistencia local
con SQLite. Implementación con la pila indicada y las reglas de código y testing descritas.

## Governance
La constitución prevalece sobre guías ad-hoc; las enmiendas deben seguir el proceso abajo:

- Propuesta de enmienda (PR) → Revisión por mantenedores → Ratificación por mayoría →
	Publicar migración/guía de adopción.
- `RATIFICATION_DATE` se debe completar con la fecha de adopción original. Si es desconocida,
	registrar `TODO(RATIFICATION_DATE)` y resolverlo en la próxima reunión de gobernanza.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE) | **Last Amended**: 2026-04-29
