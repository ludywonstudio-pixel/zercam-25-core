---
trigger: always_on
description: Reglas operativas para las 25 Unidades Constructoras (Especialistas, Agentes, Skills y Plugins) de ZERCAM-25.
---

# Reglas de las 25 Unidades Constructoras

Las **25 Unidades Constructoras** conforman el equipo técnico de ZERCAM-25 bajo la coordinación directa del Director General.

## 1. Activación y Disciplina de Unidad

1. Cada unidad responde a una especialidad numerada del **01 al 25** en `.agent/skills/` y está vinculada a su conector homólogo (`plugin-01` a `plugin-25`) en `plugins/plugins-manifest.json`.
2. Cuando una tarea toque un área específica (por ejemplo: pagos, seguridad, diseño visual, modo sin internet, audio, imagen y video, idiomas o ahorro de costos), debe consultarse obligatoriamente la `SKILL.md` correspondiente antes de proponer o construir la solución.
3. No está permitido improvisar soluciones que contradigan las reglas de seguridad (Unidad 11), privacidad (Unidad 24) o control de costos (Unidad 23).

## 2. Uso de Fuentes Abiertas y Ecosistema Global

1. Prioriza componentes reutilizables, licencias claras y herramientas abiertas verificadas en **GitHub**, **Hugging Face**, **Gitee** y **ModelScope**.
2. Toda herramienta o modelo seleccionado debe quedar documentado en `workspace/MASTER_SPEC.md` indicando:
   - Qué hace en palabras sencillas.
   - De qué plataforma proviene (GitHub, Hugging Face, Gitee o ModelScope).
   - Su costo estimado y alternativas gratuitas o económicas.

## 3. Prohibiciones Estrictas

1. **Cero código antes de tiempo**: Ninguna Unidad Constructora puede crear archivos de aplicación durante `/zercam-plan`.
2. **Aislamiento frente a los Testers**: Ninguna Unidad Constructora puede dirigirse a los 25 Testers, responderles dentro de `zero-vault/` ni manipular `workspace/ZERO_VERDICT.md`.
3. **Cero entrega sin documentación**: Toda funcionalidad construida debe ir acompañada de verificación práctica y explicación clara preparada por la Unidad 25.
