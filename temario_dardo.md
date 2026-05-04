# Temario Personalizado — Dardo
## Dashboard de Rendimiento Deportivo con Vibecoding
**Instructor:** Keri | **Modalidad:** Online | **Frecuencia:** Lunes, Miércoles y Viernes

---

## Tu objetivo

Construir un **dashboard interactivo** que procese automáticamente los CSVs de tu sistema GPS (Catapult), presente visualizaciones ricas y emita alertas inteligentes — sin que tengas que tocar una línea de código.

> Tu MVP en ~6–7 clases. Después seguimos expandiendo.

---

## Herramientas a instalar ANTES del lunes

| Herramienta | Para qué sirve | Cómo obtenerla |
|---|---|---|
| **Google AI Pro** | El cerebro del agente (Gemini) | gemini.google.com → plan Pro ($20 USD/mes) |
| **Gemini CLI** | El agente de terminal que construirá tu app | Instalamos juntos el lunes |
| **Git** | Guardado de versiones — tu red de seguridad | git-scm.com (instalador para Mac) |
| **Visual Studio Code** | Editor para ver el código que genera la IA | code.visualstudio.com |
| **Python (via UV)** | El lenguaje que usará la IA | Instalamos juntos el lunes |

> **Mac nueva:** Perfecta. Abrila antes del lunes y asegurate de tener acceso a internet. Con eso alcanza para empezar.

---

## Estructura del curso

### FASE 1 — FUNDAMENTOS (Clases 1–2)

---

#### Clase 1: Entorno y primer contacto con el agente
**Duración:** 1 hora

- Instalar Gemini CLI y configurar Google AI Pro
- Instalar UV (gestor de entornos Python moderno)
- Instalar Git y configurar Visual Studio Code
- Entender el loop fundamental de vibecoding:
  `Intención → Especificación → Generación → Revisión → Iteración`
- Primer "hola mundo": pedirle al agente que cree un script simple
- Entender qué es un token y por qué importa

**Al final de esta clase:** Tenés el entorno listo y ya hablaste con el agente.

---

#### Clase 2: Context Engineering — Enseñarle a Gemini tu trabajo
**Duración:** 1 hora

- Qué es un archivo de contexto (`GEMINI.md`) y por qué es la clave de todo
- Escribir juntos tu `GEMINI.md` personalizado con:
  - Qué sos y para qué es el proyecto
  - Estructura de tus CSVs (columnas, formato, fuente Catapult)
  - Glosario de tus métricas (aceleraciones, MSA, velocidad máxima, etc.)
  - Reglas de negocio (media móvil 6 partidos, 90% vel. máx., etc.)
- Definir la arquitectura del dashboard en lenguaje natural
- Primer prompt de proyecto: pedirle al agente que "entienda" tus datos

**Al final de esta clase:** El agente conoce tu trabajo mejor que cualquier programador recién contratado.

---

### FASE 2 — CONSTRUCCIÓN DEL MVP (Clases 3–6)

---

#### Clase 3: Ingesta de datos — Del CSV al dashboard
**Duración:** 1 hora

- Armar la carpeta de trabajo y la estructura del proyecto
- Pedirle al agente que construya el pipeline de carga:
  - Arrastrar CSV → procesamiento automático → datos listos
  - Limpieza de datos (valores nulos, formatos de fecha, nombres de jugadores)
  - Selección de las 10–15 métricas KPI relevantes
- Primera visualización funcional: tabla de jugadores con datos del día
- Introducción a Git: primer commit del proyecto

**Al final de esta clase:** Podés cargar tus CSVs reales y ver los datos en pantalla.

---

#### Clase 4: Visualizaciones comparativas
**Duración:** 1 hora

- Pedirle al agente que construya los gráficos core:
  - Jugador vs. media del equipo (por sesión)
  - Media del equipo vs. media móvil de los últimos 6 partidos
  - Comparación entre jugadores (selector interactivo)
  - Jugador vs. su propia media histórica y sus picos personales
- Filtros interactivos:
  - Por tipo de tarea (posesión, analítico, físico)
  - Por puesto
  - Por fecha / sesión
- Paleta visual pensada para entrenadores (colores claros, gráficos grandes)

**Al final de esta clase:** El dashboard ya tiene las comparaciones principales funcionando con tus datos reales.

---

#### Clase 5: Sistema de alertas (semáforo)
**Duración:** 1 hora

- Pedirle al agente que implemente las alertas inteligentes:
  - **Alerta de velocidad máxima:** si un jugador no alcanzó el 90% de su Vmax en los últimos 5 estímulos → rojo
  - **Alerta MSA:** si una métrica varía más del umbral definido vs. los últimos 20 martes → alerta de color
  - **Sistema de semáforo** verde / amarillo / rojo configurable por métrica
- Panel de alertas consolidado para el preparador físico
- Lógica de comparación por día de semana (martes con martes, no con viernes)

**Al final de esta clase:** El semáforo funciona. Podés ver de un vistazo qué jugadores necesitan atención.

---

#### Clase 6: Gestión de carga semanal + pulido final
**Duración:** 1 hora

- Sistema de objetivos semanales:
  - Definir carga objetivo por métrica (ej: 60 aceleraciones/semana)
  - Barra de "batería" que se va llenando con cada sesión
  - Distribución por día (ej: 35 aceleraciones el martes obligatorio)
  - Visualización del progreso acumulado vs. objetivo
- Pulido visual del dashboard completo
- Prueba con datos reales de una semana entera
- Git: versión estable del MVP etiquetada como `v1.0`

**Al final de esta clase:** **MVP completo y funcional.**

---

### FASE 3 — ESTABILIZACIÓN Y SIGUIENTE NIVEL (Clase 7+)

---

#### Clase 7: Testing y mantenimiento
**Duración:** 1 hora

- Qué hacer cuando el agente se equivoca (debugging asistido)
- Cómo actualizar el dashboard cuando cambian las métricas o el formato del CSV
- Pedirle al agente que genere tests básicos para las alertas
- Buenas prácticas para mantener el proyecto vivo a largo plazo
- Hoja de ruta: próximas funcionalidades (API Catapult, plataformas de fuerza, nutrición)

---

## Resumen del MVP

| Funcionalidad | Clase |
|---|---|
| Entorno configurado | 1 |
| Agente con contexto de tu trabajo | 2 |
| Carga automática de CSVs | 3 |
| Comparaciones jugador / equipo / histórico | 4 |
| Sistema de alertas semáforo | 5 |
| Control de carga semanal | 6 |
| Testing y mantenimiento | 7 |

---

## Cronograma estimado

Con **3 clases por semana (lunes, miércoles, viernes)**:

| Semana | Clases | Hito |
|---|---|---|
| Semana 1 | Clases 1, 2, 3 | Entorno listo + primer CSV cargado |
| Semana 2 | Clases 4, 5, 6 | **MVP completo** |
| Semana 3 | Clase 7 + | Estabilización y siguientes features |

> **MVP listo en ~2 semanas.** A tiempo para el director deportivo.

---

## Lo que NO vas a hacer en este curso

- Escribir código manualmente
- Memorizar comandos o sintaxis
- Estudiar programación teórica

**Lo que SÍ vas a hacer:** aprender a comunicarte con la IA con precisión, verificar que lo que genera funcione, y construir algo que hoy no existe en tu club.

---

*Cualquier duda antes del lunes, escribime por WhatsApp.*
