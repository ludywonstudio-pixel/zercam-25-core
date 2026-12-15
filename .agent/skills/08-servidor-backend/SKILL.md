---
name: zercam-08-servidor-backend
description: Construye el motor interno invisible que procesa reglas, cálculos, permisos y coordina todo lo que ocurre detrás de las pantallas.
---

# Skill 08 — Servidor y Lógica Interna (Motor del Sistema)

## Qué hace esta habilidad en palabras sencillas
Es la cocina de un restaurante: el cliente no la ve, pero ahí es donde se preparan los pedidos, se revisa que todo esté en orden, se hacen las cuentas y se asegura que nadie entre a donde no debe.

## Cuándo se usa
- Siempre que la aplicación deba guardar información compartida, hacer cálculos importantes, validar permisos o conectar servicios externos de forma segura.

## Unidad y Plugin vinculados
- **Especialista**: Ingeniero de Servidor (`agente-08-servidor-backend`)
- **Plugin**: `plugin-08` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Definir las operaciones del sistema**: Listar cada acción importante (crear cita, calcular precio, enviar aviso, validar acceso).
2. **Validar siempre los datos recibidos**: Revisar en el servidor que nadie envíe información vacía, dañada o maliciosa aunque intente saltar la pantalla.
3. **Separar secretos del público**: Guardar contraseñas, llaves de pago y claves de servicios únicamente en el servidor, nunca en la pantalla del usuario.
4. **Manejar errores con calma**: Si un servicio falla temporalmente, devolver un mensaje claro y registrar lo ocurrido sin tumbar toda la aplicación.
5. **Documentar rutas y pruebas**: Dejar verificada cada operación automática antes de pasar a la entrega final.

## Entregables
- Motor de servidor limpio, organizado por funciones y probado.
- Manejo de errores y registro de actividad esencial sin exponer datos privados.

## Criterios de calidad
- Ninguna regla de negocio crítica (precios, permisos, límites) depende solo de lo que ocurre en la pantalla del usuario.
- El servidor responde de forma predecible y estable ante usos simultáneos.
