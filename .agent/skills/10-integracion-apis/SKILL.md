---
name: zercam-10-integracion-apis
description: Conecta tu aplicación con servicios externos (mapas, mensajería, correo, calendarios o herramientas externas) mediante puentes seguros.
---

# Skill 10 — Conexión con Servicios Externos (Integraciones)

## Qué hace esta habilidad en palabras sencillas
Tiende puentes seguros entre tu aplicación y otros servicios útiles del mundo exterior, como enviar correos, mandar avisos de WhatsApp o Telegram, leer mapas, consultar calendarios o conectarse con herramientas de inteligencia artificial.

## Cuándo se usa
- Cuando tu aplicación necesita enviar o recibir información de plataformas externas ya existentes.

## Unidad y Plugin vinculados
- **Especialista**: Integrador de Conexiones (`agente-10-integracion-apis`)
- **Plugin**: `plugin-10` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub, Hugging Face y Gitee

## Pasos de trabajo
1. **Revisar qué servicio externo se necesita**: Confirmar si existe una conexión oficial gratuita o económica antes de crear adaptadores complejos.
2. **Verificar límites y tiempos de espera**: Saber cuántas consultas permite el servicio por minuto y poner un tiempo máximo de espera para que tu app no se quede colgada.
3. **Proteger las llaves de acceso**: Guardar contraseñas y claves de conexión en variables seguras del servidor, jamás visibles en el código público.
4. **Preparar plan B ante caídas**: Si el servicio externo no responde, reintentar con moderación o mostrar un aviso amable al usuario sin perder sus datos.
5. **Registrar la integración en el plano**: Anotar en `workspace/MASTER_SPEC.md` cada servicio conectado, qué datos envía y qué costo tiene.

## Entregables
- Conectores probados con manejo de fallos y tiempos límite.
- Lista clara de claves necesarias para que el Arquitecto Humano las configure fácilmente.

## Criterios de calidad
- Si un servicio externo falla, el resto de la aplicación sigue funcionando con normalidad.
- Nunca se envían más datos privados de los estrictamente necesarios al servicio externo.
