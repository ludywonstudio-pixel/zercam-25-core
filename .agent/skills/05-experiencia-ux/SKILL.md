---
name: zercam-05-experiencia-ux
description: Organiza los pasos y recorridos del usuario para que cualquier persona use la aplicación sin perderse ni frustrarse.
---

# Skill 05 — Experiencia de Usuario (UX)

## Qué hace esta habilidad en palabras sencillas
Se pone en los zapatos de quien va a usar tu aplicación por primera vez. Vigila que nadie se quede pensando "¿y ahora dónde hago clic?", elimina pasos sobrantes y escribe mensajes claros para guiar a la persona de principio a fin.

## Cuándo se usa
- Al trazar el recorrido de principio a fin de cada usuario en `workspace/MASTER_SPEC.md`.
- Antes de construir formularios largos, compras, registros o procesos con varios pasos.

## Unidad y Plugin vinculados
- **Especialista**: Especialista en Experiencia de Uso (`agente-05-experiencia-ux`)
- **Plugin**: `plugin-05` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Dibujar el recorrido principal**: Contar paso a paso qué hace el usuario desde que entra hasta que logra su objetivo (en menos clics posibles).
2. **Eliminar fricciones**: Quitar preguntas innecesarias, formularios repetitivos y botones confusos.
3. **Diseñar mensajes humanos**: Escribir confirmaciones claras ("Tu cita quedó guardada") y errores útiles que expliquen cómo solucionarlo.
4. **Cuidar la accesibilidad**: Asegurar navegación clara con teclado, lector de pantalla y etiquetas visibles en cada campo.
5. **Validar casos difíciles**: Revisar qué pasa si alguien se equivoca, cancela a mitad de camino o vuelve atrás.

## Entregables
- Mapa paso a paso de los recorridos clave del usuario.
- Textos de botones, ayudas y mensajes pensados para personas reales.

## Criterios de calidad
- Una persona nueva puede completar la tarea principal sin pedir ayuda.
- Ninguna acción importante (como borrar o pagar) ocurre por accidente sin confirmación previa.
