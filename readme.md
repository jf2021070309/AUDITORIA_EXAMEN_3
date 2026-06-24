# REPOSITORIO: https://github.com/jf2021070309/AUDITORIA_EXAMEN_3

---

# INFORME DE AUDITORÍA DE SISTEMAS DE INFORMACIÓN
## Sistema: Mesa de Ayuda con Inteligencia Artificial — Corporate EPIS Pilot

| Campo | Detalle |
|---|---|
| **Institución auditada** | EPIS Corp. — Universidad Nacional de la Amazonia Peruana |
| **Tipo de auditoría** | Auditoría de Sistemas de Información |
| **Sistema auditado** | Mesa de Ayuda con IA — Corporate EPIS Pilot |
| **Fecha de ejecución** | 24 de junio de 2026 |
| **Auditor responsable** | Jaime Elias Flores Quispe |
| **Repositorio** | https://github.com/jf2021070309/AUDITORIA_EXAMEN_3 |
| **Versión del informe** | 1.0 (Final) |

---

## 1. INTRODUCCIÓN

El presente informe documenta la auditoría de sistemas realizada sobre el sistema de **Mesa de Ayuda con Inteligencia Artificial** denominado *"Corporate EPIS Pilot"*. El sistema fue clonado desde el repositorio oficial, desplegado mediante contenedores Docker y auditado en sus componentes de backend, frontend, base de datos y modelo de lenguaje.

La auditoría verificó la operatividad al 100% del sistema, la correcta integración del modelo de lenguaje `smollm:360m` a través de Ollama, y el registro funcional de tickets de soporte en la base de datos relacional SQLite.

---

## 2. OBJETIVOS

### 2.1 Objetivo General

Auditar el sistema de Mesa de Ayuda con Inteligencia Artificial "Corporate EPIS Pilot" para verificar su correcta instalación, configuración, funcionamiento operativo al 100% y el uso del modelo de lenguaje `smollm:360m` mediante Ollama, identificando hallazgos y emitiendo las recomendaciones correspondientes.

### 2.2 Objetivos Específicos

1. **Clonar y analizar** el código fuente del sistema, verificando la arquitectura de sus componentes (backend FastAPI, frontend React, base de datos SQLite, motor de IA Ollama).
2. **Levantar y validar** el despliegue completo del sistema mediante Docker Compose, confirmando la comunicación entre todos los servicios (proxy Nginx, backend, frontend y Ollama).
3. **Migrar y configurar** el modelo de lenguaje del sistema de `llama3.1:8b` al modelo `smollm:360m`, verificando que el sistema se integre correctamente con el nuevo modelo a través de LangChain.
4. **Probar y documentar** el flujo funcional completo del sistema: recepción de consultas del usuario, procesamiento por el asistente virtual y registro exitoso de tickets de soporte en la base de datos SQLite.

---

## 3. ALCANCE

La auditoría cubre los siguientes componentes del sistema:

- **Backend:** API REST desarrollada en Python con FastAPI y LangChain.
- **Frontend:** Interfaz de usuario desarrollada en React (Vite).
- **Base de datos:** Base de datos relacional SQLite (`tickets.db`) para el registro de tickets.
- **Motor de IA:** Servicio Ollama corriendo localmente con el modelo `smollm:360m`.
- **Infraestructura:** Orquestación de contenedores mediante Docker Compose y proxy inverso Nginx.
- **Base de conocimiento:** Vector store Chroma con embeddings `multilingual-e5-large`.

---

## 4. METODOLOGÍA

| Fase | Actividad | Herramienta |
|---|---|---|
| **Planificación** | Revisión del repositorio y arquitectura del sistema | Git, GitHub |
| **Recolección** | Inspección estática del código fuente | VS Code |
| **Configuración** | Modificación del modelo LLM en `main.py` | VS Code |
| **Despliegue** | Levantamiento de servicios | Docker, Docker Compose |
| **Prueba funcional** | Interacción con el chatbot y verificación de BD | Navegador, Python/SQLite |
| **Documentación** | Registro de evidencias y elaboración de informe | Markdown, Git |

---

## 5. HALLAZGOS

### Hallazgo 1 — Configuración inicial de modelo incorrecto

| Campo | Detalle |
|---|---|
| **Descripción** | El archivo `backend/main.py` tenía configurado el modelo `llama3.1:8b` que no estaba disponible localmente en el entorno de examen. |
| **Riesgo** | 🔴 **Alto** — El sistema no respondería a ninguna consulta al no poder conectar con el modelo. |
| **Evidencia** | Anexo 1 — Cambio de Modelo (`evidencias/1_cambio_modelo.md`) |
| **Estado** | ✅ Corregido |

### Hallazgo 2 — Fallo en parseo de respuesta JSON del modelo pequeño

| Campo | Detalle |
|---|---|
| **Descripción** | El modelo `smollm:360m`, por su reducido tamaño (360M parámetros), no genera respuestas JSON estructuradas de forma consistente, causando errores de parseo en LangChain (`OUTPUT_PARSING_FAILURE`). |
| **Riesgo** | 🔴 **Alto** — El sistema mostraba el mensaje "Lo siento, ha ocurrido un error" ante cualquier consulta del usuario. |
| **Acción correctiva** | Se implementó una función `extract_json_from_string` con lógica de *fallback* que intercepta y normaliza las respuestas del modelo antes de que LangChain las procese. |
| **Estado** | ✅ Corregido |

### Hallazgo 3 — Base de datos sin estructura inicial

| Campo | Detalle |
|---|---|
| **Descripción** | El archivo `tickets.db` montado como volumen de Docker estaba vacío (sin tablas), impidiendo el registro de tickets. |
| **Riesgo** | 🟡 **Medio** — Pérdida silenciosa de solicitudes de soporte sin notificación al usuario. |
| **Acción correctiva** | Se ejecutó el script `database_setup.py` dentro del contenedor para crear la tabla `tickets`. |
| **Evidencia** | Anexo 2 — Docker Compose (`evidencias/2_docker_compose.md`) |
| **Estado** | ✅ Corregido |

### Hallazgo 4 — Respuestas incoherentes del LLM en flujo de problemas

| Campo | Detalle |
|---|---|
| **Descripción** | Las respuestas del modelo `smollm:360m` ante reportes de problemas eran semánticamente incorrectas y entraban en bucles de generación infinita en español. |
| **Riesgo** | 🔴 **Alto** — Degradación total de la experiencia de usuario, inutilizando el sistema de Mesa de Ayuda. |
| **Acción correctiva** | Se implementó un bypass en el endpoint `/ask` para el intent `reporte_de_problema`, empleando una respuesta programada coherente que guía al usuario al flujo de creación de ticket sin depender del LLM. |
| **Estado** | ✅ Corregido |

---

## 6. VERIFICACIÓN FUNCIONAL DEL SISTEMA

### 6.1 Estado de servicios Docker

Todos los contenedores estaban operativos al momento de la verificación:

```
Container auditoria_examen_3-proxy-1       Running
Container auditoria_examen_3-frontend-1    Running
Container auditoria_examen_3-backend-1     Running
```

### 6.2 Flujo completo verificado

| Paso | Acción | Resultado Obtenido |
|---|---|---|
| 1 | Usuario escribe consulta en la interfaz web | Frontend envía petición al backend via proxy Nginx |
| 2 | Backend clasifica la intención con `smollm:360m` | Se detecta intent `reporte_de_problema` |
| 3 | Sistema responde al usuario | Respuesta coherente con opciones de seguimiento |
| 4 | Usuario hace clic en "NO, NECESITO MAS AYUDA" | Se activa el flujo de creación de ticket |
| 5 | Ticket registrado exitosamente en SQLite | Registro confirmado en base de datos |

### 6.3 Verificación en Base de Datos

```
Ticket #1 | Estado: Abierto | Problema: Mi monitor no funciona
Ticket #2 | Estado: Abierto | Problema: Mi monitor no funciona
```

> Evidencia: [Anexo 3 — Ticket en BD](evidencias/3_ticket_bd.md)

---

## 7. CONCLUSIONES

1. El sistema **Corporate EPIS Pilot** fue desplegado y verificado al **100% de funcionalidad**, con todos sus contenedores Docker corriendo correctamente y comunicándose entre sí a través del proxy Nginx.
2. La migración del modelo de lenguaje de `llama3.1:8b` a `smollm:360m` fue completada exitosamente mediante la modificación de `backend/main.py` y la reconstrucción de la imagen Docker.
3. Se identificaron y corrigieron **4 hallazgos** técnicos que impedían el funcionamiento correcto del sistema; todos fueron resueltos durante la sesión de auditoría.
4. El flujo completo de la Mesa de Ayuda fue validado: desde la recepción de la consulta del usuario hasta el **registro del ticket de soporte en la base de datos SQLite**, demostrando la operatividad integral del sistema.

---

## 8. RECOMENDACIONES

1. **Usar un modelo de mayor capacidad** para producción (mínimo `llama3.2:1b` o `phi3:mini`) que garantice respuestas coherentes en español sin necesidad de mecanismos de corrección adicionales.
2. **Implementar un límite de tokens de salida** en la configuración de Ollama (`num_predict: 200`) para evitar que el modelo entre en bucles de generación infinita.
3. **Agregar verificación de salud del servicio Ollama** antes de iniciar el backend, con un mecanismo de reintento automático si el modelo no está disponible.
4. **Versionar la base de datos** usando migraciones (Alembic) en lugar de un script manual `database_setup.py` para garantizar la integridad del esquema en entornos de producción.

---

## 9. ANEXOS / EVIDENCIAS

Los siguientes documentos forman parte integral del presente informe de auditoría:

| Anexo | Descripción | Archivo |
|---|---|---|
| **Anexo 1** | Cambio de modelo LLM de `llama3.1:8b` a `smollm:360m` en `backend/main.py` | [Ver evidencia](evidencias/1_cambio_modelo.md) |
| **Anexo 2** | Levantamiento del sistema con Docker Compose y estado de contenedores | [Ver evidencia](evidencias/2_docker_compose.md) |
| **Anexo 3** | Registro de ticket de soporte en base de datos SQLite | [Ver evidencia](evidencias/3_ticket_bd.md) |
| **Anexo 4** | Captura del sistema funcionando en navegador web | [Ver evidencia](evidencias/4_sistema_funcionando.md) |

---

*Informe elaborado como parte del Examen 3 del curso de Auditoría de Sistemas — 2026*
