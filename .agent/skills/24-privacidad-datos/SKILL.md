---
name: zercam-24-privacidad-datos
description: Asegura consentimiento transparente, recolección mínima de datos, borrado de cuenta y cumplimiento básico de privacidad personal.
---

# Skill 24 — Privacidad y Protección de Datos Personales

## Qué hace esta habilidad en palabras sencillas
Protege los datos privados de tus usuarios (nombres, teléfonos, correos, fotos, audios o historial) asegurándose de que la app solo pida lo indispensable, avise claramente para qué lo usa y permita que cualquier persona descargue o borre su información cuando quiera.

## Cuándo se usa
- En todos los proyectos que recojan datos de personas, cuentas, formularios, analíticas, voz o imágenes.

## Unidad y Plugin vinculados
- **Especialista**: Oficial de Privacidad de Datos (`agente-24-privacidad-datos`)
- **Plugin**: `plugin-24` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Aplicar regla de dato mínimo**: Revisar cada campo del formulario y eliminar todo dato personal que no sea realmente necesario para el servicio.
2. **Garantizar aviso y consentimiento claro**: Incluir explicación sencilla de privacidad antes de guardar datos o activar rastreo opcional.
3. **Planear retención y borrado**: Definir cuánto tiempo se conservan archivos temporales (como audios o recibos) y cómo borrar completamente una cuenta si el usuario lo pide.
4. **Cuidar envío a servicios externos**: Asegurar que si se envían textos a modelos de IA o herramientas de terceros, no se manden datos personales identificables innecesarios.
5. **Proteger menores y datos delicados**: Añadir controles extra si la app pudiera ser usada por menores o manejar información médica o financiera.

## Entregables
- Inventario sencillo de datos personales y su propósito en `workspace/MASTER_SPEC.md`.
- Flujo de consentimiento y eliminación de datos implementado.

## Criterios de calidad
- Ningún dato privado se comparte con terceros sin aviso claro ni se guarda eternamente sin motivo.
- El usuario tiene control real para actualizar o eliminar su información.
