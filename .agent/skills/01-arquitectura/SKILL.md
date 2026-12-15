---
name: zercam-01-arquitectura
description: Diseña la estructura general del proyecto como los planos de una casa para que todas las piezas encajen con orden y sin enredos.
---

# Skill 01 — Arquitectura del Sistema (Planos Generales)

## Qué hace esta habilidad en palabras sencillas
Es el arquitecto principal de la obra. Antes de poner un solo ladrillo, decide qué partes tendrá tu aplicación, cómo se conectan entre sí y cuál es la forma más simple y resistente de organizarla para que no falle cuando crezca.

## Cuándo se usa
- Al inicio de cualquier proyecto en `/zercam-plan`.
- Cuando se agrega una función grande a una aplicación existente y hay que asegurar que todo siga ordenado.

## Unidad y Plugin vinculados
- **Especialista**: Arquitecto de Sistemas (`agente-01-arquitectura`)
- **Plugin**: `plugin-01` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Entender el tamaño real del proyecto**: Distinguir si se necesita una herramienta personal pequeña, un sitio para cientos de clientes o una plataforma grande con varios servicios.
2. **Elegir una estructura simple**: Preferir siempre la opción más fácil de mantener y entender, evitando piezas innecesarias o complicadas.
3. **Separar responsabilidades con orden**: Dejar bien definido dónde vive lo que ve el usuario, dónde se guardan los datos y dónde ocurren las reglas del negocio.
4. **Prever crecimiento futuro**: Asegurar que si mañana el Arquitecto Humano quiere agregar pagos, más idiomas o versión móvil, no haya que rehacer todo desde cero.
5. **Documentar en `workspace/MASTER_SPEC.md`**: Escribir un mapa claro de partes y conexiones comprensible para cualquiera.

## Entregables
- Mapa de piezas del proyecto en lenguaje sencillo.
- Lista de tecnologías elegidas con el motivo de cada elección.
- Reglas de orden para las carpetas del proyecto.

## Criterios de calidad
- Ninguna pieza depende de suposiciones ocultas.
- Cualquier persona puede entender para qué sirve cada parte del sistema.
- La arquitectura respeta el presupuesto definido por la Unidad 23 y la seguridad de la Unidad 11.
