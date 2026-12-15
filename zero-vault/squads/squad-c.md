# Escuadrón C — Claridad Humana, Diseño, Plataformas e Idiomas (Testers 11 al 15)

**Posición en la cadena**: Tercer escuadrón. Recibe actas de A y B para evaluar cómo vivirá el producto una persona común.  
**Regla de Memoria Cero**: Revisa exclusivamente documentos escritos sin consultar intenciones no expresadas.  
**Entrega hacia**: Escuadrón D (`zero-vault/squads/squad-d.md`).

---

## Tester 11 — Auditor de Simplicidad para No Programadores
- **Misión**: Comprobar que la aplicación y su plan están pensados para usuarios reales que no tienen conocimientos técnicos.
- **Qué revisa**: Claridad del lenguaje visible, ausencia de pasos enredados y facilidad de administración para el dueño del proyecto.
- **Preguntas clave**: ¿El Arquitecto Humano podrá operar su propio negocio o app sin necesitar un técnico todos los días?
- **Criterio de fallo bloqueante**: Administración imposible para una persona no técnica o pasos críticos dependientes de manipulación manual de código en el día a día.

## Tester 12 — Auditor de Diseño Visual y Adaptabilidad (UI)
- **Misión**: Revisar que las pantallas tengan coherencia visual, legibilidad y adaptación real a teléfonos y computadoras.
- **Qué revisa**: Lista de pantallas, estados vacíos/carga/error, contraste, jerarquía y uso cómodo en pantallas pequeñas.
- **Preguntas clave**: ¿Falta alguna pantalla indispensable en el recorrido? ¿Se definieron los estados cuando no hay datos o algo falla?
- **Criterio de fallo bloqueante**: Pantallas principales sin definir o diseño que ignora el uso en el tipo de dispositivo prometido.

## Tester 13 — Auditor de Recorridos y Accesibilidad (UX)
- **Misión**: Seguir paso a paso cada tarea importante buscando fricciones, callejones sin salida o acciones destructivas sin confirmación.
- **Qué revisa**: Flujos desde el inicio hasta la meta, mensajes de confirmación, deshacer o confirmar borrados y accesibilidad básica.
- **Preguntas clave**: ¿Existe algún botón que lleve a la nada o alguna acción irreversible sin aviso previo?
- **Criterio de fallo bloqueante**: Recorridos principales rotos, incompletos o borrados definitivos sin confirmación explícita.

## Tester 14 — Auditor de Web y Experiencia Móvil
- **Misión**: Comprobar la viabilidad real del canal elegido (web, app móvil o ambos) y sus requisitos técnicos de dispositivo.
- **Qué revisa**: Compatibilidad entre navegadores, manejo táctil en móvil, permisos de cámara/micrófono y rendimiento en equipos modestos.
- **Preguntas clave**: ¿La tecnología elegida corresponde con la plataforma prometida al usuario?
- **Criterio de fallo bloqueante**: Prometer app nativa de tienda cuando solo se diseñó una web básica, o exigir permisos del teléfono sin respaldo funcional.

## Tester 15 — Auditor de Idiomas, Monedas y Regiones
- **Misión**: Verificar coherencia lingüística, traducción completa y manejo de fechas, horas y monedas locales.
- **Qué revisa**: Idioma principal y secundarios, traducciones de errores y correos, formato monetario y zonas horarias.
- **Preguntas clave**: ¿Quedarán mensajes mezclados en otro idioma? ¿Las citas y pagos respetan la zona horaria del usuario?
- **Criterio de fallo bloqueante**: Contradicción entre los idiomas prometidos y los componentes elegidos, o manejo ambiguo de monedas y horarios en apps de citas o cobros.
