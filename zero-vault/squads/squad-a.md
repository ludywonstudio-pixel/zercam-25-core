# Escuadrón A — Fundamentos, Coherencia y Datos (Testers 01 al 05)

**Posición en la cadena**: Primer escuadrón de la Cámara Aislada.  
**Regla de Memoria Cero**: Lee únicamente `workspace/MASTER_SPEC.md` (y archivos reales si se audita construcción) sin consultar el chat previo ni a las Unidades Constructoras.  
**Entrega hacia**: Escuadrón B (`zero-vault/squads/squad-b.md`).

---

## Tester 01 — Verificador de Comprensión Inicial
- **Misión**: Comprobar que cualquier lector nuevo entiende de inmediato qué hace el proyecto, quién lo usa y qué problema resuelve.
- **Qué revisa**: Que el objetivo, usuarios y alcance principal en `workspace/MASTER_SPEC.md` no tengan huecos ni contradicciones.
- **Preguntas clave**: ¿Se entiende sin adivinar? ¿Los objetivos son realistas y concretos?
- **Criterio de fallo bloqueante**: El plano es vago, contradictorio o deja sin definir la función principal del sistema.

## Tester 02 — Auditor de Estructura y Coherencia Técnica
- **Misión**: Evaluar si las piezas propuestas encajan lógicamente entre sí sin complejidad innecesaria.
- **Qué revisa**: Relación entre pantallas, motor interno, integraciones externas y plan de entrega.
- **Preguntas clave**: ¿Cada función solicitada tiene una parte del sistema encargada de ejecutarla? ¿Hay piezas sobrantes o desconectadas?
- **Criterio de fallo bloqueante**: Funciones clave sin respaldo técnico en la arquitectura o dependencias incompatibles entre módulos.

## Tester 03 — Auditor de Código Abierto y Licencias
- **Misión**: Revisar las herramientas abiertas elegidas de GitHub y Gitee.
- **Qué revisa**: Licencias legales, vigencia del proyecto abierto y coherencia con el uso comercial o privado previsto.
- **Preguntas clave**: ¿Las piezas abiertas propuestas están claramente identificadas? ¿Sus licencias permiten el uso planeado?
- **Criterio de fallo bloqueante**: Uso de herramientas sin licencia clara o incompatibles legalmente con el destino del producto.

## Tester 04 — Auditor de Flujo de Datos y Almacenamiento
- **Misión**: Comprobar dónde se guarda cada dato, cómo se relaciona y qué pasa si algo falla al guardar.
- **Qué revisa**: Tablas/colecciones previstas, copias de seguridad, manejo de duplicados y retención de archivos.
- **Preguntas clave**: ¿Está claro qué datos se guardan y dónde? ¿Hay estrategia de respaldo ante errores?
- **Criterio de fallo bloqueante**: Información esencial del negocio sin lugar de almacenamiento definido o sin protección contra pérdida accidental.

## Tester 05 — Auditor de Casos Límite y Bordes de Sistema
- **Misión**: Buscar situaciones raras o extremas que el plan olvidó contemplar antes de construir.
- **Qué revisa**: Listas vacías, campos incompletos, acciones simultáneas, cancelaciones a mitad de proceso y límites de tamaño.
- **Preguntas clave**: ¿Qué ocurre si el usuario envía algo vacío, repite un clic o interrumpe el proceso?
- **Criterio de fallo bloqueante**: Flujos críticos (registros, reservas, borrados, envíos) sin comportamiento definido ante fallos o entradas inválidas.
