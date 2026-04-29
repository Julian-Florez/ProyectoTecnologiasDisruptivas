---
# Especificaciones Técnicas

## 🎮 Rage Call Simulator

### 1. 🏗️ Arquitectura del Sistema

El sistema seguirá una arquitectura cliente-servidor (Client-Server) con separación de responsabilidades:

- **Frontend (Cliente):** Interfaz de usuario y lógica de interacción
- **Backend (Servidor):** Lógica de negocio, evaluación y gestión de simulaciones
- **Base de Datos:** Almacenamiento de usuarios, métricas y progreso

**Tipo de arquitectura:**
- Arquitectura en capas (3-tier)
  - Presentación
  - Lógica de negocio
  - Datos

### 2. 🧩 Componentes del Sistema

#### 2.1 Frontend
**Responsabilidades:**
- Interfaz gráfica
- Gestión de interacción usuario–IA
- Visualización de métricas y resultados

**Tecnologías recomendadas:**
- HTML5 / CSS3
- JavaScript
- Framework: React.js

#### 2.2 Backend
**Responsabilidades:**
- Autenticación de usuarios
- Gestión de simulaciones
- Evaluación de respuestas
- Lógica de puntuación
- Control de estados (paciencia del cliente)

**Tecnologías recomendadas:**
- Node.js
- Framework: Express.js

#### 2.3 Base de Datos
**Responsabilidades:**
- Almacenamiento persistente de información

**Tecnología recomendada:**
- MongoDB (NoSQL)

### 3. 🔗 Comunicación entre Componentes

- Protocolo: HTTP/HTTPS
- API RESTful
- Formato de datos: JSON

**Ejemplo de flujo:**
1. Frontend envía respuesta del usuario
2. Backend procesa la respuesta
3. Backend actualiza estado del cliente
4. Backend retorna resultado
5. Frontend actualiza interfaz

### 4. 🧠 Módulos del Sistema

#### 4.1 Módulo de Autenticación
- Registro de usuarios
- Inicio de sesión
- Manejo de sesiones (JWT recomendado)

#### 4.2 Módulo de Simulación
- Gestión de escenarios
- Control del flujo de la llamada
- Interacción con IA

#### 4.3 Módulo de IA Conversacional
**Función:**
- Generar respuestas dinámicas del cliente

**Opción técnica:**
- Integración con API de IA (modelo conversacional)
- Uso de prompts estructurados según tipo de cliente

#### 4.4 Módulo de Evaluación
**Evalúa:**
- Empatía
- Resolución del problema
- Manejo del cliente
- Tiempo de respuesta

**Salida:**
- Puntaje
- Feedback cualitativo

#### 4.5 Módulo de Paciencia del Cliente
- Variable numérica (ej: 0–100)
- Se ajusta según:
  - Respuestas correctas (+)
  - Respuestas incorrectas (-)

**Regla:**
- Si llega a 0 → simulación termina

#### 4.6 Módulo de Gamificación
- Sistema de puntos
- Progreso por niveles
- Feedback visual

#### 4.7 Módulo de Métricas
- Registro de:
  - Puntajes
  - Tiempo
  - Errores
  - Historial de simulaciones

### 5. 🗄️ Modelo de Datos (Estructura Base)

#### 5.1 Usuario
```json
{
  "id": "string",
  "nombre": "string",
  "email": "string",
  "password": "string",
  "progreso": {},
  "historial": []
}
```

#### 5.2 Simulación
```json
{
  "id": "string",
  "usuarioId": "string",
  "nivel": "basico | intermedio | avanzado",
  "tipoCliente": "enojado | agresivo | confundido | insistente | estable",
  "puntaje": "number",
  "tiempo": "number",
  "resultado": "exito | fallo"
}
```

#### 5.3 Métricas
```json
{
  "simulacionId": "string",
  "empatía": "number",
  "resolucion": "number",
  "controlEmocional": "number",
  "errores": "number"
}
```

### 6. 🔄 Lógica de Simulación

**Flujo interno:**
1. Inicializar variables:
   - Paciencia = 100
   - Estado cliente = inicial
2. Usuario responde
3. Backend evalúa:
   - Intención
   - Calidad de respuesta
4. Sistema actualiza:
   - Paciencia
   - Estado del cliente
5. Se repite hasta:
   - Resolución exitosa
   - Paciencia = 0

### 7. ⚡ Requisitos No Funcionales

#### 7.1 Rendimiento
- Tiempo de respuesta < 2 segundos

#### 7.2 Usabilidad
- Interfaz intuitiva
- Flujo claro

#### 7.3 Escalabilidad
- Arquitectura preparada para múltiples usuarios

#### 7.4 Seguridad
- Encriptación de contraseñas (bcrypt)
- Autenticación con JWT

### 8. 🌐 Despliegue

**Opciones recomendadas:**
- Frontend: Vercel / Netlify
- Backend: Render / Railway
- Base de datos: MongoDB Atlas

### 9. ⚠️ Limitaciones Técnicas (MVP)
- IA no completamente personalizada (uso de prompts)
- Simulaciones limitadas (escenarios predefinidos)
- Sin integración en tiempo real con sistemas empresariales

### 10. 🧪 Pruebas

**Tipos de pruebas:**
- Pruebas funcionales
- Pruebas de integración
- Pruebas de usuario (UX)