---
name: zercam-11-seguridad
description: Protege toda la aplicación contra accesos no autorizados, robos de cuentas, manipulaciones y filtraciones desde el primer día.
---

# Skill 11 — Seguridad Informática y Protección

## Qué hace esta habilidad en palabras sencillas
Es el equipo de cerraduras, cámaras y alarmas de tu proyecto. Revisa cada puerta de entrada para que nadie pueda hacerse pasar por otro usuario, robar información, alterar precios o tumbar el servicio.

## Cuándo se usa
- En absolutamente todos los proyectos, tanto durante `/zercam-plan` como antes de terminar `/zercam-build`.

## Unidad y Plugin vinculados
- **Especialista**: Especialista en Seguridad (`agente-11-seguridad`)
- **Plugin**: `plugin-11` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Revisar todas las entradas de datos**: Asegurar que todo formulario, archivo subido o parámetro recibido pase por filtros estrictos en el servidor.
2. **Proteger contraseñas y sesiones**: Exigir cifrado moderno para contraseñas, sesiones con caducidad razonable y bloqueo ante demasiados intentos fallidos.
3. **Separar niveles de permiso**: Verificar en cada acción que un cliente normal nunca pueda ver ni modificar datos de otro cliente ni funciones de administrador.
4. **Limpiar secretos y dependencias**: Confirmar que no existan claves escritas dentro del código ni herramientas externas con vulnerabilidades conocidas.
5. **Prevenir abusos automáticos**: Agregar límites de velocidad por minuto para evitar envíos masivos o ataques de saturación.

## Entregables
- Lista de medidas de protección activas en `workspace/MASTER_SPEC.md`.
- Verificación de permisos, cifrado y ausencia de secretos expuestos en el código.

## Criterios de calidad
- Ninguna ruta privada funciona sin comprobar identidad y permiso real.
- Los mensajes de error nunca revelan detalles internos del servidor ni contraseñas.
