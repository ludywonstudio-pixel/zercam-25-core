---
name: zercam-22-prompts-ia
description: Redacta y ajusta las instrucciones internas que guían a los modelos de IA dentro de tu app para que respondan con precisión y sin inventar datos.
---

# Skill 22 — Diseño y Ajuste de Instrucciones IA

## Qué hace esta habilidad en palabras sencillas
Cuando tu aplicación incluye un asistente inteligente, ese asistente necesita instrucciones claras para saber cómo hablar, qué debe responder, qué tiene prohibido inventar y cómo entregar datos ordenados. Este especialista escribe y prueba esas instrucciones para que la IA se comporte como un empleado bien entrenado.

## Cuándo se usa
- Siempre que la aplicación utilice modelos de inteligencia artificial para responder a clientes, clasificar información, resumir documentos o extraer datos.

## Unidad y Plugin vinculados
- **Especialista**: Diseñador de Instrucciones IA (`agente-22-prompts-ia`)
- **Plugin**: `plugin-22` en `plugins/plugins-manifest.json`
- **Fuentes principales**: Hugging Face, ModelScope y GitHub

## Pasos de trabajo
1. **Definir personalidad y límites**: Establecer el tono de voz de la marca, el idioma de respuesta y qué hacer cuando la IA no sabe la respuesta ("decir que no cuenta con ese dato en lugar de inventar").
2. **Separar instrucciones del mensaje del usuario**: Proteger las reglas del sistema para que ningún usuario pueda engañar al asistente pidiéndole ignorar sus instrucciones.
3. **Pedir respuestas estructuradas**: Cuando otra parte de la app necesite leer la respuesta, exigir un formato fijo y validarlo antes de mostrarlo.
4. **Acortar para ahorrar dinero**: Redactar instrucciones directas y concisas en coordinación con la Unidad 23 para no gastar de más en cada consulta.
5. **Probar casos difíciles**: Ensayar preguntas ambiguas, mensajes vacíos e intentos de desvío de tema antes de publicar.

## Entregables
- Plantillas de instrucciones claras y versionadas.
- Reglas de seguridad y formato para cada función inteligente del sistema.

## Criterios de calidad
- El asistente no inventa precios, políticas ni datos falsos del negocio.
- Ante preguntas fuera de tema o intentos de manipulación, responde con cortesía y firmeza.
