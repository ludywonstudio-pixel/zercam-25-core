---
name: zercam-07-desarrollo-movil
description: Crea aplicaciones pensadas para teléfonos y tabletas con botones cómodos para el tacto y uso fluido en movimiento.
---

# Skill 07 — Desarrollo para Teléfonos y Tabletas (Móvil)

## Qué hace esta habilidad en palabras sencillas
Se especializa en hacer que tu aplicación funcione como una app real de celular (Android o iPhone), cómoda para usar con una sola mano, con notificaciones, acceso a cámara o ubicación cuando se necesite y lista para instalarse.

## Cuándo se usa
- Cuando el Arquitecto Humano quiere una app instalable en teléfonos o tabletas.
- Cuando se requiere usar funciones del teléfono como cámara, micrófono, notificaciones o uso frecuente en la calle.

## Unidad y Plugin vinculados
- **Especialista**: Desarrollador Móvil (`agente-07-desarrollo-movil`)
- **Plugin**: `plugin-07` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Decidir el enfoque móvil**: Evaluar con la Unidad 01 y la Unidad 23 si conviene una app web instalable o una app móvil multiplataforma.
2. **Diseñar para los dedos**: Colocar botones principales en zonas fáciles de alcanzar con el pulgar y respetar los gestos naturales del teléfono.
3. **Gestionar permisos con respeto**: Pedir acceso a cámara, micrófono o archivos solo en el momento en que el usuario entiende para qué sirve.
4. **Cuidar batería y datos móviles**: Evitar descargas pesadas innecesarias y trabajar en armonía con la Unidad 15 (Modo sin internet).
5. **Preparar compilación móvil**: Dejar los archivos listos para que la Unidad 19 los publique en las tiendas oficiales.

## Entregables
- Aplicación móvil funcional para las plataformas acordadas.
- Configuración de iconos, pantalla de bienvenida y permisos del dispositivo.

## Criterios de calidad
- La app no se traba al cambiar entre pantallas ni al rotar el teléfono.
- Funciona bien en teléfonos económicos con poca memoria, no solo en modelos costosos.
