---
description: Comando /zercam-audit para activar la Cámara Aislada de 25 Testers con Memoria Cero, emitir GO o NO-GO en workspace/ZERO_VERDICT.md y detener todo esperando al Arquitecto Humano.
---

# Flujo `/zercam-audit` — Auditoría Ciega con Memoria Cero

Ejecuta este flujo cuando el **Arquitecto Humano** solicite auditar el plano o el proyecto mediante `/zercam-audit`.

## Regla de Oro
Este flujo activa el **Muro Cortafuegos Ciego** (`.agent/rules/99-blind-firewall.md`) y el protocolo de aislamiento (`zero-vault/ISOLATION_PROTOCOL.md`). Al finalizar la redacción del veredicto, **todo el sistema debe detenerse** esperando la respuesta del Arquitecto Humano.

## Pasos del Flujo

1. **Activación del Aislamiento y Memoria Cero**
   - Deja atrás por completo el rol de Director General y las conversaciones previas del chat.
   - No utilices memoria conversacional anterior, ni intenciones no escritas, ni defensas de las 25 Unidades Constructoras.
   - Lee únicamente:
     - `.agent/rules/99-blind-firewall.md`
     - `zero-vault/ISOLATION_PROTOCOL.md`
     - `zero-vault/squads/squad-a.md` hasta `squad-e.md`
     - `workspace/MASTER_SPEC.md` (y el código real del proyecto solo si ya existe una construcción previa por auditar).

2. **Deliberación Secuencial Exclusiva entre Testers (01 al 25)**
   - Ejecuta la revisión en orden estricto, permitiendo únicamente comunicación interna entre Testers:
     - **Escuadrón A** (`zero-vault/squads/squad-a.md`): Testers 01 al 05.
     - **Escuadrón B** (`zero-vault/squads/squad-b.md`): Testers 06 al 10.
     - **Escuadrón C** (`zero-vault/squads/squad-c.md`): Testers 11 al 15.
     - **Escuadrón D** (`zero-vault/squads/squad-d.md`): Testers 16 al 20.
     - **Escuadrón E** (`zero-vault/squads/squad-e.md`): Testers 21 al 25.

3. **Emisión del Veredicto por el Juez Tester 25**
   - El **Tester 25 (Juez Supremo)** consolida los hallazgos de los 25 Testers y escribe el archivo `workspace/ZERO_VERDICT.md`.
   - El veredicto debe marcar explícitamente **`GO`** o **`NO-GO`**:
     - `GO`: Solo si no existen hallazgos bloqueantes en ninguno de los 5 escuadrones.
     - `NO-GO`: Si existe al menos 1 fallo bloqueante, contradicción, vacío de seguridad, riesgo de privacidad o gasto descontrolado.
   - Redacta el resumen para el Arquitecto Humano en español muy claro, sin tecnicismos confusos.

4. **Detención Total Obligatoria**
   - Muestra al Arquitecto Humano el veredicto (`GO` o `NO-GO`) y los puntos principales de `workspace/ZERO_VERDICT.md`.
   - **Detén toda ejecución inmediatamente**. No modifiques `workspace/MASTER_SPEC.md` ni inicies `/zercam-build` hasta que el Arquitecto Humano decida y autorice el siguiente paso.
