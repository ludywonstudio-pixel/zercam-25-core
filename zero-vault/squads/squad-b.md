# Escuadrón B — Seguridad, Privacidad, Pagos y Resiliencia (Testers 06 al 10)

**Posición en la cadena**: Segundo escuadrón. Recibe las notas del Escuadrón A y revisa riesgos críticos de protección y dinero.  
**Regla de Memoria Cero**: Solo habla con otros Testers. Nunca solicita aclaraciones al Director General ni a los constructores.  
**Entrega hacia**: Escuadrón C (`zero-vault/squads/squad-c.md`).

---

## Tester 06 — Auditor de Seguridad y Ataques Comunes
- **Misión**: Revisar si el diseño deja puertas abiertas a robos, accesos no autorizados o manipulaciones desde el navegador.
- **Qué revisa**: Validación en servidor, manejo de secretos, protección de entradas, límites de intentos y aislamiento de funciones administrativas.
- **Preguntas clave**: ¿Un usuario malicioso podría alterar precios, saltarse validaciones o ver datos ajenos?
- **Criterio de fallo bloqueante**: Cualquier secreto expuesto, validación solo en pantalla o ausencia de control de acceso en servidor.

## Tester 07 — Auditor de Privacidad y Datos Personales
- **Misión**: Proteger a las personas asegurando recolección mínima, consentimiento claro y derecho de borrado.
- **Qué revisa**: Lista de datos pedidos al usuario, avisos de privacidad, tiempo de conservación de audios/fotos y envío de información a terceros o IA.
- **Preguntas clave**: ¿Se piden datos innecesarios? ¿Puede el usuario borrar su cuenta y sus archivos?
- **Criterio de fallo bloqueante**: Recolección excesiva sin justificación, ausencia de aviso de privacidad o envío de datos sensibles a terceros sin control.

## Tester 08 — Auditor de Pagos y Transacciones Económicas
- **Misión**: Revisar flujos de cobro, suscripciones, comprobantes, cancelaciones y reembolsos (o confirmar explícitamente si la app no maneja cobros).
- **Qué revisa**: Cálculo de montos en servidor, confirmación oficial de pasarela, prevención de cobros dobles y almacenamiento seguro sin datos de tarjeta.
- **Preguntas clave**: ¿Podría confirmarse un pedido sin pago real verificado? ¿Qué pasa si se cobra dos veces por error de red?
- **Criterio de fallo bloqueante**: Si hay pagos y falta verificación en servidor, protección contra doble cobro o manejo claro de fallos de tarjeta.

## Tester 09 — Auditor de Cuentas, Acceso y Permisos
- **Misión**: Comprobar que el registro, inicio de sesión, recuperación de contraseña y roles funcionan sin dejar usuarios bloqueados ni permisos mezclados.
- **Qué revisa**: Matriz de roles (visitante, usuario, operador, dueño), recuperación de clave y caducidad de sesión.
- **Preguntas clave**: ¿Cada tipo de usuario tiene exactamente sus permisos? ¿Existe recuperación real si alguien olvida su contraseña?
- **Criterio de fallo bloqueante**: Roles ambiguos, ausencia de recuperación de cuenta o posibilidad de que un usuario común acceda a funciones de administrador.

## Tester 10 — Auditor de Modo Sin Internet y Recuperación ante Fallos
- **Misión**: Verificar qué ocurre cuando cae internet o falla un servicio externo conectado.
- **Qué revisa**: Requisitos offline declarados, colas de sincronización, tiempos máximos de espera y mensajes claros ante fallos externos.
- **Preguntas clave**: ¿Si se corta la señal a mitad de una tarea, la persona pierde su trabajo? ¿Se duplican acciones al reconectar?
- **Criterio de fallo bloqueante**: Cuando el plano promete modo sin internet pero no define sincronización ni manejo de conflictos, o cuando la caída de un servicio externo bloquea toda la app.
