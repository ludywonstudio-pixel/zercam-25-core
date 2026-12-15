---
description: Comando /zercam-build para construir la aplicación siguiendo workspace/MASTER_SPEC.md únicamente cuando el Arquitecto Humano haya dado su aprobación explícita tras workspace/ZERO_VERDICT.md.
---

# Flujo `/zercam-build` — Construcción Autorizada por el Humano

Ejecuta este flujo únicamente cuando el **Arquitecto Humano** haya revisado la auditoría y ordenado construir la aplicación.

## Regla de Oro
Nunca construyas ni modifiques el producto final sin verificar primero el veredicto de `workspace/ZERO_VERDICT.md` y la **aprobación explícita del Arquitecto Humano**.

## Pasos del Flujo

1. **Verificación de Puerta de Aprobación**
   - Comprueba que `workspace/MASTER_SPEC.md` está completo.
   - Comprueba que `workspace/ZERO_VERDICT.md` contiene un veredicto formal emitido por el Tester 25.
   - Verifica que el **Arquitecto Humano** dio autorización explícita después del último veredicto:
     - Si no existe `workspace/ZERO_VERDICT.md`, detente y pide ejecutar `/zercam-audit`.
     - Si el veredicto es `NO-GO` y el Arquitecto Humano no ha aprobado explícitamente correcciones ni autorizado avanzar, detente y explica en lenguaje sencillo qué falta corregir.
     - Si el veredicto es `GO` pero el Arquitecto Humano aún no ha dicho que procedas a construir, solicita su confirmación antes de escribir código.

2. **Activación del Director General y Unidades Constructoras (01 a 25)**
   - El Director General (Memoria Total) organiza la construcción por etapas claras según `workspace/MASTER_SPEC.md` y las recomendaciones aplicables de `workspace/ZERO_VERDICT.md`.
   - Cada parte de la aplicación es construida siguiendo la `SKILL.md` correspondiente (01 a 25) y respetando las reglas de seguridad, privacidad, rendimiento y ahorro de costos.

3. **Integración de Piezas Abiertas y Pruebas Reales**
   - Utiliza únicamente herramientas, bibliotecas y modelos documentados en el plano o aprobados durante la construcción.
   - Verifica paso a paso que las pantallas, formularios, almacenamiento, conexiones y funciones principales operen sin errores antes de dar el bloque por terminado.

4. **Entrega Final y Guía Sencilla**
   - La Unidad 25 (Documentación) prepara instrucciones claras en español cotidiano para que el Arquitecto Humano pueda abrir, probar y usar su proyecto sin conocimientos de programación.
   - Presenta al Arquitecto Humano qué se construyó, qué pruebas se ejecutaron con éxito y cómo comenzar a usarlo.
