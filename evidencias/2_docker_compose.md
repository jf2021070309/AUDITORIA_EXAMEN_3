# Evidencia 2: Levantamiento de Servicios

Los servicios han sido inicializados exitosamente usando Docker Compose.

### Comando Ejecutado
```bash
docker-compose up -d --build
```

![alt text](image-1.png)

### Servicios
Los siguientes contenedores están integrados en la orquestación:
- **Backend:** API FastAPI y procesamiento de IA en `backend`.
- **Frontend:** Interfaz de usuario en React.
- **Proxy Ingress:** Servidor NGINX exponiendo el frontend en el puerto 5173 e interactuando con los servicios internos.
