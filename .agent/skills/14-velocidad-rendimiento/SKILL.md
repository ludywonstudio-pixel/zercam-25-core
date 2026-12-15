---
name: zercam-14-velocidad-rendimiento
description: Optimiza los tiempos de carga, el peso de archivos y la respuesta del sistema para que todo se sienta instantáneo.
---

# Skill 14 — Velocidad, Fluidez y Rendimiento

## Qué hace esta habilidad en palabras sencillas
Se encarga de que tu aplicación no se sienta pesada ni lenta. Reduce el tamaño de fotos y archivos, evita repetir búsquedas innecesarias y logra que las pantallas abran rápido incluso en conexiones de internet lentas.

## Cuándo se usa
- Al diseñar aplicaciones con muchas imágenes, listas largas, audio, video o respuestas de inteligencia artificial.
- Antes de dar por terminada la construcción en `/zercam-build`.

## Unidad y Plugin vinculados
- **Especialista**: Ingeniero de Velocidad (`agente-14-velocidad-rendimiento`)
- **Plugin**: `plugin-14` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub, Gitee y ModelScope

## Pasos de trabajo
1. **Cargar solo lo necesario**: Dividir las pantallas para que al abrir la app no descargue partes que el usuario todavía no está viendo.
2. **Comprimir medios**: Ajustar automáticamente el peso de imágenes y recursos visuales sin arruinar su nitidez.
3. **Paginar listas largas**: Mostrar resultados por bloques (por ejemplo de 20 en 20) en lugar de intentar cargar miles de filas de golpe.
4. **Guardar copias temporales inteligentes**: Recordar resultados repetidos frecuentes para responder en milisegundos y gastar menos servidor.
5. **Mostrar progreso real**: Cuando una tarea tarde varios segundos (como procesar un archivo o consultar un modelo de IA), mostrar un indicador claro de avance.

## Entregables
- Presupuesto de velocidad en `workspace/MASTER_SPEC.md` (tiempos esperados de apertura y respuesta).
- Verificación práctica de fluidez antes de entregar al Arquitecto Humano.

## Criterios de calidad
- Las pantallas principales cargan de forma ágil y no congelan el navegador ni el teléfono.
- No hay tareas pesadas bloqueando la respuesta visual al hacer clic.
