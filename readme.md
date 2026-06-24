# https://github.com/jf2021070309/AUDITORIA_EXAMEN_3

# INFORME DE AUDITORÍA DE SISTEMAS
**Mesa de Ayuda con Inteligencia Artificial (Corporate EPIS Pilot)**

## 1. Introducción
El presente informe detalla la auditoría realizada al sistema "Mesa de Ayuda con IA", evaluando su arquitectura, configuración de despliegue, y el uso correcto de modelos de lenguaje, específicamente la migración al modelo `smollm:360m`.

## 2. Objetivos
- Clonar e inspeccionar el sistema de Mesa de Ayuda con IA.
- Levantar los servicios garantizando su funcionamiento al 100%.
- Migrar el uso del modelo de lenguaje de Llama 3.1 a `smollm:360m` usando Ollama.
- Auditar y registrar los cambios y evidencias correspondientes.

## 3. Alcance
La auditoría cubre el código fuente del backend y frontend, el archivo `docker-compose.yml`, los scripts de ingesta y la configuración del modelo de LLM en Langchain.

## 4. Metodología
- Análisis estático del código fuente (FastAPI, React, Langchain).
- Pruebas de configuración de contenedores Docker y orquestación con Docker Compose.
- Modificación controlada del modelo base en `backend/main.py`.

## 5. Hallazgos
1. **Configuración de LLM:** Se detectó que el sistema estaba configurado originalmente para usar el modelo `llama3.1:8b` (Ref: `backend/main.py` línea 54).
2. **Infraestructura:** El proyecto cuenta con un `docker-compose.yml` bien estructurado, que requería ser inicializado para levantar el proxy, backend y frontend.
3. **Dependencias de Modelos:** El sistema utiliza Ollama, conectado al `host.docker.internal` puerto `11434`.

## 6. Acciones Realizadas
1. **Actualización de Modelo:** Se modificó la instanciación de `OllamaLLM` de `llama3.1:8b` a `smollm:360m` en `backend/main.py`.
2. **Levantamiento del Servicio:** Se ejecutó `docker-compose up -d --build` para desplegar los servicios.
3. **Creación de Evidencias:** Se adjuntan los registros y evidencias del cambio en la carpeta `/evidencias/`.

## 7. Conclusiones
El sistema ha sido clonado, auditado y modificado exitosamente para operar con el modelo solicitado (`smollm:360m`), cumpliendo la funcionalidad esperada.

## 8. Recomendaciones
- Mantener los servicios de Ollama corriendo en el servidor host con el modelo requerido.
- Monitorizar el rendimiento del modelo `smollm:360m` para verificar la precisión de las respuestas.

## 9. Anexos / Evidencias
- Ver carpeta `/evidencias/` para más detalles.
  - [Evidencia 1: Cambio de Modelo](evidencias/1_cambio_modelo.md)
  - [Evidencia 2: Ejecución Docker Compose](evidencias/2_docker_compose.md)