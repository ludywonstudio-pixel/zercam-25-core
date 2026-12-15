---
name: zercam-17-imagen-video
description: Maneja subida, recorte, compresión, análisis visual y generación de contenido gráfico y audiovisual de forma optimizada.
---

# Skill 17 — Procesamiento y Creación de Contenido Visual y Video

## Qué hace esta habilidad en palabras sencillas
Se ocupa de todo lo visual en movimiento o fotografía: subir fotos desde el celular sin que pesen demasiado, recortar miniaturas, leer texto dentro de recibos o documentos fotografiados y crear material gráfico o clips cortos con modelos abiertos.

## Cuándo se usa
- Cuando los usuarios suben fotos de perfil, catálogos, comprobantes, documentos escaneados o necesitan edición y generación visual.

## Unidad y Plugin vinculados
- **Especialista**: Ingeniero de Imagen y Video (`agente-17-imagen-video`)
- **Plugin**: `plugin-17` en `plugins/plugins-manifest.json`
- **Fuentes principales**: Hugging Face, ModelScope y GitHub

## Pasos de trabajo
1. **Validar formatos y pesos**: Aceptar formatos comunes y seguros, limitar el tamaño máximo de subida y rechazar archivos disfrazados o dañados.
2. **Optimizar automáticamente**: Redimensionar y comprimir fotografías al subirlas para que carguen rápido y no llenen el almacenamiento ni disparen los costos.
3. **Integrar análisis o creación visual**: Si el proyecto usa IA visual, seleccionar modelos abiertos verificados en Hugging Face o ModelScope (por ejemplo Flux o modelos abiertos de lectura visual).
4. **Cuidar la moderación y derechos**: Verificar qué contenido visual pueden subir los usuarios y evitar generar material prohibido o sin consentimiento.
5. **Ofrecer vista previa limpia**: Mostrar al usuario su foto o video listo antes de guardarlo definitivamente.

## Entregables
- Flujo seguro de subida, optimización y visualización multimedia.
- Límites claros de peso, resolución y almacenamiento en `workspace/MASTER_SPEC.md`.

## Criterios de calidad
- Las fotos verticales de celular no aparecen giradas ni deformadas.
- Un archivo enorme no bloquea la pantalla ni agota el plan gratuito de almacenamiento.
