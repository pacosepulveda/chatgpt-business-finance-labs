# P04 — Forecast y control de gestión · Solución

**Práctica:** P04 — Forecast, rentabilidad y escenarios
**Duración de referencia:** 90–100 minutos de trabajo personal
**Requisito previo:** P00. No depende de P01–P03, aunque reutiliza el mismo modelo de datos.

## 1. Objetivos de aprendizaje

1. Crear un **proyecto** de ChatGPT con fuentes estables e instrucciones propias, y distinguirlo de un chat o de un agente.
2. Construir un **forecast V1** (corte 31/10/2026, horizonte noviembre–diciembre) sin duplicar el pipeline.
3. Ejecutar un **diagnóstico de datos alterados** fuera del proyecto, sin contaminar el espacio limpio.
4. Comparar **Actual / Budget / Forecast** y relacionar desviaciones con evidencia (pipeline, WIP, horas).
5. Calcular escenarios **BASE, A, B y C** con hipótesis explícitas y generar un Excel verificable.
6. Incorporar una **revisión V2** sin perder la V1 y comparar versiones.
7. Practicar la **recuperación de información entre conversaciones** mediante las fuentes del proyecto.

## 2. Capacidades de ChatGPT utilizadas

- **Proyectos**: fuentes persistentes, instrucciones de proyecto y varias conversaciones.
- Análisis de datos sobre cinco Excel + CSV de hipótesis.
- Generación de un Excel de forecast con fórmulas, detalle y gráfico.

## 3. Requisitos previos

- P00 superado.
- Haber leído `P04/P04-reglas.md`: define las reglas de forecast, los comparadores y las hipótesis de los escenarios A/B/C.

## 4. Archivos necesarios (rutas dentro de `HST-Laboratorios.zip`)

| Archivo | Ruta | Uso |
|---|---|---|
| Cinco libros originales | `datos-base/01…05_*.xlsx` | Fuentes del proyecto y del diagnóstico |
| Reglas de forecast | `P04/P04-reglas.md` | Recurso del proyecto + diagnóstico |
| Instrucciones del proyecto | `P04/proyecto-instrucciones.md` | Texto de configuración (paso 1) |
| Hipótesis TM | `P04/hipotesis/plan_TM.csv` | Recurso del proyecto (escenarios) |
| Libros alterados | `P04/diagnostico/DIAG_02_contabilidad.xlsx`, `DIAG_04_operaciones.xlsx`, `DIAG_05_pipeline.xlsx` | **Sustituyen** a 02, 04 y 05 solo en el paso 2 |
| Revisión V2 | `P04/revision_v2/forecast_V2.csv`, `pipeline_V2.csv`, `cambios_V2.csv` | Se añaden al proyecto en el paso 5 |

⚠️ **No cargues** al principio la revisión V2 ni los DIAG: entran en momentos distintos a propósito.

## 5. Instrucciones detalladas

### Paso 1 — Crea el proyecto (ChatGPT Business, Proyectos)

**Dónde:** sección **Proyectos → Nuevo proyecto**.
1. Nombre: «Planificación financiera y forecast HST». Visibilidad: privada.
2. Instrucciones del proyecto: usa el texto de `P04/proyecto-instrucciones.md`. Su núcleo:

```text
Actúa como analista de control de gestión de HST, empresa ficticia. Usa exclusivamente las fuentes autorizadas del proyecto y las reglas P04-reglas.md; no uses internet ni datos de otras empresas. Antes de calcular identifica período, versión y fuentes efectivas. Si faltan archivos o hay ambigüedad, indícalo y no inventes. Actual sólo septiembre/octubre 2026; budget fijo; V1 y V2 son cortes diferentes para el mismo horizonte. No sumes snapshots ni pipeline ya incluido. Calcula con análisis de datos reproducible, con claves y fórmulas, euros a céntimos y GM% recomputado. Mantén hipótesis y riesgos explícitos, hechos separados de inferencias, errores de integridad separados de alertas. No modifiques fuentes ni emitas aprobación financiera. Exporta Excel verificable cuando se solicite. Las conversaciones nuevas deben declarar corte y fuente; si no puedes recuperar contexto, pide o usa el registro explícito de hipótesis. No usa resultados de una variante diagnóstica como fuente limpia.
```

3. Fuentes iniciales: los **cinco XLSX** de `datos-base/`, `P04/P04-reglas.md` y `P04/hipotesis/plan_TM.csv`. **No** subas el ZIP completo ni archivos de diagnóstico ni la V2 todavía.

> **Por qué:** el proyecto aporta **fuentes estables**: cualquier conversación nueva puede leer los archivos sin volverlos a adjuntar. Eso es lo que se comprueba en el paso 5.

**Comprobación antes de continuar:** las fuentes aparecen en el proyecto y una conversación de prueba puede leerlas (pregúntale, por ejemplo, qué archivos tiene disponibles y qué corte tiene cada uno).

### Paso 2 — Valida fuentes y calcula V1 (conversación «01 — Forecast V1» dentro del proyecto)

**Dónde:** **nueva conversación del proyecto**. Debe declarar corte y fuentes (lo exigen las instrucciones).
**Prompt:**

```text
Analiza las fuentes del proyecto, sus períodos y claves. Valida el forecast V1 con corte 31/10/2026 y horizonte noviembre-diciembre 2026: calcula ingresos, coste directo, GM y GM% por proyecto, cliente y cartera, con detalle de oportunidades incluidas y excluidas. Comprueba que el pipeline no se suma dos veces y que la carga de horas por centro es coherente con la capacidad. Deja las fórmulas y los filtros explícitos. No certifies ni apruebes nada.
```

**Resultado esperado:** el forecast V1 incorpora el pipeline con su probabilidad (no todo el pipeline es ingreso) y coherencia de capacidad/carga. Poblaciones de referencia del modelo: 16 clientes, 24 proyectos, 35 oportunidades, 4.200 líneas de horas, 192 registros de capacidad, presupuesto 294 filas, forecast 196 filas.

**Comprobación antes de continuar:** el forecast declara qué oportunidades incluye y cuáles quedan fuera por probabilidad, y el detalle por proyecto cuadra con la cartera.

### Paso 3 — Diagnóstico de datos alterados (chat normal, FUERA del proyecto)

**Dónde:** **chat normal nuevo** (nunca dentro del proyecto: su salida no debe contaminar las fuentes limpias).
**Archivos a adjuntar:** `datos-base/01_maestros.xlsx` y `datos-base/03_facturacion.xlsx` **originales**, los **tres** DIAG (`P04/diagnostico/DIAG_02_contabilidad.xlsx`, `DIAG_04_operaciones.xlsx`, `DIAG_05_pipeline.xlsx`) **en sustitución de** 02, 04 y 05, y `P04/P04-reglas.md`.
**Prompt:**

```text
Estos archivos contienen la contabilidad, las operaciones y el pipeline de HST para revisar la calidad del forecast. Identifica errores de datos con evidencia por clave: duplicados, sumas que no cuadran, capacidad incompatible con horas y oportunidades inconsistentes. No certifiques ni apruebes nada y no uses estos archivos como fuentes limpias para ningún forecast.
```

**Resultado esperado** (referencia técnica validada; tres anomalías sembradas):

| Anomalía | Evidencia esperada |
|---|---|
| Probabilidad incoherente | Oportunidad **OPP-11-PRO-003** (Ampliación de servicio, 2026-11) con probabilidad **1,2** — fuera del rango válido [0, 1]. Verificado contra `P04/diagnostico/DIAG_05_pipeline.xlsx`. No confundas esta oportunidad con **OPP-11-PRO-004**, que tiene probabilidad 0,6, es válida y corresponde a un cambio comercial normal (presente también en la revisión V2) |
| Suma de pipeline | PRO-004, período 2026-11, línea INGRESOS por 28.230 EUR que no cuadra |
| Capacidad vs horas | REC-001 en 2026-10: 376 declarados frente a 176 compatibles |

**Comprobación antes de continuar:** las tres familias aparecen con evidencia; el chat queda cerrado y **ningún resultado de aquí entra al proyecto**.

### Paso 4 — Comparativa Actual/Budget/Forecast y escenarios (conversación del proyecto)

**Dónde:** **nueva conversación del proyecto**.
**Prompt (comparativa + escenarios; puede ser en dos conversaciones si el modelo corta):**

```text
Compara el Actual de septiembre y octubre de 2026 con el presupuesto y con los forecast de corte 31/08 y 30/09 para ambos meses; para noviembre y diciembre compara presupuesto y forecast V1 (el Actual futuro es N/D, no lo calcules). Relaciona las desviaciones con evidencia del pipeline, del WIP y de las horas.

Después calcula el escenario BASE y los escenarios A, B y C para noviembre y diciembre: A reduce la probabilidad del pipeline incluido ×0,8; B encarece el coste directo contractual ×1,10; C reduce la cargabilidad TM del 80% al 70% según plan_TM.csv con coste contractual constante. Cada escenario parte de BASE; no son acumulativos. Calcula ingresos, coste directo, GM, GM%, resultado operativo y diferencias contra BASE por proyecto, cliente y cartera. Genera un Excel con fórmulas reproducibles, hipótesis, detalle de oportunidades y un gráfico comparativo. Señala qué resultado depende de una hipótesis y qué dato proviene de la fuente.
```

**Resultado esperado** (referencia técnica validada; todos los importes en EUR):

**Escenarios V1** (corte 31/10/2026):

| Escenario | Mes | Ingresos | Coste directo | GM | GM % | Gasto operativo | Resultado operativo |
|---|---|---:|---:|---:|---:|---:|---:|
| BASE | 2026-11 | 493.662,00 | 359.077,26 | 134.584,74 | 27,26 | 37.000 | 97.584,74 |
| A | 2026-11 | 490.422,00 | 356.971,26 | 133.450,74 | 27,21 | 37.000 | 96.450,74 |
| B | 2026-11 | 493.662,00 | 393.931,98 | 99.730,02 | 20,20 | 37.000 | 62.730,02 |
| C | 2026-11 | 474.588,00 | 359.077,26 | 115.510,74 | 24,34 | 37.000 | 78.510,74 |
| BASE | 2026-12 | 493.362,00 | 358.882,26 | 134.479,74 | 27,26 | 37.000 | 97.479,74 |
| A | 2026-12 | 490.182,00 | 356.815,26 | 133.366,74 | 27,21 | 37.000 | 96.366,74 |
| B | 2026-12 | 493.362,00 | 393.736,98 | 99.625,02 | 20,19 | 37.000 | 62.625,02 |
| C | 2026-12 | 474.288,00 | 358.882,26 | 115.405,74 | 24,33 | 37.000 | 78.405,74 |

Lectura de los escenarios: **A** solo reduce la probabilidad del pipeline incluido (afecta a ingresos y al coste asociado); **B** encarece el coste directo contractual ×1,10 (solo costes); **C** solo reduce la cargabilidad TM del 80 % al 70 % (los ingresos de escenario C bajan por menor actividad facturable). Comprueba que cada escenario mantiene su hipótesis aislada y que B/C no alteran la misma partida que A.

**Comparadores del Actual** — distingue bien las dos ventanas del dataset: para **septiembre 2026** el forecast comparador es el **snapshot de 31/08/2026**; para **octubre 2026**, el de **30/09/2026**. El presupuesto es fijo. Nunca uses el snapshot de 30/09 como comparador de septiembre ni sumes los dos snapshots.

**Comprobaciones antes de continuar:** los totales por escenario coinciden (±0,01 EUR); cada escenario parte de BASE (no acumulativos); el Excel conserva fórmulas e hipótesis; el gráfico compara los cuatro escenarios.

> **Ensayo**: el libro generado en la sesión de ensayo tuvo 51 hojas; no exijas esa cantidad: lo verificable son los totales, las fórmulas y las hipótesis.

### Paso 5 — Incorpora la revisión V2 y compara (nueva conversación del proyecto)

**Dónde:** primero **añade al proyecto** los tres CSV de `P04/revision_v2/` (sin eliminar ni sustituir la V1). Después abre la conversación **«02 — Forecast V2»**. Si las fuentes del proyecto son accesibles, no vuelvas a adjuntar los originales.
**Prompt:**

```text
Ha llegado una revisión de planificación. Identifica los nuevos archivos y su corte, conserva noviembre y diciembre como horizonte y las reglas del proyecto. Comprueba la población y coherencia de V2; calcula el nuevo base y compara V2−V1 por proyecto, cliente y cartera en ingresos, costes, GM y puntos porcentuales, separando cambios comerciales y de coste. Recalcula A/B/C para V2 con las mismas hipótesis. No sumes versiones ni presupongas actual de noviembre. Genera un Excel final que conserve las dos versiones y registre cambios y riesgos con evidencia.
```

**Resultado esperado** (ejecutado en el ensayo y contrastado con la referencia técnica): V2 (corte 15/11/2026) comparada con V1: GM acumulado V1 269.064,48 EUR frente a V2 267.568,28 EUR, **delta −1.496,20 EUR**, desglosado entre menor probabilidad comercial y revisión de costes, sin atribuir causalidad adicional. El Excel final conserva ambas versiones.

**Escenarios V2** (corte 15/11/2026; referencia técnica validada, EUR):

| Escenario | Mes | Ingresos | Coste directo | GM | GM % | Gasto operativo | Resultado operativo |
|---|---|---:|---:|---:|---:|---:|---:|
| BASE | 2026-11 | 492.782,00 | 359.249,86 | 133.532,14 | 27,10 | 37.000 | 96.532,14 |
| A | 2026-11 | 489.718,00 | 357.258,26 | 132.459,74 | 27,05 | 37.000 | 95.459,74 |
| B | 2026-11 | 492.782,00 | 394.179,04 | 98.602,96 | 20,01 | 37.000 | 61.602,96 |
| C | 2026-11 | 473.708,00 | 359.249,86 | 114.458,14 | 24,16 | 37.000 | 77.458,14 |
| BASE | 2026-12 | 494.222,00 | 360.185,86 | 134.036,14 | 27,12 | 37.000 | 97.036,14 |
| A | 2026-12 | 490.870,00 | 358.007,06 | 132.862,94 | 27,07 | 37.000 | 95.862,94 |
| B | 2026-12 | 494.222,00 | 395.115,04 | 99.106,96 | 20,05 | 37.000 | 62.106,96 |
| C | 2026-12 | 475.148,00 | 360.185,86 | 114.962,14 | 24,20 | 37.000 | 77.962,14 |

**Criterios para verificar V2 sin ayuda del instructor:**

1. El BASE V2 se recalcula con los tres CSV de `revision_v2/` y debe diferir del BASE V1 (si sale idéntico, no está usando los archivos nuevos).
2. El delta de GM acumulado frente a V1 debe cuadrar con −1.496,20 EUR (±0,01) y el informe debe separar su origen comercial (probabilidades de `forecast_V2.csv`/`pipeline_V2.csv`) del origen de costes (cambios de `cambios_V2.csv`).
3. Los escenarios A/B/C de V2 deben partir del BASE V2 (no del V1) y aplicar las mismas hipótesis (×0,8 probabilidad; ×1,10 coste contractual; cargabilidad TM 80 %→70 %).
4. `cambios_V2.csv` documenta qué cambió: cada diferencia V2−V1 relevante debe poder rastrearse a una línea de ese CSV.
5. El Excel final conserva las hojas de V1 identificables y no suma importes de los dos cortes.

> **Hallazgo importante del ensayo sobre la memoria de proyectos**: la conversación nueva **recuperó las fuentes y las hipótesis** del proyecto (los archivos estaban accesibles), pero **no recuperó el hilo de la conversación anterior de escenarios**. Acceso a fuentes ≠ memoria de conversaciones. Si V1 no aparece, identifica su archivo y corte y conserva el informe V1 como fuente explícita; no inventes memoria.

**Comprobación antes de continuar:** V1 sigue identificable y no se ha sumado a V2; los cambios de la revisión están trazados en `cambios_V2.csv`.

### Paso 6 — Verificación y transferencia

1. Descarga el Excel final y ábrelo en Excel de escritorio: hojas, fórmulas, versiones, hipótesis y riesgos.
2. Revisa las opciones de acceso/compartición visibles del proyecto sin compartir nada.
3. Reflexiona (es la conclusión de la práctica): para un ciclo financiero real, versiones, hipótesis y resultados se conservan como **archivos identificables**, no confiando en que el modelo «recuerde».

## 6. Errores conocidos y su resolución

| Síntoma | Causa | Qué hacer |
|---|---|---|
| El pipeline aparece entero como ingreso | Ignora la probabilidad | Exige «oportunidades ponderadas por probabilidad según reglas» |
| Escenarios acumulados (C sobre B sobre A…) | Malentendido de base | Recuerda: «cada escenario parte de BASE; no son acumulativos» |
| GM% promediado entre proyectos | Error de agregación | GM% recomputado desde importes, nunca media de ratios |
| La conversación V2 «no recuerda» los escenarios de V1 | Comportamiento observado en el ensayo | Usa las fuentes del proyecto + el informe V1 como archivo explícito |
| El DIAG entra como fuente del proyecto | Contaminación del espacio limpio | El diagnóstico va SIEMPRE en chat fuera del proyecto |
| Actual de noviembre calculado | Extrapolación | El Actual futuro es N/D |

## 7. Alternativas

- **Sin Proyectos habilitado**: chat normal con los mismos archivos e instrucciones pegadas; cada conversación nueva debe declarar corte y fuentes y llevar un registro explícito de hipótesis (texto en `proyecto-instrucciones.md`). Funcionalmente cubre los cálculos; no demuestra la persistencia nativa. Registra la limitación.
- **Sin exportación de Excel**: tablas en el chat verificables contra las de este documento.
- **Si el Excel pierde detalle o fórmulas**: pide reparación concreta («conserva hoja de detalle por proyecto con fórmulas»), sin reiniciar la conversación.

## 8. Aplicación a situaciones profesionales reales

- El flujo **BASE + escenarios por hipótesis** (probabilidad comercial, coste contractual, cargabilidad) es el diseño estándar de un forecast de control de gestión; la disciplina clave es que cada escenario declare su hipótesis y parta de la misma base.
- La regla **«no sumes snapshots»** es el error más caro en forecasts reales: dos cortes del mismo horizonte son versiones, no partidas sumables.
- La lección de **fuentes vs. memoria** del paso 5 es directamente aplicable: la memoria institucional de un equipo financiero son los archivos versionados, no «lo que se comentó» en una reunión o chat anterior.
- El diagnóstico de datos alterados replica la revisión que harías al recibir forecast de filiales: probabilidades imposibles, sumas que no cuadran y capacidades incompatibles son anomalías típicas.

## Registro de estado

- **Ensayado en ChatGPT Business (03/12/2026)**: pasos 1–5 ejecutados con los valores indicados; escenarios contrastados contra la referencia técnica (JSON de validación P04-ext.1, coincidencia por clave en totales); comparativa V1/V2 ensayada (`HST_Comparativa_Forecast_V1_V2.xlsx`, delta −1.496,20 EUR); comportamiento de memoria de proyectos observado y documentado.
- **Revisado documentalmente**: el detalle por proyecto/cliente de cada escenario (los totales sí fueron contrastados; el detalle granular se validó contra la referencia calculada fuera de ChatGPT).
- **Identificador de la anomalía de probabilidad**: `OPP-11-PRO-003` (probabilidad 1,2), verificado directamente contra `P04/diagnostico/DIAG_05_pipeline.xlsx`; `OPP-11-PRO-004` es un cambio comercial válido presente también en V2. Una mención interna del ensayo con `OPP-11-PRO-004` quedó corregida con esta verificación.
