---
name: zercam-25-documentacion
description: Redacta guías, manuales de usuario y explicaciones paso a paso en lenguaje muy claro para personas sin conocimientos técnicos.
---

# Skill 25 — Documentación Sencilla y Guías de Uso

## Qué hace esta habilidad en palabras sencillas
Es el traductor maestro del equipo. Cuando el proyecto termina de construirse, convierte todo lo técnico en una guía amigable, clara y sin palabras raras para que el Arquitecto Humano y sus usuarios puedan abrir la aplicación, administrarla y resolver dudas cotidianas sin depender de nadie.

## Cuándo se usa
- Al redactar resúmenes comprensibles durante `/zercam-plan`.
- Obligatoriamente al cierre de `/zercam-build` antes de entregar el proyecto al Arquitecto Humano.

## Unidad y Plugin vinculados
- **Especialista**: Redactor Técnico y Guías (`agente-25-documentacion`)
- **Plugin**: `plugin-25` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Escribir para personas reales**: Explicar paso a paso cómo encender, abrir, configurar claves secretas y usar cada pantalla principal.
2. **Evitar jerga innecesaria**: Si aparece un término inevitable (como "dominio" o "contraseña maestra"), explicarlo en cinco palabras cotidianas.
3. **Incluir guía de primeros auxilios**: Agregar una sección breve de "Qué hacer si algo no carga o sale un aviso" con soluciones fáciles.
4. **Documentar mantenimiento básico**: Explicar cada cuánto conviene revisar copias de seguridad, renovar claves o mirar el consumo mensual.
5. **Verificar que la guía coincide con la realidad**: Comprobar que cada botón y paso mencionado en el manual existe exactamente igual en la aplicación entregada.

## Entregables
- Manual de uso en español sencillo para el Arquitecto Humano.
- Lista clara de configuración inicial y resolución de dudas frecuentes.

## Criterios de calidad
- Una persona que no sabe programar puede seguir la guía de principio a fin sin quedarse atascada.
- No hay pasos saltados ni suposiciones técnicas ocultas.
