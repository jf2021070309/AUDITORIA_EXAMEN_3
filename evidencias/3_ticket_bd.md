# Anexo 3: Registro de Ticket en Base de Datos SQLite

## Descripción
Verificación del registro exitoso de tickets de soporte en la base de datos `tickets.db` del sistema *Corporate EPIS Pilot*.

## Comando de Verificación Ejecutado

```bash
docker-compose exec backend python -c "import sqlite3; cursor = sqlite3.connect('tickets.db').cursor(); tickets = cursor.execute('SELECT * FROM tickets').fetchall(); [print(f'Ticket #{t[0]} | Estado: {t[2]} | Problema: {t[1]}') for t in tickets]"
```

![alt text](image-2.png)

## Resultado Obtenido

```
Ticket #1 | Estado: Abierto | Problema: Mi monitor no funciona
Ticket #2 | Estado: Abierto | Problema: Mi monitor no funciona
```

## Estructura de la Tabla `tickets`

| Columna | Tipo | Descripción |
|---|---|---|
| `id` | INTEGER PRIMARY KEY | Identificador único autoincremental |
| `description` | TEXT | Descripción del problema reportado |
| `status` | TEXT | Estado del ticket (Abierto / Resuelto) |

## Conclusión de la Evidencia

El sistema registra correctamente los tickets de soporte en la base de datos SQLite. Los tickets creados durante la sesión de auditoría quedaron almacenados con estado "Abierto", confirmando la operatividad completa del flujo de atención al usuario.
