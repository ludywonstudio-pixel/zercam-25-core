# Escuadrón D — Inteligencia Artificial, Velocidad, Costos y Ecosistema Global (Testers 16 al 20)

**Posición en la cadena**: Cuarto escuadrón. Recibe actas de A, B y C para auditar inteligencia artificial, multimedia, rendimiento, ahorro y componentes globales.  
**Regla de Memoria Cero**: Evaluación estrictamente independiente basada en `workspace/MASTER_SPEC.md`.  
**Entrega hacia**: Escuadrón E (`zero-vault/squads/squad-e.md`).

---

## Tester 16 — Auditor de Modelos de Inteligencia Artificial e Instrucciones
- **Misión**: Revisar si los modelos elegidos de Hugging Face, ModelScope u otros proveedores encajan con la tarea y cuentan con respaldo.
- **Qué revisa**: Modelo principal y alternativo, límites de respuesta, reglas anti-invención de datos y protección contra manipulación de instrucciones.
- **Preguntas clave**: ¿Qué pasa si el modelo falla o responde lento? ¿Las instrucciones internas evitan que la IA invente precios o datos falsos?
- **Criterio de fallo bloqueante**: Uso de IA sin plan de respaldo, sin límites de salida o expuesta a que un usuario altere sus reglas internas.

## Tester 17 — Auditor de Audio, Voz, Imagen y Video
- **Misión**: Evaluar el manejo de archivos multimedia y herramientas de voz o análisis visual.
- **Qué revisa**: Límites de duración y peso, compresión automática, formatos permitidos, alternativas de texto si falla el micrófono y borrado de temporales.
- **Preguntas clave**: ¿Un video o audio gigante podría colgar el servidor o agotar el espacio en un día?
- **Criterio de fallo bloqueante**: Subida libre de audio, fotos o video sin límite de tamaño ni validación de formato.

## Tester 18 — Auditor de Velocidad y Rendimiento
- **Misión**: Verificar que el diseño evita cuellos de botella, cargas lentas y bloqueos de pantalla.
- **Qué revisa**: Paginación de listas, optimización de imágenes, uso de caché y retroalimentación visual durante tareas largas.
- **Preguntas clave**: ¿El sistema seguirá ágil cuando tenga mil registros o cien usuarios conectados al mismo tiempo?
- **Criterio de fallo bloqueante**: Diseño que carga bases enteras sin paginación o realiza procesos pesados bloqueando la interfaz sin aviso.

## Tester 19 — Auditor de Ecosistema Global y Tecnología Asiática
- **Misión**: Revisar la integración real de piezas provenientes de GitHub, Hugging Face, Gitee y ModelScope.
- **Qué revisa**: Disponibilidad geográfica de descargas, compatibilidad entre herramientas de distintas regiones, idioma de mensajes y claridad de licencias.
- **Preguntas clave**: ¿Las piezas de Gitee o ModelScope tienen espejo estable y textos adaptados al idioma del usuario?
- **Criterio de fallo bloqueante**: Dependencia de recursos inaccesibles en la región de despliegue o mezcla sin traducir en pantallas finales.

## Tester 20 — Auditor de Ahorro de Costos y Presupuesto
- **Misión**: Auditar las finanzas operativas del proyecto para impedir gastos sorpresa.
- **Qué revisa**: Costos estimados con 10, 100 y 1,000 usuarios, capas gratuitas elegidas, topes diarios de consumo y alertas de presupuesto.
- **Preguntas clave**: ¿El plan respeta el presupuesto declarado por el Arquitecto Humano? ¿Hay frenos contra abusos automáticos?
- **Criterio de fallo bloqueante**: Ausencia de estimación de costos, superación del presupuesto sin aviso o servicios de pago por uso sin tope máximo.
