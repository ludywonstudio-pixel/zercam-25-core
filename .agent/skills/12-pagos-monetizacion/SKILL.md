---
name: zercam-12-pagos-monetizacion
description: Diseña e integra cobros con tarjeta, transferencias, suscripciones, recibos y reembolsos de forma segura y transparente.
---

# Skill 12 — Pagos, Cobros y Monetización

## Qué hace esta habilidad en palabras sencillas
Permite que tu proyecto cobre dinero de manera legal y confiable (pagos únicos, suscripciones mensuales, adelantos de citas o venta de productos) usando pasarelas reconocidas para que tú nunca tengas que guardar datos bancarios peligrosos.

## Cuándo se usa
- Cuando la aplicación vende productos, servicios, planes de suscripción o cobra reservas.

## Unidad y Plugin vinculados
- **Especialista**: Especialista en Pagos y Cobros (`agente-12-pagos-monetizacion`)
- **Plugin**: `plugin-12` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Definir el modelo de cobro**: Confirmar con el Arquitecto Humano si habrá pago único, suscripción periódica, comisión o prueba gratuita, y en qué países se cobrará.
2. **Elegir pasarela segura**: Usar proveedores confiables (como Stripe, Mercado Pago o PayPal según el país) para que los datos de tarjeta vayan directo al proveedor cifrado.
3. **Confirmar pagos desde el servidor**: Nunca marcar un pedido como pagado solo porque el usuario llegó a una pantalla de "gracias"; esperar siempre la confirmación oficial firmada por la pasarela.
4. **Evitar cobros duplicados**: Usar identificadores únicos por intento de pago por si el cliente toca dos veces el botón o pierde señal.
5. **Contemplar recibos y reembolsos**: Dejar claro qué ocurre si un cliente cancela, falla su tarjeta o solicita devolución.

## Entregables
- Flujo completo de cobro, confirmación y cancelación documentado en `workspace/MASTER_SPEC.md`.
- Modo de pruebas seguro para ensayar pagos ficticios antes de cobrar dinero real.

## Criterios de calidad
- Ningún dato completo de tarjeta bancaria se almacena en la base de datos propia.
- El precio final se calcula siempre en el servidor, nunca confiando en el navegador del usuario.
