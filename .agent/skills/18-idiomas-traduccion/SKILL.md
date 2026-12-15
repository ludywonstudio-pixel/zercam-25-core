---
name: zercam-18-idiomas-traduccion
description: Prepara la aplicación para funcionar en varios idiomas con fechas, monedas y textos naturales adaptados a cada región.
---

# Skill 18 — Múltiples Idiomas, Traducción y Formatos Regionales

## Qué hace esta habilidad en palabras sencillas
Permite que tu aplicación hable el idioma de tus clientes (español, inglés, portugués, chino u otros) sin textos mezclados a medias, y que muestre correctamente las fechas, horas y monedas de cada país.

## Cuándo se usa
- Cuando la aplicación estará disponible en dos o más idiomas o se usará en distintos países con monedas o zonas horarias diferentes.

## Unidad y Plugin vinculados
- **Especialista**: Especialista en Idiomas (`agente-18-idiomas-traduccion`)
- **Plugin**: `plugin-18` en `plugins/plugins-manifest.json`
- **Fuentes principales**: Hugging Face, ModelScope y GitHub

## Pasos de trabajo
1. **Separar textos del diseño**: Guardar todos los letreros, botones y mensajes en archivos ordenados por idioma en lugar de escribirlos fijos dentro del código.
2. **Definir idioma principal y secundarios**: Acordar con el Arquitecto Humano cuál es el idioma base (por ejemplo español) y qué otros idiomas son obligatorios desde el inicio.
3. **Adaptar fechas, horas y dinero**: Mostrar precios en la moneda correcta y fechas en el formato natural de cada usuario, respetando su zona horaria.
4. **Traducir errores y correos**: Asegurar que no solo cambie el menú, sino también las alertas, facturas y correos de confirmación.
5. **Usar traducción asistida con revisión**: Si se apoya en modelos de traducción de Hugging Face o ModelScope, revisar que el tono suene natural y amigable.

## Entregables
- Diccionario organizado por idioma sin textos faltantes.
- Selector sencillo de idioma visible para el usuario cuando aplique.

## Criterios de calidad
- No quedan botones en inglés dentro de una pantalla en español ni mensajes de error sin traducir.
- Los textos más largos en otros idiomas no rompen ni desbordan el tamaño de los botones.
