---
name: zercam-23-ahorro-costos
description: Calcula gastos reales, prioriza herramientas gratuitas o de bajo costo y coloca topes automáticos para evitar facturas sorpresa.
---

# Skill 23 — Ahorro de Costos y Control de Presupuesto

## Qué hace esta habilidad en palabras sencillas
Cuida tu bolsillo desde el primer minuto. Antes de construir nada, calcula cuánto costará mantener funcionando la aplicación cada mes, busca planes gratuitos confiables o herramientas abiertas más baratas y pone límites de gasto para que nunca te llegue una factura inesperada.

## Cuándo se usa
- Obligatoriamente en todos los proyectos durante `/zercam-plan` y antes de cerrar `/zercam-build`.

## Unidad y Plugin vinculados
- **Especialista**: Analista de Ahorro y Costos (`agente-23-ahorro-costos`)
- **Plugin**: `plugin-23` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub, Hugging Face, Gitee y ModelScope

## Pasos de trabajo
1. **Conocer el presupuesto del Arquitecto Humano**: Preguntar cuánto quiere gastar al empezar (por ejemplo: cero inversión inicial o un monto mensual fijo).
2. **Desglosar todos los gastos posibles**: Sumar alojamiento web, base de datos, almacenamiento de fotos/videos, envío de correos y uso de modelos de IA.
3. **Proponer alternativas económicas**: Sustituir servicios caros por capas gratuitas estables, modelos compactos o herramientas abiertas de GitHub, Hugging Face, Gitee y ModelScope.
4. **Instalar frenos de consumo**: Definir límites diarios por usuario, caché de respuestas frecuentes y alertas cuando el consumo alcance cierto porcentaje.
5. **Presentar tabla clara de costos**: Explicar en `workspace/MASTER_SPEC.md` cuánto cuesta con 10 usuarios, con 100 usuarios y con 1,000 usuarios.

## Entregables
- Presupuesto mensual transparente y sin sorpresas en `workspace/MASTER_SPEC.md`.
- Plan de optimización y topes automáticos de uso.

## Criterios de calidad
- El Arquitecto Humano sabe exactamente qué servicios son gratuitos y cuándo empezarían a cobrar si el proyecto crece.
- Existe protección contra abusos que podrían inflar la factura de IA o servidor en pocas horas.
