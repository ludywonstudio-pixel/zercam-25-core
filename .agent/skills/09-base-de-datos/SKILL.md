---
name: zercam-09-base-de-datos
description: Organiza dónde y cómo se guarda toda la información de la aplicación para encontrarla rápido y nunca perderla.
---

# Skill 09 — Base de Datos (Archivo Digital Ordenado)

## Qué hace esta habilidad en palabras sencillas
Es el archivador inteligente del proyecto. Diseña las carpetas y fichas exactas donde se guardan clientes, pedidos, mensajes, archivos o historiales para que nada se mezcle, todo se encuentre en milisegundos y existan copias de respaldo.

## Cuándo se usa
- En cualquier aplicación que necesite recordar información entre sesiones o entre varios usuarios.

## Unidad y Plugin vinculados
- **Especialista**: Arquitecto de Datos (`agente-09-base-de-datos`)
- **Plugin**: `plugin-09` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Identificar qué datos existen**: Hacer una lista en palabras simples (personas, citas, productos, pagos, mensajes) y cómo se relacionan entre sí.
2. **Elegir el tipo de almacenamiento**: Usar opciones ligeras y económicas para proyectos pequeños o bases de datos robustas cuando haya muchos registros simultáneos.
3. **Evitar duplicados y pérdidas**: Definir reglas para que no se borren datos relacionados por error y para que cada registro tenga fecha y responsable.
4. **Preparar búsquedas rápidas**: Crear índices en los campos que más se buscan (como correo, fecha o nombre) para que nunca se vuelva lento.
5. **Planear respaldos**: Dejar previsto cómo hacer copias de seguridad periódicas y cómo recuperarlas si algo ocurre.

## Entregables
- Estructura clara de tablas o colecciones explicada en lenguaje sencillo.
- Reglas de respaldo y actualización segura de la información.

## Criterios de calidad
- Los datos personales sensibles están separados o cifrados según las indicaciones de la Unidad 24.
- Cambiar o agregar un campo en el futuro no rompe la información que ya estaba guardada.
