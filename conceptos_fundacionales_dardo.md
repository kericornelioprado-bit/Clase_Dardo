# Conceptos Fundacionales — Vibecoding
### Material de lectura previa · Clase 1

> Lee esto antes de nuestra primera sesión. No hace falta memorizar nada — es para que cuando aparezcan estos términos durante la clase, no tengamos que detenernos a explicarlos desde cero. Guárdalo como referencia.

---

## 1. Qué es un modelo de lenguaje (LLM)

Un **modelo de lenguaje** (LLM, por *Large Language Model*) es el motor de IA que está detrás de herramientas como Gemini, ChatGPT o Claude. Es un sistema entrenado con cantidades masivas de texto que aprendió a predecir, con altísima precisión, cuál es la siguiente palabra más probable dado un contexto.

Lo que parece "inteligencia" es, en términos técnicos, una predicción estadística extremadamente sofisticada. Pero la consecuencia práctica es que puede razonar, escribir código, analizar datos y resolver problemas complejos — siempre que le des el contexto correcto.

**Lo más importante que entender:** el modelo no sabe nada de ti ni de tu proyecto por defecto. Todo lo que sabe en una sesión es lo que tú le dices en esa sesión. Esto es lo que hace que el contexto sea tan crítico.

---

## 2. Tokens — La unidad de medida de la IA

Los modelos no procesan palabras ni caracteres: procesan **tokens**. Un token es aproximadamente una sílaba o una palabra corta en inglés. En español, por el largo promedio de las palabras, solemos usar más tokens por idea.

**Regla práctica:**
- 1 token ≈ 0.75 palabras en inglés
- 1 token ≈ 0.6 palabras en español
- 1.000 palabras ≈ 1.300–1.500 tokens

¿Por qué importa? Porque los modelos tienen un **límite de tokens** que pueden procesar por sesión. Este límite define cuánta conversación o cuánto contexto puede cargar al mismo tiempo. Cuando ese límite se acerca, el modelo empieza a olvidar lo que dijiste antes.

Los planes de pago (como Google AI Pro) dan acceso a modelos con ventanas de contexto mucho más grandes. Eso es parte de lo que estás pagando.

---

## 3. La ventana de contexto — La memoria de trabajo del agente

La **ventana de contexto** (*context window*) es todo lo que el agente puede "ver" y recordar en un momento dado. Incluye:

- Las instrucciones que le diste al inicio (el system prompt)
- Todo lo que le dijiste en la conversación actual
- Todo lo que él respondió
- El código que generó
- Los archivos que le pasaste

Piénsalo como la **pizarra táctica de un DT**: todo lo que está en la pizarra, el agente lo tiene en cuenta. Lo que no está, no existe para él.

Cuando la conversación se vuelve muy larga, las partes más antiguas empiezan a salir de la ventana. Ahí es donde aparece el problema del **context rot** (ver sección 5).

---

## 4. El System Prompt — Cómo hablarle al agente con precisión

El **system prompt** es el mensaje inicial que le da al agente su rol y su marco de trabajo antes de que empiece a responder. Es la diferencia entre pedirle algo a alguien que no te conoce y pedírselo a alguien a quien le explicaste exactamente quién eres, qué necesitas y bajo qué reglas trabaja.

Sin un buen system prompt, el agente responde de forma genérica. Con uno bien construido, responde como si llevara meses trabajando contigo.

### La estructura que usamos

```
Tu rol:
Eres un experto en análisis de rendimiento deportivo y visualización de datos.
Trabajas con datos de GPS Catapult y conoces las métricas estándar del deporte
de élite (carga externa, velocidad máxima, aceleraciones, MSA, entre otras).

Contexto:
Estás ayudando a Dardo, analista de rendimiento de un club de fútbol profesional
en Argentina. El equipo compite semanalmente (sábado) y entrena cinco días por
semana. Los datos provienen de 25 jugadores con GPS individual. Los entrenadores
prefieren visualizaciones gráficas sobre tablas de números.

Tu tarea:
Construir un dashboard interactivo que procese CSVs exportados del sistema
Catapult, calcule las métricas definidas, aplique las reglas de alerta
configuradas y presente los resultados en visualizaciones claras y accionables.

Requisitos:
- El código debe estar escrito en Python.
- Usar las librerías pandas, plotly y streamlit.
- No usar inglés en los textos visibles del dashboard.
- Cada función debe incluir un comentario explicando qué hace.
- Las alertas deben seguir el sistema de semáforo: verde, amarillo, rojo.
```

**Por qué esta estructura funciona:**

- **Tu rol** → Define la identidad y la expertise del agente. Evita respuestas genéricas.
- **Contexto** → Le da al agente la información de fondo que necesita para tomar decisiones correctas sin que tengas que repetirla en cada mensaje.
- **Tu tarea** → Define el objetivo concreto de la sesión o del proyecto.
- **Requisitos** → Las reglas no negociables. Lo que siempre debe cumplir, independientemente de lo que le pidas después.

> Nota: Los **requisitos** son opcionales según la complejidad de la tarea. En proyectos simples o conversaciones exploratorias, con rol, contexto y tarea es suficiente.

---

## 5. Context Rot — Cuando el agente empieza a olvidar

El **context rot** (literalmente, "podredumbre del contexto") es la degradación progresiva de la calidad de las respuestas del agente a medida que una conversación se alarga demasiado.

Ocurre por dos razones combinadas:

1. **La ventana de contexto se llena:** Las instrucciones originales y las decisiones tempranas quedan "enterradas" debajo de muchos mensajes y el agente les da menos peso.
2. **Acumulación de ruido:** Correcciones, cambios de dirección, respuestas erróneas y sus correcciones — todo eso se queda en el historial y empieza a contaminar las respuestas siguientes.

**Señales de que ya hay context rot:**
- El agente repite errores que ya habías corregido antes.
- Empieza a contradecirse con decisiones que tomaron juntos al principio.
- Las respuestas se vuelven más genéricas o menos precisas.
- "Olvida" reglas que estaban en el system prompt.

**Cómo manejarlo:**

La solución más efectiva es **iniciar una nueva conversación** y pegar de nuevo el system prompt actualizado. No es un fallo del sistema — es una característica del modelo que hay que aprender a manejar. Los archivos de contexto como `GEMINI.md` existen exactamente para esto: en lugar de reescribir el system prompt desde cero cada vez, el agente lo lee automáticamente al iniciar cada sesión nueva.

> Regla práctica: cuando sientas que el agente "perdió el hilo", no insistas en la misma conversación. Abre una nueva, carga el contexto y continúa.

---

## 6. Iteraciones — El verdadero flujo de trabajo

En vibecoding, rara vez le pides algo al agente y el resultado es perfecto al primer intento. El flujo real es un **ciclo iterativo**:

```
Intención → Especificación → Generación → Revisión → Corrección → Iteración
```

- **Intención:** Sabes lo que quieres lograr. "Necesito una alerta cuando un jugador no alcance el 90% de su velocidad máxima en cinco sesiones consecutivas."
- **Especificación:** Lo traduces en un prompt concreto con el contexto necesario.
- **Generación:** El agente produce código, análisis o una propuesta.
- **Revisión:** Tú evalúas si el resultado hace lo que necesitas. No necesitas entender el código — necesitas entender el comportamiento: ¿la alerta se dispara cuando debe? ¿Los números coinciden con lo que esperas?
- **Corrección:** Si algo está mal, se lo dices en lenguaje natural. "La alerta debería ser sobre los últimos cinco estímulos, no sobre las últimas cinco fechas de calendario."
- **Iteración:** El agente corrige y vuelves a revisar.

**Lo que esto significa en la práctica:** la velocidad no viene de que el agente lo haga perfecto a la primera — viene de que las iteraciones son muy rápidas. Lo que a un programador humano le tomaría días corregir, el agente lo ajusta en segundos.

Tu trabajo como analista es ser el **juez de la lógica de negocio**: tú sabes si 90% de velocidad máxima es el umbral correcto. El agente sabe cómo implementarlo.

---

## 7. Cómo funciona una herramienta de terminal como Gemini CLI

Una **herramienta de terminal** como Gemini CLI o Claude Code no es solo un chat. Es un **agente** que tiene acceso directo a tu computadora y puede actuar sobre ella.

### La diferencia con un chatbot

| ChatGPT / Gemini web | Gemini CLI / Claude Code |
|---|---|
| Solo conversa | Conversa y actúa |
| No toca tu computadora | Lee y escribe archivos en tu computadora |
| No puede ejecutar código | Ejecuta código y ve el resultado |
| No puede crear proyectos | Crea, modifica y organiza proyectos completos |

### El loop interno del agente

Cuando le das una instrucción a Gemini CLI, internamente hace esto:

```
1. Recibe tu instrucción
2. Planifica los pasos necesarios
3. Usa herramientas (lee archivos, escribe código, ejecuta scripts)
4. Observa el resultado de cada herramienta
5. Decide si el resultado es correcto o si necesita ajustar
6. Reporta lo que hizo y te pregunta si continuar
```

Este ciclo se llama **agentic loop** y puede repetirse muchas veces en una sola instrucción tuya. Por eso cuando le dices "construye el pipeline de carga de CSVs", el agente puede generar diez archivos, ejecutarlos, ver que hay un error, corregirlo solo y entregarte el resultado — todo sin que tú intervengas.

### Qué herramientas tiene disponibles

- **Leer archivos:** puede explorar toda la carpeta de tu proyecto
- **Escribir archivos:** crea y modifica código
- **Ejecutar comandos:** corre scripts, instala librerías, lanza el servidor del dashboard
- **Buscar en internet** (según configuración): consulta documentación técnica
- **Leer la salida de errores:** cuando algo falla, lee el error y lo corrige

### Por qué la terminal y no la interfaz web

La interfaz web de Gemini es útil para preguntas y conversaciones. La terminal (Gemini CLI) es necesaria cuando quieres que el agente **construya algo real en tu computadora**. Para tu dashboard, necesitamos la terminal.

---

## 8. Agentes — Qué son y cómo se clasifican

Un **agente de IA** es un sistema que combina un modelo de lenguaje con la capacidad de tomar acciones en el mundo real (leer archivos, llamar APIs, ejecutar código, enviar mensajes).

La diferencia entre un modelo y un agente es simple:
- **Modelo:** responde preguntas
- **Agente:** responde preguntas **y** hace cosas

### Tipos de agentes que vamos a usar

**Coding agents** (agentes de código)
Especializados en construir y mantener software. Leen tu proyecto, escriben código, detectan errores y refactorizan. Gemini CLI y Claude Code son coding agents.
> En tu caso: son los que van a construir el dashboard.

**Doing agents** (agentes de tareas)
No escriben código — ejecutan tareas directamente: buscan información en la web, analizan archivos, generan reportes, llaman a APIs. Anton es un doing agent.
> En tu caso: útiles para análisis exploratorios rápidos o cuando quieras hacerle una pregunta a tus datos sin construir nada.

**Agentes autónomos con memoria**
Tienen persistencia entre sesiones — recuerdan lo que aprendieron, pueden ejecutar tareas programadas (por ejemplo, todos los martes a las 8am) y operar sin supervisión constante.
> En tu caso: relevante más adelante para automatizar reportes automáticos.

---

## 9. Alucinaciones — Cuando el agente inventa

Las **alucinaciones** son respuestas del modelo que suenan completamente correctas pero son falsas o inventadas. Es uno de los problemas más conocidos de los LLMs.

**¿Por qué ocurren?**
El modelo siempre produce la respuesta estadísticamente más probable. A veces, la respuesta más probable es incorrecta — y el modelo la da con la misma confianza que daría una respuesta correcta.

**¿Cómo afecta esto a tu trabajo?**

En tu caso concreto, las alucinaciones más comunes serán:
- Código que parece correcto pero tiene una lógica mal implementada (por ejemplo, que calcule la media móvil sobre el total del historial en lugar de los últimos 6 partidos)
- Nombres de columnas inventados que no existen en tus CSVs reales
- Umbrales o reglas que el agente asume sin que tú se los hayas especificado

**Cómo defenderte:**
- Siempre prueba con datos reales, no con los datos de ejemplo que el agente genera
- Cuando el resultado sea un número o un cálculo, verifica manualmente al menos un caso
- Cuanto más preciso y concreto sea tu prompt, menos espacio tiene el agente para inventar

> Tu ventaja aquí es enorme: tú conoces los datos y la lógica deportiva mejor que nadie. Eres el árbitro de lo que es correcto.

---

## 10. Git — Tu red de seguridad

**Git** es una herramienta que registra el historial de cambios de tu proyecto. Cada vez que el agente hace un cambio significativo, se guarda una "foto" del estado del proyecto en ese momento.

Esto significa que si el agente hace algo mal y rompe algo que funcionaba, puedes volver al estado anterior en segundos — sin perder el trabajo previo.

**La analogía futbolística:** Git es el VAR de tu proyecto. Si algo estuvo mal, revisas y reviertes. No hay decisión irreversible.

En la práctica no necesitas entender Git en profundidad — el agente lo maneja por ti. Lo que sí necesitas entender es que **siempre trabajamos con Git activo**, y eso es lo que hace que ir rápido sea seguro.

> Sin Git: un error del agente puede costar horas de trabajo perdido.
> Con Git: un error del agente cuesta diez segundos en revertir.

---

## 11. GEMINI.md — La memoria permanente del agente

Como vimos en la sección 5, el agente olvida entre sesiones. El archivo `GEMINI.md` es la solución a ese problema.

Es un archivo de texto que vive dentro de tu proyecto y que Gemini CLI lee **automáticamente al inicio de cada conversación**. Funciona como el system prompt permanente de tu proyecto.

Contiene:
- Quién eres y para qué es el proyecto
- La estructura de tus datos (columnas de los CSVs, fuente, formato)
- Las métricas que usas y cómo se calculan
- Las reglas de negocio (umbrales de alerta, lógica de media móvil, etc.)
- Las convenciones del proyecto (librería de gráficos, idioma, estilo)

El resultado: cada vez que abres una sesión nueva con Gemini CLI, el agente ya sabe todo lo que necesita saber. No tienes que repetir el contexto.

> El GEMINI.md es lo primero que construiremos juntos en la Clase 2. Es la pieza más importante de todo el proyecto.

---

## Resumen visual

```
┌─────────────────────────────────────────────────────────┐
│                    CÓMO FUNCIONA TODO                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  GEMINI.md ──► contexto permanente del proyecto         │
│       │                                                 │
│       ▼                                                 │
│  System Prompt ──► rol + contexto + tarea + requisitos  │
│       │                                                 │
│       ▼                                                 │
│  Ventana de contexto ──► todo lo que el agente "ve"     │
│       │                                                 │
│       ▼                                                 │
│  Agentic loop ──► planifica → actúa → observa → ajusta  │
│       │                                                 │
│       ▼                                                 │
│  Iteración ──► tú revisas → corriges → el agente mejora │
│       │                                                 │
│       ▼                                                 │
│  Git ──► cada avance queda guardado, nada se pierde     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

*Si tienes alguna duda antes de la primera clase, escríbeme por WhatsApp.*
