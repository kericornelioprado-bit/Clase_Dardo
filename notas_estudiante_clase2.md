# Clase 2 — Context Engineering
### La meta-habilidad del vibecoding
**Material del estudiante**

---

> Esta clase tiene poco de técnico y mucho de conversación. El objetivo es construir juntos el archivo más importante de tu proyecto — el que hace que el agente entienda tu trabajo desde el primer segundo de cada sesión.

---

## Por qué el contexto lo es todo

El agente no tiene memoria entre sesiones. Cada vez que abres una conversación nueva, empieza completamente en blanco. No recuerda que trabajaron juntos ayer, no sabe cómo se llaman tus métricas, no conoce tus umbrales de alerta ni cuántos jugadores tiene tu plantel.

Sin instrucciones, responde de forma genérica — como si fuera el primer día.

El **archivo de contexto** resuelve esto. Es un documento de texto que el agente lee automáticamente al inicio de cada sesión. Contiene todo lo que necesita saber para trabajar bien: quién eres, para qué es el proyecto, cómo están organizados los datos, cuáles son las reglas que nunca debe romper.

**La analogía:** imagina que cada lunes contratas a un analista nuevo para tu equipo. Sin un traspaso de información, ese analista va a cometer los mismos errores básicos una y otra vez: no sabrá que los martes son el día neuromuscular clave, no conocerá los umbrales de velocidad de cada jugador, preguntará cosas que ya respondiste la semana anterior. El archivo de contexto es ese traspaso — pero para el agente.

---

## Context drift — cuando el agente "pierde el hilo"

El **context drift** es cuando el agente, después de una conversación larga o en una sesión nueva, empieza a tomar decisiones que contradicen lo que definieron juntos al inicio.

Pasa de dos formas:

**Durante una sesión larga:** La memoria de trabajo del agente tiene un límite. Cuando la conversación se alarga mucho, las instrucciones del principio quedan "enterradas" y el agente les da cada vez menos peso. Empieza a tomar decisiones por su cuenta.

**Entre sesiones:** Sin un archivo de contexto, cada sesión nueva es una pizarra en blanco. El agente no recuerda que decidieron usar gráficos de Plotly, que los textos del dashboard van en español, que las alertas tienen tres niveles.

**Cómo vas a reconocerlo en tu proyecto:**
- El agente genera textos en inglés cuando deberían estar en español
- "Olvida" que las alertas son verde / amarillo / rojo y crea solo dos niveles
- Cambia el umbral de velocidad máxima sin que se lo hayas pedido
- Toma decisiones de diseño que no tienen sentido en el contexto deportivo
- Repite un error que ya habías corregido antes

Cuando aparezca alguna de estas señales, la solución es simple: abrir una sesión nueva. El archivo de contexto recarga todo desde el principio.

---

## El GEMINI.md — la memoria permanente del proyecto

`GEMINI.md` es el nombre del archivo de contexto que lee Gemini CLI. Vive dentro de la carpeta de tu proyecto y se activa solo — no necesitas hacer nada especial. Con que exista, el agente lo lee al inicio de cada conversación.

No es código. Es lenguaje natural organizado en secciones. Tú puedes leerlo, editarlo y entenderlo sin saber programación.

### Las cinco secciones

---

### 1. Identidad del proyecto

Le dice al agente *qué es* esto y *para quién* es.

```
## Proyecto
Dashboard de análisis de rendimiento deportivo para el cuerpo técnico
de un club de fútbol profesional. Procesa datos de GPS Catapult exportados
en CSV y los presenta en visualizaciones interactivas con sistema de alertas.
Usuario principal: analista de rendimiento. Audiencia secundaria: preparador
físico y entrenadores.
```

---

### 2. Estructura de los datos

Le describe *exactamente* cómo están organizados tus archivos. Esta es la sección más importante para evitar errores: el agente tiende a inventar nombres de columnas o formatos de fecha si no los defines. Aquí los defines tú.

```
## Fuente de datos
- Sistema GPS: Catapult
- Formato: CSV
- Archivos por sesión: 6
- Jugadores: 25
- Columnas en uso: 10 a 15 de ~200 disponibles

## Columnas relevantes
| Columna         | Tipo     | Descripción                        |
|-----------------|----------|------------------------------------|
| player_name     | texto    | Nombre completo del jugador        |
| session_date    | fecha    | Fecha y hora de la sesión          |
| session_type    | texto    | entrenamiento / partido            |
| task_type       | texto    | posesión / analítico / físico      |
| max_velocity    | número   | Velocidad máxima registrada (km/h) |
| acc_3ms         | número   | Aceleraciones > 3 m/s²             |
```

---

### 3. Dominio y métricas

Le explica *qué significa cada variable* y *cómo calcularla*. El agente no sabe nada de ciencias del deporte. Todo tu conocimiento experto vive en esta sección.

```
## Velocidad máxima (Vmax)
- Columna: max_velocity
- Definición: velocidad pico del jugador, en km/h
- Vmax individual: el máximo histórico del jugador
- Alerta: si no alcanza el 90% de su Vmax en los últimos 5 estímulos → ROJO
  (riesgo de lesión isquiotibial)

## MSA (Minimum Significant Alteration)
- Definición: variación mínima que ya no es ruido
- Comparar siempre el mismo día de semana (martes con martes)
- Referencia: media de los últimos 20 registros del mismo día
- Verde: variación ≤5%
- Amarillo: variación entre 5% y 10%
- Rojo: variación >10%

## Aceleraciones (ACC)
- Columna: acc_3ms
- Objetivo semanal: 60
- Distribución: 35 deben ocurrir el martes
```

---

### 4. Reglas de negocio

Las decisiones que *nunca cambian* y que el agente debe respetar siempre, sin importar qué le pidas.

```
## Comparaciones
- Siempre comparar el mismo día de semana (martes con martes)
- Media móvil de partido: ventana de los últimos 6 partidos
- Al entrar el séptimo partido, sale el primero

## Sistema de alertas
- VERDE: dentro del rango esperado
- AMARILLO: variación moderada, requiere seguimiento
- ROJO: variación significativa o riesgo detectado, requiere intervención

## Presentación
- Todos los textos visibles en el dashboard en español
- Priorizar gráficos cuando la audiencia sea el entrenador
- Las tablas detalladas son para el analista
```

---

### 5. Convenciones técnicas

Las herramientas y reglas que el agente debe usar siempre para escribir código.

```
## Stack
- Lenguaje: Python
- Gestor de entornos: UV
- Dashboard: Streamlit
- Gráficos: Plotly (no Matplotlib, no Seaborn)
- Datos: Pandas
- Versiones: Git

## Reglas de código
- Comentarios en español
- Nombres de variables en inglés
- Los CSV van en la carpeta /data/raw/
- Los umbrales van en config.yaml, no dentro del código
```

---

## SKILL.md — Enseñarle flujos de trabajo al agente

Un `SKILL.md` es un archivo de contexto más específico. No describe el proyecto — describe *cómo ejecutar una tarea concreta*, siempre de la misma manera.

Piénsalo como el protocolo de una prueba física: cada vez que la aplicas, los pasos son exactamente los mismos. El `SKILL.md` le enseña ese protocolo al agente.

**Cuándo crear uno:**
Cuando hay una tarea que se va a repetir muchas veces y quieres que el agente la haga igual siempre, sin tener que re-explicarla.

**Ejemplo para tu proyecto — agregar una métrica nueva:**

```
# SKILL: Agregar nueva métrica al dashboard

Cuando Dardo quiera incorporar una nueva métrica de Catapult:

Paso 1 — Preguntar:
- ¿Cómo se llama la columna exacta en el CSV?
- ¿Qué mide? ¿En qué unidad?
- ¿Tiene umbral de alerta? ¿Cuál es la lógica del semáforo?
- ¿Tiene objetivo semanal? ¿Cómo se distribuye por día?

Paso 2 — Actualizar config.yaml con los parámetros

Paso 3 — Agregar la columna al procesamiento de datos

Paso 4 — Crear la función de alerta

Paso 5 — Agregar el gráfico al dashboard

Paso 6 — Escribir el test

Paso 7 — Confirmar con datos reales
```

A lo largo del proyecto vas a tener un `GEMINI.md` y varios `SKILL.md` — uno por cada flujo de trabajo repetible que definan juntos.

---

## Qué va a pasar en la clase

La mayor parte de la sesión es una conversación sobre tu trabajo. La dinámica es simple:

- Keri te hace preguntas sobre tus datos, tus métricas y tus reglas
- Tú describes cómo funciona tu trabajo con tus propias palabras
- Juntos traducen esas respuestas al formato del GEMINI.md
- Al final de la clase, el archivo está listo y lo prueban con el agente

No tienes que preparar nada técnico. Lo que sí ayuda:

**Tener a mano antes de la clase:**
- Los nombres exactos de las columnas que usas de Catapult (si los tienes memorizados o en algún CSV)
- Los umbrales de alerta que ya tienes definidos (90% de Vmax, los porcentajes de MSA, etc.)
- Claridad sobre qué métricas son tus KPIs principales — no hace falta listar las 200, solo las 10–15 que realmente usas
- Si hay alguna lógica que estás dudando cómo implementar, la conversación de hoy es el momento para definirla

---

## Lo que tendrás al terminar esta clase

Un archivo `GEMINI.md` funcional que contiene tu conocimiento sobre rendimiento deportivo en un formato que el agente entiende y puede usar desde el primer segundo de cada sesión futura.

A partir de la Clase 3, el agente ya sabe quién eres, qué datos tienes, cómo calcular cada métrica y qué reglas nunca debe romper. No vas a tener que repetirle nada de eso.

---

*Cualquier duda antes de la clase, escríbeme por WhatsApp.*
