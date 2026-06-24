# Anexo 4: Sistema Funcionando en Navegador Web

## Descripción
Verificación visual del sistema *Corporate EPIS Pilot* operativo y accesible desde el navegador web en `http://localhost:5173`.

## URL de Acceso
```
http://localhost:5173
```

![alt text](image-3.png)

## Flujo Verificado en la Interfaz

### Paso 1 — Saludo del Asistente Virtual
El asistente muestra el mensaje de bienvenida al iniciar la conversación:
> *"Hola, soy EPIS Pilot, el asistente virtual de EPIS Corp. ¿En qué puedo ayudarte hoy?"*

### Paso 2 — Reporte de Problema
El usuario escribe: `mis audifonos no funcionan, ayuda`

El asistente responde correctamente:
> *"Parece que estás experimentando un problema técnico. Como asistente virtual, te sugiero que lo revisemos más a fondo. ¿Pudiste solucionarlo por tu cuenta o necesitas más ayuda?"*

Y muestra los botones:
- **SÍ, SOLUCIONADO**
- **NO, NECESITO MÁS AYUDA**

![alt text](image-4.png)

### Paso 3 — Creación de Ticket
Al hacer clic en "NO, NECESITO MÁS AYUDA", el sistema solicita más detalles y procede a registrar el ticket en la base de datos.

![alt text](image-5.png)

## Servicios Docker Activos al Momento de la Verificación

```
Container auditoria_examen_3-proxy-1       Running (puerto 5173:80)
Container auditoria_examen_3-frontend-1    Running
Container auditoria_examen_3-backend-1     Running (FastAPI + LangChain + smollm:360m)
```

## Modelo de IA Verificado

- **Modelo en uso:** `smollm:360m` (Ollama)
- **Referencia en código:** `backend/main.py` línea 54
- **Endpoint Ollama:** `http://host.docker.internal:11434`

## Conclusión de la Evidencia

El sistema es completamente accesible desde el navegador web, la interfaz de usuario se carga correctamente, el chatbot responde de forma coherente a los usuarios, y el flujo de creación de tickets funciona de extremo a extremo.
