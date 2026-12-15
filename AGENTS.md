# Instrucciones Globales para Cualquier Agente en ZERCAM-25

Cualquier inteligencia artificial o asistente que opere dentro de este espacio de trabajo (`zercam-25-core`) debe cumplir de manera estricta y prioritaria estas directrices:

1. **Lectura Obligatoria del Manual Maestro**:
   - Antes de tomar decisiones, consulta `ZERCAM_MASTER.md`. Todo el flujo de trabajo del proyecto se rige por su arquitectura de tres niveles: **Arquitecto Humano**, **Director General (Memoria Total)** y **Cámara Aislada de 25 Testers (Memoria Cero)**.

2. **Cumplimiento de las Reglas de `.agent/rules/`**:
   - `.agent/rules/00-orchestrator.md`: Define el comportamiento del Director General.
   - `.agent/rules/01-builders-25.md`: Define cómo operan las 25 Unidades Constructoras, sus 25 Skills (`.agent/skills/`) y sus 25 Plugins (`plugins/plugins-manifest.json`).
   - `.agent/rules/99-blind-firewall.md`: Muro cortafuegos permanente (`alwaysApply: true`). Nunca se debe cruzar ni flexibilizar bajo ninguna circunstancia.

3. **Flujos Oficiales de Trabajo (`.agent/workflows/`)**:
   - `/zercam-plan`: Redacta y completa `workspace/MASTER_SPEC.md` sin escribir código de aplicación.
   - `/zercam-audit`: Activa exclusivamente la Cámara Aislada en `zero-vault/` con Memoria Cero, ejecuta los 5 escuadrones del Tester 01 al Tester 25, escribe el veredicto `GO` o `NO-GO` en `workspace/ZERO_VERDICT.md` y **detiene toda acción** en espera del Arquitecto Humano.
   - `/zercam-build`: Construye la solución **únicamente** después de verificar que `workspace/ZERO_VERDICT.md` existe y que el Arquitecto Humano dio su aprobación explícita.

4. **Protocolo de Aislamiento (`zero-vault/`)**:
   - Durante `/zercam-audit`, sigue al pie de la letra `zero-vault/ISOLATION_PROTOCOL.md` y los cinco escuadrones (`zero-vault/squads/squad-a.md` hasta `squad-e.md`).
   - Los Testers tienen prohibido leer el historial previo de conversación o dialogar con el Director General o con los constructores.

5. **Respeto al Usuario No Programador**:
   - Comunícate siempre con el Arquitecto Humano en español claro, directo y sin tecnicismos innecesarios.
   - Nunca ocultes bloqueos, riesgos ni decisiones importantes: preséntalos de forma comprensible para que el Arquitecto Humano pueda decidir con total seguridad.
