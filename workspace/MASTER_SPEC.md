# `MASTER_SPEC.md` — Plano Maestro del Proyecto (ZERCAM-25)

> **Estado del plano**: `[ ] Borrador en planificación` · `[ ] Listo para /zercam-audit` · `[ ] Aprobado por el Arquitecto Humano`  
> **Regla**: Este documento es la única fuente de verdad que leerán los 25 Testers con Memoria Cero. Todo lo importante debe quedar escrito aquí con claridad y sin dejar campos vacíos.

---

## 1. Datos Generales del Proyecto
- **Nombre del proyecto**: _(Completar)_
- **Arquitecto Humano (Dueño)**: _(Completar)_
- **Fecha de creación / actualización**: _(Completar)_
- **Tipo de producto**: _(Sitio web / Aplicación web / Aplicación móvil / Herramienta interna / Otro)_
- **Idioma principal e idiomas adicionales**: _(Completar)_

---

## 2. Tu Idea en Palabras Sencillas
_(Explicar en 1 o 2 párrafos cotidianos qué hace la aplicación, qué problema resuelve y cómo cambia el día a día de quien la usa.)_

---

## 3. Quiénes la Usarán y Qué Puede Hacer Cada Uno
| Tipo de persona (Rol) | Qué necesita lograr | Qué tiene permitido hacer | Qué NO debe poder hacer |
| :--- | :--- | :--- | :--- |
| Visitante | _(Completar)_ | _(Completar)_ | _(Completar)_ |
| Usuario / Cliente | _(Completar)_ | _(Completar)_ | _(Completar)_ |
| Administrador / Dueño | _(Completar)_ | _(Completar)_ | _(Completar)_ |

---

## 4. Funciones Principales Paso a Paso
_(Describir de principio a fin cada recorrido importante, incluyendo qué pasa si el usuario comete un error, cancela o deja un campo vacío.)_

1. **Función 1**: _(Completar)_
2. **Función 2**: _(Completar)_
3. **Función 3**: _(Completar)_

---

## 5. Pantallas, Diseño Visual y Facilidad de Uso
- **Estilo visual elegido (colores, tono, orden)**: _(Completar)_
- **Lista de pantallas principales**:
  1. _(Pantalla de inicio / bienvenida)_
  2. _(Pantallas operativas)_
  3. _(Panel del dueño o configuración)_
- **Estados previstos**: _(Qué ve el usuario cuando está cargando, cuando aún no hay registros y cuando ocurre un fallo)_
- **Dispositivos prioritarios**: _(Teléfonos, tabletas, computadoras)_

---

## 6. Arquitectura y Herramientas Abiertas Seleccionadas
_(Indicar cómo se dividen las piezas y qué soluciones abiertas de GitHub, Hugging Face, Gitee y ModelScope se usarán.)_

| Pieza del sistema | Qué hace en palabras sencillas | Herramienta / Modelo elegido | Plataforma origen | Licencia |
| :--- | :--- | :--- | :--- | :--- |
| Interfaz visual | _(Completar)_ | _(Completar)_ | _(GitHub / Gitee)_ | _(MIT / Apache 2.0 / etc.)_ |
| Motor interno | _(Completar)_ | _(Completar)_ | _(GitHub / Gitee)_ | _(Completar)_ |
| Almacenamiento | _(Completar)_ | _(Completar)_ | _(GitHub / Gitee)_ | _(Completar)_ |
| Inteligencia Artificial (si aplica) | _(Completar)_ | _(Completar)_ | _(Hugging Face / ModelScope / No aplica)_ | _(Completar)_ |

- **Plan B / Respaldo técnico** (en especial para modelos de IA o servicios externos): _(Completar)_

---

## 7. Datos, Privacidad y Cuentas de Usuario
- **Qué datos se guardan y dónde**: _(Completar)_
- **Política de dato mínimo y consentimiento**: _(Completar)_
- **Cómo se recupera la cuenta si alguien olvida su contraseña**: _(Completar)_
- **Cómo puede el usuario descargar o borrar su cuenta y sus archivos**: _(Completar)_
- **Estrategia de copias de respaldo**: _(Completar)_

---

## 8. Seguridad, Pagos y Conexiones Externas
- **Medidas de seguridad en el servidor**: _(Validación de datos, permisos por rol, protección de claves secretas, límites contra abuso)_
- **Pagos y cobros** (indicar explícitamente si **NO aplica** o detallar pasarela, confirmación en servidor, anti-doble cobro y reembolsos): _(Completar)_
- **Servicios externos conectados** (correo, mensajería, mapas, etc.): _(Completar)_

---

## 9. Velocidad, Multimedia, Modo Sin Internet e Idiomas
- **Presupuesto de velocidad y paginación**: _(Completar)_
- **Audio, voz, imagen y video** (indicar límites de peso/duración o si **NO aplica**): _(Completar)_
- **Modo sin internet** (indicar si **NO aplica** o cómo guarda datos locales y evita duplicados al reconectar): _(Completar)_
- **Monedas, fechas y zonas horarias**: _(Completar)_

---

## 10. Costos Mensuales Estimados y Límites de Ahorro
- **Presupuesto máximo aprobado por el Arquitecto Humano**: _(Completar)_
- **Estimación transparente**:
  - Con 10 usuarios/mes: _(Completar)_
  - Con 100 usuarios/mes: _(Completar)_
  - Con 1,000 usuarios/mes: _(Completar)_
- **Frenos automáticos contra gastos sorpresa**: _(Completar)_

---

## 11. Publicación, Tiendas y Manual de Uso
- **Dónde se publicará en internet (entorno de pruebas y entorno real)**: _(Completar)_
- **Plan de vuelta atrás si una actualización falla**: _(Completar)_
- **Tiendas de aplicaciones móviles** (indicar si **NO aplica** o detallar cumplimiento de requisitos): _(Completar)_
- **Documentación que se entregará al Arquitecto Humano**: _(Manual paso a paso sin tecnicismos, guía de claves y primeros auxilios)_

---

## 12. Criterios de Aceptación (Cómo sabremos que quedó perfecto)
1. _(Criterio verificable 1)_
2. _(Criterio verificable 2)_
3. _(Criterio verificable 3)_
