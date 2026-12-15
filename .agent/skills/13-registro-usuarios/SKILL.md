---
name: zercam-13-registro-usuarios
description: Crea el sistema de cuentas, inicio de sesión, recuperación de contraseña y roles de acceso de forma cómoda y segura.
---

# Skill 13 — Registro de Usuarios, Cuentas y Permisos

## Qué hace esta habilidad en palabras sencillas
Es la recepción de tu aplicación. Se encarga de que cada persona pueda crear su cuenta fácilmente, entrar con su correo o código temporal, recuperar su acceso si olvida la clave y ver únicamente las funciones que le corresponden (cliente, empleado o dueño).

## Cuándo se usa
- Cuando la aplicación necesita identificar usuarios, guardar perfiles personales o separar vistas de administrador y cliente.

## Unidad y Plugin vinculados
- **Especialista**: Gestor de Cuentas y Acceso (`agente-13-registro-usuarios`)
- **Plugin**: `plugin-13` en `plugins/plugins-manifest.json`
- **Fuentes principales**: GitHub y Gitee

## Pasos de trabajo
1. **Elegir el acceso más simple**: Decidir si conviene entrar con correo y contraseña, enlace mágico por correo o acceso social, evitando pedir datos innecesarios al registrarse.
2. **Definir roles claros**: Listar qué puede hacer cada tipo de usuario (por ejemplo: visitante, cliente registrado, operador y administrador dueño).
3. **Incluir recuperación de cuenta**: Asegurar desde el inicio un flujo sencillo para restablecer contraseña o cambiar correo sin depender de soporte manual.
4. **Proteger el cierre de sesión**: Permitir cerrar sesión de forma limpia y caducar sesiones inactivas tras un tiempo prudente.
5. **Cuidar mensajes neutros**: Al fallar un inicio de sesión, informar "correo o contraseña incorrectos" sin revelar si ese correo existe en el sistema.

## Entregables
- Flujo de registro, entrada, salida y recuperación de acceso.
- Tabla sencilla de roles y permisos en `workspace/MASTER_SPEC.md`.

## Criterios de calidad
- Nadie queda atrapado fuera de su cuenta si olvida su contraseña.
- Un usuario estándar jamás puede ascenderse a administrador modificando su perfil.
