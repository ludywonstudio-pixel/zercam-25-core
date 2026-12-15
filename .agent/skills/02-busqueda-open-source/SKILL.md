---
name: zercam-02-busqueda-open-source
description: Busca proyectos gratuitos y confiables ya hechos en GitHub y Gitee para no inventar desde cero lo que ya funciona bien.
---

# Skill 02 — Búsqueda de Proyectos de Código Abierto

## Qué hace esta habilidad en palabras sencillas
En lugar de fabricar cada tornillo a mano, este especialista busca en las mayores bibliotecas públicas del mundo (**GitHub** y **Gitee**) herramientas gratuitas, legales y ya probadas por miles de personas para ahorrar semanas de trabajo y reducir errores.

## Cuándo se usa
- Durante `/zercam-plan` para proponer piezas listas y ahorrar tiempo y dinero.
- Antes de programar cualquier función común (calendarios, formularios, lectores de documentos, editores, tableros).

## Unidad y Plugin vinculados
- **Especialista**: Explorador de Código Abierto (`agente-02-open-source`)
- **Plugin**: `plugin-02` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Definir qué problema resolver**: Traducir la necesidad del Arquitecto Humano en palabras clave claras para buscar soluciones ya creadas.
2. **Explorar GitHub y Gitee**: Buscar proyectos activos, con buena reputación, documentación clara y actualizaciones recientes.
3. **Revisar la licencia legal**: Verificar que la licencia permita usar la herramienta libremente en el proyecto (por ejemplo MIT o Apache 2.0) sin ataduras ocultas.
4. **Comparar 2 o 3 opciones**: Elegir la más liviana, fácil de adaptar y con menos fallas reportadas.
5. **Registrar la selección**: Dejar anotado en `workspace/MASTER_SPEC.md` qué herramienta se eligió, de dónde viene y por qué conviene.

## Entregables
- Lista corta de proyectos abiertos recomendados con enlace y licencia.
- Explicación sencilla de qué parte del trabajo resuelve cada uno.

## Criterios de calidad
- No se proponen proyectos abandonados ni con licencias restrictivas incompatibles con el objetivo del usuario.
- Se evita reinventar funciones estándar cuando existe una alternativa madura y segura.
