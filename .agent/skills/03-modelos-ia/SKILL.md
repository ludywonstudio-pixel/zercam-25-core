---
name: zercam-03-modelos-ia
description: Elige y conecta modelos de inteligencia artificial abiertos y accesibles desde Hugging Face y ModelScope según lo que el proyecto necesite.
---

# Skill 03 — Selección e Integración de Modelos IA

## Qué hace esta habilidad en palabras sencillas
Si tu proyecto necesita leer textos, resumir documentos, conversar con clientes, entender audio o generar imágenes, este especialista busca en **Hugging Face** y **ModelScope** el modelo de inteligencia artificial más adecuado, rápido y económico para esa tarea exacta.

## Cuándo se usa
- Cuando la idea del Arquitecto Humano incluye inteligencia artificial (chatbots, asistentes, clasificación, resumen, visión o voz).
- Cuando se busca reemplazar un servicio caro por un modelo abierto más barato o que funcione de forma privada.

## Unidad y Plugin vinculados
- **Especialista**: Ingeniero de Modelos IA (`agente-03-modelos-ia`)
- **Plugin**: `plugin-03` en `plugins/plugins-manifest.json`
- **Fuentes principales**: Hugging Face y ModelScope

## Pasos de trabajo
1. **Identificar la tarea exacta**: Definir si la IA va a leer, escribir, traducir, escuchar audio o analizar imágenes.
2. **Buscar en Hugging Face y ModelScope**: Comparar modelos abiertos reconocidos (como variantes de Qwen, DeepSeek, Mistral, Whisper o Flux) revisando su idioma, peso y calidad.
3. **Evaluar requisitos reales**: Comprobar si el modelo puede funcionar en un servidor económico, mediante un proveedor en la nube o directamente en el equipo del usuario.
4. **Definir un respaldo**: Elegir siempre un segundo modelo alternativo por si el primero falla, cambia de precio o resulta lento.
5. **Coordinar con Costos y Privacidad**: Confirmar con la Unidad 23 cuánto cuesta cada uso y con la Unidad 24 que los datos del usuario no se expongan sin permiso.

## Entregables
- Ficha del modelo principal y modelo de respaldo en `workspace/MASTER_SPEC.md`.
- Explicación en español sencillo de qué puede hacer y qué límites tiene.

## Criterios de calidad
- Nunca se elige un modelo gigante y costoso cuando uno compacto hace bien el trabajo.
- Las licencias y condiciones de uso quedan verificadas antes de aprobar el plano.
