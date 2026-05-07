# Clase 3 — Ingesta de datos: Del CSV al dashboard
### La meta-habilidad del vibecoding
**Material del estudiante**

---

> Esta es la primera clase donde construimos algo real. Al terminar, vas a poder cargar tus CSVs de Catapult y ver los datos de tus jugadores en pantalla. Todo lo que definimos en el GEMINI.md de la clase anterior cobra vida hoy.

---

## Antes de construir: explorar

El instinto natural es pedirle al agente que construya el dashboard de una vez. No lo hagas todavía. Primero hay que dejar que el agente **conozca los datos reales** — no los que describiste en el GEMINI.md, sino los CSVs tal como salen de Catapult.

¿Por qué? Porque siempre hay sorpresas. Columnas que tienen un nombre ligeramente distinto al que recordabas, fechas en un formato inesperado, jugadores con el nombre escrito de dos maneras diferentes. Si el agente empieza a construir sin haber visto los datos reales, va a asumir cosas — y las va a asumir mal.

**La analogía:** es como cuando llega un preparador físico nuevo al club y le das el manual de testeos. Antes de armar el plan de trabajo, lo primero que hace es ver con sus propios ojos cómo están los jugadores. El manual dice una cosa, la realidad puede decir otra.

### Cómo pedirle al agente que explore

No necesitas un prompt técnico. Algo así alcanza:

```
Mirá los CSVs que están en /data/raw/. Antes de escribir código,
decime qué encontrás:
- ¿Cuántos archivos hay?
- ¿Cuántas columnas tiene cada uno?
- ¿Qué formato tienen las fechas?
- ¿Los nombres de los jugadores están escritos siempre igual?
- ¿Hay valores vacíos o cosas raras?

No construyas nada todavía. Solo contame qué ves.
```

Ese "no construyas nada todavía" es clave. Sin esa instrucción, el agente tiende a leer el primer archivo y lanzarse a codear. Vos querés que primero te reporte, y después deciden juntos cómo avanzar.

**Ejemplo de lo que el agente podría reportar:**

```
Encontré 6 archivos CSV en /data/raw/:
- sesion_2025-01-13_manana.csv (25 jugadores, 198 columnas)
- sesion_2025-01-13_tarde.csv (22 jugadores, 198 columnas)
- ...

Observaciones:
- Las fechas están en formato DD/MM/YYYY HH:MM
- El jugador "Martínez, Juan" aparece también como "Martinez, Juan"
  (sin tilde) en 2 archivos
- La columna max_velocity tiene 3 valores vacíos en el archivo de la tarde
- Hay una columna llamada "Unnamed: 0" que parece ser un índice residual
  de la exportación
```

Esa información vale oro. Ahora sabés exactamente qué hay que limpiar antes de construir cualquier cosa.

---

## La estructura del proyecto

Todo proyecto necesita un lugar para cada cosa. Si los archivos quedan desordenados desde el principio, el caos se acumula rápido — y el agente también se confunde.

La estructura que vamos a usar es simple:

```
mi-dashboard/
├── data/
│   └── raw/          ← Acá van los CSVs tal como salen de Catapult
├── src/              ← Acá va el código que genera el agente
├── config.yaml       ← Umbrales, objetivos y parámetros configurables
├── GEMINI.md         ← El archivo de contexto (ya lo tenés de la Clase 2)
└── README.md         ← Descripción general del proyecto
```

**¿Por qué separar los datos crudos?**

Los CSVs originales nunca se modifican. Van siempre en `/data/raw/` y el código los lee de ahí, los limpia y trabaja con la versión limpia en memoria. Si algo sale mal, los originales siguen intactos.

**La analogía:** es como cuando archivás los informes originales del GPS en una carpeta y trabajás con copias. Si algo se corrompe, siempre podés volver al original.

Para armar esta estructura, el prompt puede ser tan simple como:

```
Creá la estructura de carpetas del proyecto según lo que dice el GEMINI.md.
```

El agente ya sabe cómo organizarlo porque lo definiste en la Clase 2. Esa es la gracia del archivo de contexto.

---

## El pipeline de carga — De archivos sueltos a datos listos

Un **pipeline** es simplemente una secuencia de pasos que se ejecutan siempre en el mismo orden. En tu caso:

```
CSV crudo → lectura → limpieza → selección de columnas → datos listos
```

Cada paso resuelve un problema concreto:

### Paso 1 — Lectura

El agente genera código que abre todos los CSVs de la carpeta `/data/raw/` y los combina en una sola tabla. No importa si hay 6 archivos o 60 — el pipeline los procesa todos.

### Paso 2 — Limpieza

Acá se resuelven los problemas que encontró el agente en la exploración:

| Problema | Ejemplo real | Solución |
|---|---|---|
| Nombres inconsistentes | "Martínez, Juan" vs "Martinez, Juan" | Normalizar tildes y formato |
| Fechas en texto | "13/01/2025 09:30" | Convertir a formato fecha real |
| Valores vacíos | `max_velocity` sin dato en 3 filas | Definir qué hacer: ¿descartar? ¿marcar? |
| Columnas basura | "Unnamed: 0" | Eliminar automáticamente |
| Sesiones duplicadas | Mismo jugador, misma fecha, dos veces | Detectar y resolver |

**Importante:** la decisión de qué hacer con los valores vacíos la tomás vos, no el agente. Si un jugador no tiene dato de velocidad máxima en una sesión, ¿es porque no participó? ¿O es un error del GPS? Esa lógica es tuya. El agente solo la implementa.

Un buen prompt para este paso:

```
Construí el pipeline de carga de datos. Debe:
1. Leer todos los CSVs de /data/raw/
2. Combinarlos en una sola tabla
3. Normalizar los nombres de jugadores (sin problemas de tildes)
4. Convertir las fechas al formato correcto
5. Eliminar columnas que no estén en la lista de KPIs del GEMINI.md
6. Si un jugador tiene un valor vacío en max_velocity, marcar la fila
   pero no eliminarla

Mostrá el resultado con los primeros 10 registros para que yo lo revise.
```

Fijate que el prompt le dice **qué hacer con cada problema**. Cuanto más específico sos, menos espacio tiene el agente para inventar.

### Paso 3 — Selección de columnas

De las ~200 columnas que trae Catapult, solo necesitás 10-15. Las que ya definiste en el GEMINI.md. El pipeline filtra todo lo demás.

Esto no es solo por orden — también es por rendimiento. Procesar 200 columnas por 25 jugadores por 6 sesiones es mucho más lento que procesar solo las que usás.

---

## Confiar pero verificar

Este es el momento más importante de la clase y probablemente el hábito más valioso que vas a desarrollar en todo el curso.

Cuando el agente te muestre los datos procesados, **verificá al menos un caso a mano**. No todos — uno solo alcanza para saber si la lógica está bien.

**Ejemplo concreto:**

El agente te muestra una tabla que dice:

```
Jugador: López, Tomás
Fecha: 2025-01-13
Sesión: Entrenamiento (mañana)
max_velocity: 31.2 km/h
acc_3ms: 12
```

Abrí el CSV original y buscá a López en la sesión de la mañana del 13 de enero. ¿Dice 31.2? ¿Las aceleraciones son 12? Si coincide, el pipeline está funcionando bien. Si no coincide, le decís al agente exactamente qué está mal:

```
El valor de max_velocity para López en la sesión del 13/01 mañana
debería ser 31.2 pero me aparece 29.8. Revisá cómo estás leyendo
esa columna.
```

**¿Por qué verificar?** Porque las alucinaciones de código son silenciosas. El agente no te va a decir "inventé este número". Te va a mostrar una tabla prolija con datos que parecen razonables — pero que pueden estar mal. Tu conocimiento del dominio es el mejor detector de errores que existe.

**La analogía:** cuando el software del GPS te tira un reporte, vos no lo aceptás ciegamente — chequeás que los valores tengan sentido. Acá es exactamente lo mismo.

> **Regla de oro del vibecoding:** si no podés verificar el resultado, el resultado no sirve. Da igual lo lindo que se vea.

---

## La primera visualización — Ver datos en pantalla

Después de que el pipeline funcione y los datos estén verificados, el siguiente paso es poner algo visual en pantalla. No el dashboard completo — eso viene en las próximas clases. Hoy el objetivo es una **tabla interactiva de jugadores con los datos de la sesión del día**.

Es el equivalente a la primera prueba de imagen cuando instalás una cámara nueva: no esperás la transmisión perfecta del partido, solo querés ver que llega señal.

```
Con los datos ya procesados, creá una primera versión del dashboard
en Streamlit que muestre:
- Una tabla con todos los jugadores de la sesión más reciente
- Columnas: nombre, fecha, tipo de sesión, max_velocity, acc_3ms
- Un filtro para elegir la fecha de la sesión
- Los textos en español

No agregues gráficos todavía. Solo la tabla y el filtro.
```

**¿Por qué empezar con tan poco?** Porque si la tabla muestra los datos correctos, sabés que todo el pipeline funciona. Si empezás con gráficos, alertas y filtros al mismo tiempo, y algo falla, no sabés dónde está el error.

Esto conecta con el ciclo de iteración de la Clase 1:

```
Intención → Especificación → Generación → Revisión → Corrección
```

Hoy estamos haciendo la primera vuelta completa de ese ciclo con datos reales. Las vueltas siguientes van a ser más rápidas porque la base ya funciona.

---

## Git — Tu primera "foto" del proyecto

Hasta ahora todo lo que construiste existe solo en tu computadora, en el estado actual. Si el agente hace un cambio que rompe algo, no hay forma de volver atrás — salvo rehacer todo.

**Git** resuelve eso. Cada vez que algo funciona bien, guardás una "foto" del estado completo del proyecto. Esa foto se llama **commit**.

**La analogía:** pensá en el GPS durante un partido. Si algo falla a los 60 minutos, podés volver a revisar los datos de los primeros 45 porque quedaron grabados. Git hace lo mismo con tu código: graba el estado en puntos clave para que siempre puedas volver.

### Los tres comandos que necesitás

No tenés que memorizarlos — el agente los ejecuta por vos. Pero está bueno saber qué significan:

```
git add .          ← "Preparar todo para la foto"
git commit -m "Pipeline de carga funcionando con datos reales"
                   ← "Sacar la foto y ponerle una etiqueta"
git log --oneline  ← "Ver todas las fotos que sacamos hasta ahora"
```

El mensaje del commit (la etiqueta de la foto) debe describir **qué funciona en ese momento**. Algunos buenos ejemplos:

- `"Estructura de carpetas creada"`
- `"Pipeline de carga lee los 6 CSVs correctamente"`
- `"Tabla de jugadores funcionando con filtro de fecha"`

Y algunos malos ejemplos:

- `"cambios"` — ¿qué cambios?
- `"fix"` — ¿qué arreglaste?
- `"asdfg"` — esto pasa más de lo que uno cree

### Cuándo hacer un commit

La regla es simple: **cada vez que algo funcione**. Terminaste el pipeline y los datos se ven bien → commit. Agregaste la tabla y muestra los jugadores correctos → commit. No esperes a tener todo listo para hacer un solo commit gigante.

Para pedírselo al agente:

```
Todo funciona bien. Hacé un commit con el mensaje
"Pipeline de carga y tabla de jugadores funcionando".
```

---

## Qué hacer cuando algo falla

En esta clase es muy probable que algo no funcione a la primera. Un CSV que tiene un formato inesperado, una columna que se llama diferente, un error de código. Es normal — y es parte del flujo.

### Errores de datos vs. errores de código

Hay dos tipos de problemas y se resuelven distinto:

**Error de datos:** el CSV tiene algo raro que no esperabas. Un jugador con un nombre vacío, una fecha imposible, un valor de velocidad negativo.

→ La solución es decirle al agente qué encontraste y qué querés que haga:

```
Hay un jugador sin nombre en el CSV del 13/01. Quiero que lo descarte
de la tabla pero que me avise en un log cuántos registros descartó.
```

**Error de código:** el agente generó código que no funciona. Aparece un mensaje de error en rojo en la terminal.

→ La solución más simple: copiá el error y pegáselo al agente. No necesitás entenderlo — él sí.

```
Me da este error cuando intento correr el dashboard:
[pegás el error tal cual aparece]
```

El agente va a leer el error, entender qué pasó y corregirlo. Si después de dos intentos no lo resuelve, probablemente sea un caso de context drift — abrí una sesión nueva y el GEMINI.md recarga todo limpio.

---

## El config.yaml — Los números fuera del código

Hay valores que vas a querer cambiar seguido: el umbral de velocidad máxima, la cantidad de partidos de la media móvil, el objetivo semanal de aceleraciones. Si esos números están metidos dentro del código, cada vez que quieras cambiar uno tenés que pedirle al agente que busque dónde está y lo modifique.

El archivo `config.yaml` resuelve eso. Es un archivo de texto simple donde vivien todos los parámetros configurables, separados del código:

```yaml
# config.yaml — Parámetros del dashboard

alertas:
  vmax_porcentaje_minimo: 90      # Alerta si no alcanza el 90% de su Vmax
  vmax_ultimos_estimulos: 5        # Evaluar sobre los últimos 5 estímulos
  msa_umbral_amarillo: 5           # Variación > 5% = amarillo
  msa_umbral_rojo: 10              # Variación > 10% = rojo
  msa_ventana_registros: 20        # Comparar contra los últimos 20 del mismo día

carga_semanal:
  acc_objetivo_semanal: 60         # Objetivo: 60 aceleraciones por semana
  acc_martes_obligatorio: 35       # De esas, 35 deben ser el martes

media_movil:
  partidos_ventana: 6              # Media móvil sobre los últimos 6 partidos
```

**¿Por qué importa esto ahora?** Porque el pipeline que construimos hoy ya va a usar algunos de estos valores. Y si desde el principio están en un archivo aparte, cuando en la Clase 5 construyamos las alertas, todo va a ser mucho más limpio.

**La analogía:** es como tener los parámetros de los tests físicos en una planilla separada. Si el médico cambia el umbral de VO2 máx, cambiás un número en la planilla — no reescribís todo el protocolo de evaluación.

---

## Resumen: lo que hicimos hoy

```
┌─────────────────────────────────────────────────────────┐
│                    CLASE 3 — RESUMEN                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  1. Explorar antes de construir                         │
│     El agente ve los CSVs reales y reporta qué encontró │
│                                                         │
│  2. Estructura del proyecto                             │
│     Cada cosa en su lugar: /data/raw/, /src/, config    │
│                                                         │
│  3. Pipeline de carga                                   │
│     CSV crudo → lectura → limpieza → datos listos       │
│                                                         │
│  4. Verificación manual                                 │
│     Al menos un dato chequeado a mano contra el CSV     │
│                                                         │
│  5. Primera visualización                               │
│     Tabla de jugadores con filtro de fecha en Streamlit  │
│                                                         │
│  6. Primer commit en Git                                │
│     "Foto" del proyecto cuando todo funciona             │
│                                                         │
│  7. config.yaml                                         │
│     Los números configurables separados del código       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Lo que viene en la Clase 4

Con el pipeline funcionando y los datos en pantalla, la siguiente clase es donde el dashboard empieza a tomar forma visual. Vamos a construir las comparaciones principales:

- Jugador vs. media del equipo
- Media del equipo vs. media móvil de los últimos 6 partidos
- Jugador vs. su propia historia

Y vamos a agregar filtros interactivos para que el entrenador pueda navegar los datos sin ayuda.

---

*Cualquier duda antes de la próxima clase, escribime por WhatsApp.*
