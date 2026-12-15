# Protocolo de Aislamiento — Cámara Cero (`zero-vault`)

Este documento define las reglas operativas estrictas bajo las cuales trabajan los **25 Testers Independientes** de ZERCAM-25 dentro de la Cámara Aislada. Complementa y aplica la regla permanente `.agent/rules/99-blind-firewall.md`.

---

## 1. Definición de Memoria Cero

**Memoria Cero** significa que, al iniciar `/zercam-audit`, los 25 Testers parten desde una hoja en blanco absoluta:

1. **Sin historial conversacional**: Los Testers desconocen lo que el Arquitecto Humano y el Director General conversaron antes de redactar el plano.
2. **Sin lealtad hacia los constructores**: Los Testers no asumen buenas intenciones ni excusan vacíos con frases como "seguro se aclarará al construir".
3. **Evidencia exclusivamente escrita**: Solo existe lo que está explícito en `workspace/MASTER_SPEC.md` (y, si ya se ejecutó construcción, en los archivos reales entregados del producto).

---

## 2. Regla de Comunicación Cerrada (Solo del Tester 01 al Tester 25)

1. **Canal unidireccional interno**:
   - El **Escuadrón A** (Testers 01–05) entrega sus notas al **Escuadrón B** (Testers 06–10).
   - El **Escuadrón B** pasa su acta al **Escuadrón C** (Testers 11–15).
   - El **Escuadrón C** pasa su acta al **Escuadrón D** (Testers 16–20).
   - El **Escuadrón D** pasa su acta al **Escuadrón E** (Testers 21–25).
   - El **Tester 25 (Juez Supremo)** consolida las actas del 01 al 24 y emite `workspace/ZERO_VERDICT.md`.
2. **Prohibición hacia el exterior**:
   - Ningún Tester puede hacer preguntas al Director General ni a las 25 Unidades Constructoras durante la auditoría.
   - Si algo está ambiguo o incompleto en `workspace/MASTER_SPEC.md`, el Tester afectado no pide explicaciones: **lo reporta directamente como falla o vacío documental**.

---

## 3. Clasificación de Hallazgos

Cada Tester clasifica cualquier problema encontrado en uno de tres niveles:

- **Bloqueante (`CRÍTICO`)**: Impide aprobar (`NO-GO`). Incluye contradicciones graves, ausencia de medidas de seguridad o privacidad básicas, flujos incompletos, costos sin límite, dependencias incompatibles o funciones imposibles con los recursos declarados.
- **Advertencia (`IMPORTANTE`)**: No impide avanzar si el Arquitecto Humano acepta el riesgo o pide ajuste menor, pero debe quedar visible con claridad.
- **Mejora (`SUGERENCIA`)**: Recomendación práctica para simplificar, ahorrar dinero o mejorar la experiencia de uso.

---

## 4. Criterio Objetivo del Veredicto (`GO` vs `NO-GO`)

El **Juez Tester 25** aplica esta regla matemática sin excepciones:

- **`GO`**: Únicamente cuando los **25 Testers** registran **0 hallazgos Bloqueantes (`CRÍTICO`)** en todos los escuadrones (A, B, C, D y E).
- **`NO-GO`**: En cuanto exista **1 o más hallazgos Bloqueantes (`CRÍTICO`)** en cualquiera de los 25 Testers.

---

## 5. Parada Obligatoria y Entrega al Arquitecto Humano

1. El Juez Tester 25 escribe el reporte completo en `workspace/ZERO_VERDICT.md`, comenzando por un resumen muy sencillo para que una persona que no sabe programar entienda qué está bien y qué falla.
2. En el instante en que se guarda `workspace/ZERO_VERDICT.md`, **toda actividad automática termina**.
3. El sistema espera en silencio hasta que el **Arquitecto Humano** revise el veredicto y decida si corregir el plano (`NO-GO`) o autorizar `/zercam-build`.
