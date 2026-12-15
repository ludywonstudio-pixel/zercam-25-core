---
name: zercam-15-modo-sin-internet
description: Permite que la aplicación siga funcionando cuando falla o no hay señal de internet y sincronice los cambios al reconectarse.
---

# Skill 15 — Modo Sin Internet (Funcionamiento Offline)

## Qué hace esta habilidad en palabras sencillas
Hace que tu aplicación no se quede inútil si el usuario entra a un sótano, viaja por carretera o se queda sin datos móviles. Guarda temporalmente el trabajo en el propio dispositivo y lo envía automáticamente en cuanto vuelve la conexión.

## Cuándo se usa
- Cuando los usuarios trabajarán en campo, comercios con señal inestable, viajes o cuando la aplicación debe abrir siempre aunque no haya red.

## Unidad y Plugin vinculados
- **Especialista**: Especialista en Modo Offline (`agente-15-modo-sin-internet`)
- **Plugin**: `plugin-15` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Definir qué debe funcionar sin red**: Aclarar en `workspace/MASTER_SPEC.md` qué pantallas se pueden consultar sin internet y qué acciones se pueden guardar en cola.
2. **Guardar copias locales seguras**: Almacenar en el dispositivo las pantallas básicas y los últimos datos necesarios sin guardar secretos sensibles sin protección.
3. **Indicar el estado de conexión**: Mostrar un aviso discreto y claro ("Sin conexión — tus cambios se enviarán al volver la señal").
4. **Resolver choques al sincronizar**: Establecer una regla sencilla por si dos personas editaron lo mismo mientras una estaba desconectada.
5. **Probar desconectando la red**: Verificar en pruebas reales que al cortar el Wi-Fi la app sigue respondiendo y al volver envía los pendientes sin duplicarlos.

## Entregables
- Estrategia de guardado local y sincronización documentada.
- Comportamiento claro frente a cortes de red sin pérdida de datos del usuario.

## Criterios de calidad
- Un corte repentino de internet jamás borra lo que el usuario estaba escribiendo.
- Al reconectarse, los datos pendientes no se envían duplicados.
