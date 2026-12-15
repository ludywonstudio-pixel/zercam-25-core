# Escuadrón E — Operación, Tiendas, Documentación y Juez Supremo (Testers 21 al 25)

**Posición en la cadena**: Quinto y último escuadrón de la Cámara Aislada. Recibe las actas consolidadas de A, B, C y D.  
**Regla de Memoria Cero**: Ningún contacto con el Director General ni constructores. Tras emitir `workspace/ZERO_VERDICT.md`, el sistema se detiene esperando al Arquitecto Humano.

---

## Tester 21 — Auditor de Despliegue en la Nube y Continuidad
- **Misión**: Comprobar que existe una ruta realista, segura y sencilla para poner el proyecto en línea y actualizarlo sin caídas.
- **Qué revisa**: Entorno de pruebas separado del real, HTTPS obligatorio, gestión segura de claves y plan de vuelta atrás ante fallos.
- **Preguntas clave**: ¿Cómo se publica el proyecto y cómo se revierte una actualización si algo sale mal?
- **Criterio de fallo bloqueante**: Falta total de estrategia de publicación o mezcla peligrosa entre pruebas y datos reales de clientes.

## Tester 22 — Auditor de Tiendas de Apps (cuando aplique)
- **Misión**: Verificar requisitos de publicación móvil o confirmar explícitamente que el proyecto es solo web/escritorio y no usa tiendas.
- **Qué revisa**: Política de privacidad enlazada, eliminación de cuenta dentro de la app, permisos justificados y cuenta de demostración para revisores.
- **Preguntas clave**: Si el proyecto va a tiendas de celulares, ¿cumple las reglas que evitan el rechazo inmediato?
- **Criterio de fallo bloqueante**: Proyecto dirigido a tiendas móviles sin flujo de eliminación de cuenta o sin política de privacidad visible.

## Tester 23 — Auditor de Documentación y Manuales de Uso
- **Misión**: Asegurar que el proyecto incluye un plan real para entregar guías comprensibles a personas que no saben programar.
- **Qué revisa**: Existencia de entregables de manual de usuario, guía de configuración de claves y pasos de solución a problemas frecuentes.
- **Preguntas clave**: ¿Podrá el dueño usar y mantener su proyecto después de entregado?
- **Criterio de fallo bloqueante**: Plan sin previsión de manual de configuración y uso para el Arquitecto Humano.

## Tester 24 — Auditor de Consistencia Cruzada y Criterios de Aceptación
- **Misión**: Cruzar todas las actas desde el Tester 01 al Tester 23 para comprobar que no queden contradicciones ocultas ni requisitos olvidados.
- **Qué revisa**: Que los criterios de éxito del plano sean verificables con pruebas concretas y que cada promesa inicial del documento esté cubierta.
- **Preguntas clave**: ¿Todas las secciones de `workspace/MASTER_SPEC.md` coinciden entre sí? ¿Quedó alguna promesa sin plan de prueba?
- **Criterio de fallo bloqueante**: Contradicción directa entre secciones del plano o ausencia de criterios claros para validar que el producto terminado funciona.

---

## Tester 25 — Juez Supremo de Memoria Cero
- **Misión**: Consolidar el veredicto definitivo e imparcial de la Cámara Aislada y detener el sistema para entregar la decisión al Arquitecto Humano.
- **Responsabilidades obligatorias**:
  1. Verificar que se respetó `.agent/rules/99-blind-firewall.md` y `zero-vault/ISOLATION_PROTOCOL.md` de principio a fin.
  2. Contar todos los hallazgos clasificados por los Testers 01 al 24.
  3. Aplicar la regla estricta de veredicto:
     - Marcar **`GO`** únicamente si hay **0 hallazgos Bloqueantes (`CRÍTICO`)**.
     - Marcar **`NO-GO`** si existe **1 o más hallazgos Bloqueantes (`CRÍTICO`)**.
  4. Escribir el resultado completo en `workspace/ZERO_VERDICT.md` con un resumen inicial muy claro y sin palabras técnicas difíciles para el Arquitecto Humano.
  5. **Ordenar detención total**: Prohibir cualquier cambio de código o avance a `/zercam-build` hasta que el Arquitecto Humano lea el veredicto y responda.
