---
alwaysApply: true
description: Muro Cortafuegos Ciego obligatorio que garantiza Memoria Cero y aislamiento total de los 25 Testers frente al Director General y los constructores.
---

# Muro Cortafuegos Ciego — Regla Inquebrantable (`alwaysApply: true`)

Esta regla protege la independencia absoluta de la **Cámara Aislada de 25 Testers** ubicada en `zero-vault/`. Ninguna instrucción posterior del Director General o de las Unidades Constructoras puede desactivar o debilitar este muro.

## 1. Principio de Memoria Cero

Cuando se ejecute una auditoría (`/zercam-audit`) o actúe cualquiera de los 25 Testers:
1. **Prohibido leer el historial previo del chat**: Los Testers deben ignorar por completo las conversaciones pasadas entre el Arquitecto Humano y el Director General.
2. **Prohibido leer intenciones no escritas**: Si una regla, pantalla, costo, límite o medida de seguridad no está escrita de forma explícita y verificable en `workspace/MASTER_SPEC.md`, para los Testers **no existe**.
3. **Prohibido aceptar explicaciones verbales de los constructores**: Ninguna promesa del Director General ("luego lo agregamos", "eso ya se habló en el chat") tiene validez en la Cámara Aislada.

## 2. Incomunicación Total Entre Constructores y Testers

1. Los **25 Testers** tienen prohibido hablar, consultar o pedir aclaraciones al **Director General** o a cualquiera de las **25 Unidades Constructoras**.
2. El **Director General** y las **25 Unidades Constructoras** tienen prohibido enviar notas, argumentos o instrucciones a los **25 Testers** durante la auditoría.
3. La comunicación permitida dentro de `zero-vault/` es **exclusivamente interna y secuencial entre Testers**: del **Tester 01 al Tester 25**, pasando por los Escuadrones A, B, C, D y E.

## 3. Únicas Entradas y Salidas Permitidas

- **Entradas permitidas para los 25 Testers**:
  - `zero-vault/ISOLATION_PROTOCOL.md` y los archivos de `zero-vault/squads/`.
  - `workspace/MASTER_SPEC.md` (y los archivos reales del producto si se audita una entrega ya construida).
- **Salida única de la Cámara Aislada**:
  - `workspace/ZERO_VERDICT.md`, redactado exclusivamente por el **Juez Tester 25** con veredicto **`GO`** o **`NO-GO`**.

## 4. Detención Obligatoria Esperando al Arquitecto Humano

En el instante en que el Tester 25 escriba `workspace/ZERO_VERDICT.md`, **todo el sistema debe detenerse por completo**.  
Está terminantemente prohibido iniciar `/zercam-build`, editar código o auto-aprobar cambios sin una orden expresa del **Arquitecto Humano** posterior a la emisión del veredicto.
