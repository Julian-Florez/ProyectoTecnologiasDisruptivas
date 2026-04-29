---
# Especificaciones Funcionales

## 🎮 Rage Call Simulator

### 1. 📌 Descripción General

Rage Call Simulator es un videojuego de simulación orientado al entrenamiento de empleados de call center, diseñado para mejorar sus habilidades en la gestión de clientes difíciles mediante escenarios interactivos.

El sistema permite a los usuarios participar en simulaciones de llamadas donde deben responder a diferentes tipos de clientes utilizando decisiones estratégicas, con el objetivo de mejorar su desempeño en situaciones reales.

### 2. 🎯 Objetivo del Sistema

Entrenar a los usuarios en habilidades clave como:

- Manejo del enojo
- Resolución de problemas
- Paciencia
- Control emocional (no tomarse las situaciones de forma personal)

A través de simulaciones interactivas con retroalimentación en tiempo real y evaluación final.

### 3. 👤 Tipos de Usuario

#### 3.1 Usuario (Empleado)
- Accede al sistema
- Realiza simulaciones
- Recibe evaluación y feedback
- Consulta su progreso

#### 3.2 Administrador (Opcional - MVP extendido)
- Gestiona usuarios
- Visualiza métricas globales
- Configura escenarios (opcional)

### 4. 🔄 Flujo General del Sistema

1. Inicio de sesión
2. Menú principal
3. Selección de nivel (Básico, Intermedio, Avanzado)
4. Selección de escenario (tipo de cliente)
5. Simulación de llamada
6. Evaluación de desempeño
7. Visualización de resultados y métricas
8. Guardado de progreso

### 5. 🎮 Funcionalidades Principales

#### 5.1 Autenticación de Usuarios
- Registro de usuario
- Inicio de sesión
- Persistencia de sesión

#### 5.2 Selección de Simulación
El usuario podrá elegir:
- **Nivel de dificultad:**
	- Básico
	- Intermedio
	- Avanzado
- **Tipo de cliente:**
	- Cliente enojado
	- Cliente confundido
	- Cliente agresivo
	- Cliente insistente
	- Cliente estable

#### 5.3 Simulación de Llamada
- Interacción mediante IA conversacional (chat dinámico)
- Respuestas abiertas y/o sugeridas
- Flujo estructurado:
	- Inicio
	- Desarrollo
	- Resolución

#### 5.4 Sistema de Paciencia del Cliente
- Barra visual de “paciencia del cliente”
- Disminuye o aumenta según las respuestas del usuario
- Si llega a cero: la llamada termina negativamente

#### 5.5 Sistema de Consecuencias en Tiempo Real
Cada respuesta del usuario afecta:
- Estado del cliente
- Progreso de la llamada
- Resultado final

#### 5.6 Sistema de Evaluación
Al finalizar la simulación, el sistema evaluará:
- Resolución del problema
- Nivel de empatía
- Manejo del enojo
- Tiempo de respuesta
- Control emocional
**Salidas:**
- Puntaje numérico
- Feedback cualitativo

#### 5.7 Métricas del Usuario
El sistema mostrará:
- Puntaje total
- Tiempo de resolución
- Nivel de satisfacción del cliente
- Número de errores
- Historial de simulaciones

#### 5.8 Sistema de Gamificación
- Puntos por desempeño
- Feedback visual (indicadores, barras, estados)
- Progreso por niveles

#### 5.9 Persistencia de Datos
Guardado de:
- Progreso del usuario
- Resultados de simulaciones
- Métricas históricas

#### 5.10 Interfaz de Usuario
Debe cumplir con:
- Navegación intuitiva
- Flujo claro sin necesidad de ayuda externa
- Visualización de:
	- Conversación
	- Barra de paciencia
	- Estado del cliente
	- Resultados

### 6. 📊 Reglas del Sistema
- Cada simulación debe tener inicio, desarrollo y cierre
- Toda interacción debe impactar el resultado
- El usuario siempre recibe retroalimentación
- El progreso debe guardarse automáticamente

### 7. ⚠️ Restricciones del MVP
El sistema **NO** incluirá:
- Gráficos avanzados
- Integración con sistemas reales de call center
- Soporte multiidioma

### 8. ✅ Criterios de Aceptación
El sistema se considera funcional cuando:
- El usuario puede iniciar sesión correctamente
- Puede seleccionar un escenario y nivel
- Puede completar una simulación completa
- La barra de paciencia responde a las acciones
- Se genera una evaluación al final
- Se muestran métricas claras
- El sistema guarda el progreso
- La interfaz permite uso sin asistencia externa