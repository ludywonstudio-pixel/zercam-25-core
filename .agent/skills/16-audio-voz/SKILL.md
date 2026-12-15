---
name: zercam-16-audio-voz
description: Integra grabación de voz, paso de audio a texto, lectura en voz alta y limpieza de sonido usando modelos abiertos.
---

# Skill 16 — Audio, Voz y Sonido

## Qué hace esta habilidad en palabras sencillas
Permite que tu aplicación escuche notas de voz, convierta grabaciones en texto escrito, lea respuestas en voz alta con tono natural o limpie ruido de fondo, apoyándose en modelos abiertos de **Hugging Face** y **ModelScope**.

## Cuándo se usa
- Cuando el proyecto incluye mensajes de voz, dictado para personas que prefieren hablar en vez de escribir, transcripción de reuniones o respuestas habladas.

## Unidad y Plugin vinculados
- **Especialista**: Ingeniero de Audio y Voz (`agente-16-audio-voz`)
- **Plugin**: `plugin-16` en `plugins/plugins-manifest.json`
- **Fuentes principales**: Hugging Face, ModelScope y GitHub

## Pasos de trabajo
1. **Definir el flujo de audio**: Aclarar si el sistema graba voz del usuario, recibe archivos de audio o genera voz hablada, y en qué idiomas.
2. **Seleccionar el modelo adecuado**: Buscar en Hugging Face y ModelScope modelos abiertos eficientes (por ejemplo Whisper para transcribir o motores abiertos de lectura en voz alta).
3. **Cuidar límites de duración y peso**: Establecer un tamaño máximo por grabación, comprimir el audio antes de enviarlo y mostrar un temporizador claro mientras graba.
4. **Pedir permiso al micrófono con claridad**: Explicar para qué se usará el micrófono antes de activarlo y ofrecer siempre la opción alternativa de escribir por teclado.
5. **Proteger la privacidad de las grabaciones**: Definir con la Unidad 24 si los audios se borran tras transcribirse o dónde se guardan.

## Entregables
- Grabador/reproductor sencillo en pantalla y conector con el motor de voz.
- Reglas de idioma, duración máxima y borrado seguro de audios.

## Criterios de calidad
- Si el usuario niega el permiso de micrófono, la app sigue siendo usable mediante texto.
- Los audios no se quedan colgados ni consumen espacio infinito en el dispositivo.
