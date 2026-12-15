---
description: Comando /zercam-plan para diseñar el plano completo del proyecto en workspace/MASTER_SPEC.md sin escribir código de aplicación.
---

# Flujo `/zercam-plan` — Diseño del Plano Maestro

Ejecuta este flujo cuando el **Arquitecto Humano** quiera planear un proyecto nuevo o actualizar el plano existente.

## Regla de Oro
Durante `/zercam-plan` está **prohibido escribir código fuente de la aplicación, crear archivos del producto final o instalar paquetes de programación**. El único documento de diseño que se redacta es `workspace/MASTER_SPEC.md`.

## Pasos del Flujo

1. **Escucha Activa en Lenguaje Sencillo (Director General — Memoria Total)**
   - Lee la solicitud del Arquitecto Humano y todo el contexto acumulado de la conversación.
   - Si falta información indispensable (por ejemplo: para quién es la app, si necesita funcionar en celular o computadora, si cobrará dinero o si requiere modo sin internet), haz como máximo 3 a 5 preguntas muy claras y cotidianas antes de cerrar el plano, o sugiere opciones sencillas por defecto indicando claramente qué se asumió.

2. **Consulta a las 25 Unidades Constructoras**
   - Revisa `ZERCAM_MASTER.md` y `plugins/plugins-manifest.json`.
   - Selecciona qué habilidades de `.agent/skills/` (01 a 25) aplican al proyecto.
   - Usa las Unidades 02 (GitHub/Gitee), 03 (Hugging Face/ModelScope) y 21 (Tecnología Asiática) para identificar piezas abiertas reutilizables y modelos económicos.
   - Incluye siempre la revisión interna de la Unidad 11 (Seguridad), Unidad 23 (Ahorro de Costos) y Unidad 24 (Privacidad de Datos).

3. **Redacción Completa de `workspace/MASTER_SPEC.md`**
   - Llena todas las secciones de `workspace/MASTER_SPEC.md` de forma explícita y autosuficiente.
   - Recuerda que los 25 Testers tienen **Memoria Cero**: todo lo que no quede escrito con claridad dentro de `workspace/MASTER_SPEC.md` no existirá para la auditoría.
   - Evita dejar campos vacíos, ambiguos o con respuestas genéricas.

4. **Entrega al Arquitecto Humano y Siguiente Paso**
   - Presenta un resumen corto y amigable en español sencillo explicando qué incluye el plano.
   - Indica claramente al Arquitecto Humano que el siguiente paso obligatorio es ejecutar `/zercam-audit` para que el jurado independiente revise el plano antes de construir.
