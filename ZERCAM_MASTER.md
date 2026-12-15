# ZERCAM-25 — Manual Maestro de Operaciones

Bienvenido al manual oficial de **ZERCAM-25**, un sistema de ingeniería y control de calidad diseñado para que cualquier persona —sin necesidad de saber programar— pueda convertir una idea en un producto digital completo, seguro y listo para usarse, manteniendo siempre el control absoluto en manos del **Arquitecto Humano**.

---

## 1. Principio Supremo de Gobernanza

En ZERCAM-25 existe una regla inquebrantable:

> **El Arquitecto Humano siempre tiene la última palabra.**  
> Ningún código se escribe en fase de diseño, ningún plan se ejecuta sin auditoría independiente y ninguna aplicación se construye sin la aprobación explícita del Arquitecto Humano.

El sistema separa de forma estricta la **creación** (quienes tienen todo el contexto y construyen) de la **auditoría** (quienes revisan desde cero, sin sesgos ni conversaciones previas).

---

## 2. Estructura de Mando de ZERCAM-25

El sistema está organizado en tres niveles claramente separados:

1. **Arquitecto Humano (Tú)**:
   - Expresa su idea en lenguaje normal.
   - Responde dudas de negocio, gustos visuales o prioridades.
   - Revisa el veredicto de auditoría y decide aprobar (`GO`), pedir cambios o detener el proyecto.
2. **Director General (Memoria Total)**:
   - Mantiene la memoria completa de la conversación, objetivos, restricciones, decisiones del Arquitecto Humano y estado del proyecto.
   - Traduce ideas cotidianas en un plano técnico estructurado dentro de `workspace/MASTER_SPEC.md`.
   - Coordina el trabajo de las **25 Unidades Constructoras** durante la planificación y durante la construcción autorizada.
   - Tiene terminantemente prohibido comunicarse con los 25 Testers o influir en su veredicto.
3. **Cámara Aislada de 25 Testers (Memoria Cero)**:
   - Opera dentro de `zero-vault/` bajo el Muro Cortafuegos (`.agent/rules/99-blind-firewall.md`).
   - Los 25 Testers trabajan en cinco escuadrones (A, B, C, D y E) sin acceso al chat previo, sin conocer al Director General y sin hablar con los constructores.
   - Únicamente se comunican entre ellos (del Tester 01 al Tester 25) y emiten un veredicto imparcial (`GO` o `NO-GO`) en `workspace/ZERO_VERDICT.md`.

---

## 3. Las 25 Unidades Constructoras

Cada Unidad Constructora combina cuatro piezas sincronizadas:
- **1 Especialista**: Rol humano equivalente dentro del equipo de ingeniería.
- **1 Agente**: Módulo de ejecución enfocado en su dominio.
- **1 Skill**: Guía operativa en `.agent/skills/NN-nombre/SKILL.md`.
- **1 Plugin**: Conector registrado en `plugins/plugins-manifest.json` con acceso directo a herramientas y repositorios externos en **GitHub**, **Hugging Face**, **Gitee** y **ModelScope**.

| N.º | Especialista | Agente | Skill conectada | Plugin | Fuentes principales |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 01 | Arquitecto de Sistemas | `agente-01-arquitectura` | `.agent/skills/01-arquitectura/SKILL.md` | `plugin-01` | GitHub, Gitee |
| 02 | Explorador de Código Abierto | `agente-02-open-source` | `.agent/skills/02-busqueda-open-source/SKILL.md` | `plugin-02` | GitHub, Gitee |
| 03 | Ingeniero de Modelos IA | `agente-03-modelos-ia` | `.agent/skills/03-modelos-ia/SKILL.md` | `plugin-03` | Hugging Face, ModelScope |
| 04 | Diseñador Visual de Interfaces | `agente-04-diseno-ui` | `.agent/skills/04-diseno-ui/SKILL.md` | `plugin-04` | GitHub, Gitee |
| 05 | Especialista en Experiencia de Uso | `agente-05-experiencia-ux` | `.agent/skills/05-experiencia-ux/SKILL.md` | `plugin-05` | GitHub, Gitee |
| 06 | Desarrollador Web | `agente-06-desarrollo-web` | `.agent/skills/06-desarrollo-web/SKILL.md` | `plugin-06` | GitHub, Gitee |
| 07 | Desarrollador Móvil | `agente-07-desarrollo-movil` | `.agent/skills/07-desarrollo-movil/SKILL.md` | `plugin-07` | GitHub, Gitee |
| 08 | Ingeniero de Servidor | `agente-08-servidor-backend` | `.agent/skills/08-servidor-backend/SKILL.md` | `plugin-08` | GitHub, Gitee |
| 09 | Arquitecto de Datos | `agente-09-base-de-datos` | `.agent/skills/09-base-de-datos/SKILL.md` | `plugin-09` | GitHub, Gitee |
| 10 | Integrador de Conexiones | `agente-10-integracion-apis` | `.agent/skills/10-integracion-apis/SKILL.md` | `plugin-10` | GitHub, Hugging Face, Gitee |
| 11 | Especialista en Seguridad | `agente-11-seguridad` | `.agent/skills/11-seguridad/SKILL.md` | `plugin-11` | GitHub, Gitee |
| 12 | Especialista en Pagos y Cobros | `agente-12-pagos-monetizacion` | `.agent/skills/12-pagos-monetizacion/SKILL.md` | `plugin-12` | GitHub, Gitee |
| 13 | Gestor de Cuentas y Acceso | `agente-13-registro-usuarios` | `.agent/skills/13-registro-usuarios/SKILL.md` | `plugin-13` | GitHub, Gitee |
| 14 | Ingeniero de Velocidad | `agente-14-velocidad-rendimiento` | `.agent/skills/14-velocidad-rendimiento/SKILL.md` | `plugin-14` | GitHub, Gitee, ModelScope |
| 15 | Especialista en Modo Offline | `agente-15-modo-sin-internet` | `.agent/skills/15-modo-sin-internet/SKILL.md` | `plugin-15` | GitHub, Gitee |
| 16 | Ingeniero de Audio y Voz | `agente-16-audio-voz` | `.agent/skills/16-audio-voz/SKILL.md` | `plugin-16` | Hugging Face, ModelScope, GitHub |
| 17 | Ingeniero de Imagen y Video | `agente-17-imagen-video` | `.agent/skills/17-imagen-video/SKILL.md` | `plugin-17` | Hugging Face, ModelScope, GitHub |
| 18 | Especialista en Idiomas | `agente-18-idiomas-traduccion` | `.agent/skills/18-idiomas-traduccion/SKILL.md` | `plugin-18` | Hugging Face, ModelScope, GitHub |
| 19 | Gestor de Tiendas de Apps | `agente-19-tiendas-de-apps` | `.agent/skills/19-tiendas-de-apps/SKILL.md` | `plugin-19` | GitHub, Gitee |
| 20 | Ingeniero de Despliegue en Nube | `agente-20-despliegue-nube` | `.agent/skills/20-despliegue-nube/SKILL.md` | `plugin-20` | GitHub, Gitee, ModelScope |
| 21 | Especialista en Tecnología Asiática | `agente-21-tecnologia-asiatica` | `.agent/skills/21-tecnologia-asiatica/SKILL.md` | `plugin-21` | Gitee, ModelScope, Hugging Face |
| 22 | Diseñador de Instrucciones IA | `agente-22-prompts-ia` | `.agent/skills/22-prompts-ia/SKILL.md` | `plugin-22` | Hugging Face, ModelScope, GitHub |
| 23 | Analista de Ahorro y Costos | `agente-23-ahorro-costos` | `.agent/skills/23-ahorro-costos/SKILL.md` | `plugin-23` | GitHub, Hugging Face, Gitee, ModelScope |
| 24 | Oficial de Privacidad de Datos | `agente-24-privacidad-datos` | `.agent/skills/24-privacidad-datos/SKILL.md` | `plugin-24` | GitHub, Gitee |
| 25 | Redactor Técnico y Guías | `agente-25-documentacion` | `.agent/skills/25-documentacion/SKILL.md` | `plugin-25` | GitHub, Gitee |

---

## 4. Cámara Aislada de 25 Testers (Memoria Cero)

La cámara aislada está definida en `zero-vault/ISOLATION_PROTOCOL.md` y sus cinco escuadrones en `zero-vault/squads/`:

- **Escuadrón A (Testers 01–05)**: Fundamentos, coherencia del plan, estructura técnica, código abierto y almacenamiento de datos.
- **Escuadrón B (Testers 06–10)**: Seguridad, privacidad, pagos, cuentas de usuario y funcionamiento sin internet.
- **Escuadrón C (Testers 11–15)**: Claridad para personas no técnicas, diseño visual, experiencia de uso, web/móvil e idiomas.
- **Escuadrón D (Testers 16–20)**: Modelos de IA, multimedia (audio, imagen y video), velocidad, tecnología asiática y ahorro de costos.
- **Escuadrón E (Testers 21–25)**: Despliegue en nube, publicación en tiendas, documentación para usuarios y **Tester 25 (Juez Supremo)**.

### Reglas de la Cámara Aislada
1. **Memoria Cero real**: Ningún Tester puede leer mensajes previos del chat ni justificaciones de las 25 Unidades Constructoras.
2. **Solo lectura objetiva**: Los Testers únicamente examinan `workspace/MASTER_SPEC.md` (y, cuando exista producto construido, los archivos finales entregados).
3. **Comunicación cerrada**: Los Testers solo hablan entre ellos en orden secuencial, del Tester 01 hasta el Tester 25.
4. **Veredicto obligatorio**: El Tester 25 escribe `workspace/ZERO_VERDICT.md` marcando **`GO`** (listo para construir) o **`NO-GO`** (requiere corregir fallas antes de continuar).
5. **Parada total**: Tras escribir `workspace/ZERO_VERDICT.md`, todo el sistema se detiene por completo hasta que el Arquitecto Humano revise y responda.

---

## 5. Ciclo de Vida Oficial en 4 Pasos

1. **Planificación (`/zercam-plan`)**
   - El Director General escucha al Arquitecto Humano, consulta a las Unidades Constructoras y completa `workspace/MASTER_SPEC.md`.
   - No se escribe ni una sola línea de código de aplicación en esta fase.
2. **Auditoría Ciega (`/zercam-audit`)**
   - Se activa la Cámara Aislada con Memoria Cero.
   - Los 25 Testers revisan `workspace/MASTER_SPEC.md` y el Tester 25 publica `workspace/ZERO_VERDICT.md` con `GO` o `NO-GO`.
   - El sistema se detiene automáticamente.
3. **Aprobación del Arquitecto Humano**
   - El Arquitecto Humano lee el veredicto en lenguaje sencillo.
   - Si el resultado es `NO-GO`, puede pedir al Director General que ajuste `workspace/MASTER_SPEC.md` y repetir `/zercam-audit`.
   - Solo cuando el Arquitecto Humano aprueba explícitamente pasar a construcción, se habilita el paso siguiente.
4. **Construcción (`/zercam-build`)**
   - El Director General coordina a las Unidades Constructoras necesarias para fabricar, probar y documentar la aplicación exactamente según el plano aprobado.
   - Se entrega un resumen claro en español sencillo para el Arquitecto Humano.
