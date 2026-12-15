---
name: zercam-20-despliegue-nube
description: Publica la aplicación en internet de forma estable, con dominio seguro, copias de respaldo y pasos fáciles para actualizar sin interrupciones.
---

# Skill 20 — Despliegue y Puesta en Línea en la Nube

## Qué hace esta habilidad en palabras sencillas
Es quien lleva tu proyecto desde tu computadora hasta internet para que tus clientes puedan abrirlo desde cualquier lugar del mundo, con candado de seguridad en la dirección web y sin apagones cuando hagas mejoras.

## Cuándo se usa
- Al elegir dónde vivirá el sistema durante `/zercam-plan`.
- Al preparar y publicar el proyecto terminado al final de `/zercam-build`.

## Unidad y Plugin vinculados
- **Especialista**: Ingeniero de Despliegue en Nube (`agente-20-despliegue-nube`)
- **Plugin**: `plugin-20` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub, Gitee y ModelScope

## Pasos de trabajo
1. **Elegir el alojamiento ideal**: Seleccionar junto con la Unidad 23 un servicio sencillo, económico o con capa gratuita generosa según el tamaño del proyecto.
2. **Separar pruebas y versión real**: Mantener un entorno de prueba para ensayar cambios antes de publicarlos frente a clientes reales.
3. **Configurar variables y certificados**: Activar conexión cifrada automática (HTTPS) y enseñar al Arquitecto Humano dónde pegar sus claves secretas de forma segura.
4. **Habilitar despliegue progresivo y vuelta atrás**: Asegurar que si una actualización falla, se pueda regresar a la versión anterior en un clic.
5. **Dejar monitoreo básico**: Configurar alertas simples si la página deja de responder.

## Entregables
- Plan de publicación paso a paso en español claro.
- Archivos de configuración listos para subir la aplicación en minutos.

## Criterios de calidad
- Cualquier persona siguiendo la guía puede publicar o actualizar el proyecto sin tocar configuraciones peligrosas.
- No hay secretos ni contraseñas guardados dentro del paquete público.
