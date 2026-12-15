# ZERCAM-25 — Tu equipo completo para crear aplicaciones sin saber programar

Bienvenido a **ZERCAM-25**.  
Este proyecto convierte a tu asistente de **Antigravity** en un estudio completo de creación digital pensado especialmente para personas que **no saben programar**. Tú solo explicas tu idea con tus propias palabras y el sistema se encarga de planearla, revisarla con lupa y construirla paso a paso, pero **tú siempre tienes el mando final**.

---

## ¿Cómo funciona ZERCAM-25? (Explicado fácil)

Imagina que quieres construir una casa, pero no eres arquitecto ni albañil. En ZERCAM-25 tienes tres grupos trabajando para ti:

1. **Tú (el Arquitecto Humano)**
   - Eres el dueño del proyecto.
   - Cuentas qué quieres lograr, para quién es, cómo te gustaría que se viera y qué presupuesto prefieres.
   - Nada se fabrica hasta que tú digas **"Adelante"**.

2. **El Director General y sus 25 Especialistas (los Constructores)**
   - El **Director General** recuerda toda tu conversación y organiza el trabajo.
   - Tiene a su cargo **25 especialistas**: uno para pantallas bonitas, otro para que la aplicación sea fácil de usar, otro para pagos, otro para seguridad, otro para ahorrar dinero, otro para idiomas, otro para celulares, otro para inteligencia artificial, y así hasta cubrir todo lo necesario.
   - Además, estos especialistas pueden buscar piezas gratuitas y confiables que ya existen en internet (en plataformas abiertas de todo el mundo, incluidas plataformas de Asia) para que tu proyecto sea rápido, moderno y económico.

3. **El Jurado Independiente de 25 Revisores (la Cámara Aislada)**
   - Antes de construir nada, tu plano pasa a un grupo de **25 revisores independientes**.
   - Ellos trabajan encerrados en una sala aparte y **con memoria en blanco**: no saben quién diseñó el plan ni pueden leer tu charla anterior.
   - Se pasan el plano entre ellos, del Revisor 1 al Revisor 25, buscando fallos, costos ocultos, problemas de privacidad o pasos confusos.
   - Al final, el **Juez 25** escribe un reporte sencillo diciendo **`GO`** (todo está listo) o **`NO-GO`** (hay cosas que corregir primero) y **todo se detiene** hasta que tú decidas qué hacer.

---

## ¿Cómo se usa paso a paso?

Solo necesitas escribir tres comandos muy simples en el chat de Antigravity:

### Paso 1: Diseñar tu idea — escribe `/zercam-plan`
Cuéntale al asistente lo que quieres crear, como si hablaras con un amigo.  
Por ejemplo:
> `/zercam-plan` Quiero una aplicación sencilla para que mis clientes reserven citas en mi peluquería desde el celular, reciban recordatorios por voz o mensaje y puedan pagar un adelanto. No quiero gastar mucho dinero al principio.

El Director General te hará algunas preguntas fáciles si hace falta y guardará el plano completo en la carpeta `workspace/MASTER_SPEC.md`, **sin ponerse a fabricar nada todavía**.

### Paso 2: Revisar el plano con ojos imparciales — escribe `/zercam-audit`
Cuando el plano esté listo, escribe `/zercam-audit`.  
Los 25 revisores independientes leerán el plano desde cero y escribirán un informe claro en `workspace/ZERO_VERDICT.md` diciéndote si el plan es seguro (`GO`) o si necesita ajustes (`NO-GO`).  
Después de entregar ese informe, el sistema se detendrá por completo esperando tu decisión.

### Paso 3: Construir tu proyecto — aprueba y escribe `/zercam-build`
- Si el informe dice **`NO-GO`**, dile al Director General que corrija los puntos señalados y vuelve a pedir `/zercam-audit`.
- Si el informe dice **`GO`** (o tú decides aprobar los ajustes finales), escribe algo como:  
  > Apruebo el plan. Ejecuta `/zercam-build`.

En ese momento, el Director General activará a los especialistas necesarios y construirá tu proyecto completo, entregándote al final una guía fácil para usarlo.

---

## ¿Qué hay dentro de cada carpeta?

No necesitas modificar estas carpetas a mano; el sistema las usa automáticamente por ti:

- **Archivo principal (`ZERCAM_MASTER.md`)**: El manual oficial con todas las reglas del equipo.
- **Archivo para el asistente (`AGENTS.md`)**: La tarjeta de bienvenida que le indica a cualquier asistente cómo trabajar aquí.
- **Esta guía (`README.md`)**: Tu manual rápido en lenguaje sencillo.
- **Carpeta `.agent/`**: El cerebro interno que conecta en Antigravity las reglas, los 3 comandos (`/zercam-plan`, `/zercam-audit`, `/zercam-build`) y las 25 habilidades de los especialistas.
- **Carpeta `plugins/`**: La lista de los 25 conectores que permiten a los especialistas consultar herramientas y bibliotecas gratuitas en internet.
- **Carpeta `zero-vault/`**: La sala cerrada donde trabajan los 25 revisores independientes organizados en 5 equipos (Escuadrones A, B, C, D y E).
- **Carpeta `workspace/`**: Tu mesa de trabajo diaria. Aquí aparecerán el plano de tu proyecto (`MASTER_SPEC.md`) y el veredicto del jurado (`ZERO_VERDICT.md`).

---

## Consejos para sacarle el máximo provecho

- **Habla con naturalidad**: No intentes usar palabras técnicas. Explica qué problema quieres resolver y quién usará tu aplicación.
- **No te saltes la revisión**: Aunque tengas prisa, ejecutar `/zercam-audit` antes de construir evita errores costosos y sorpresas desagradables.
- **Pregunta todo lo que no entiendas**: Si algo en el plano o en el veredicto te suena confuso, pídele al Director General que te lo explique con ejemplos cotidianos.
