# P05 — Reporting financiero y alertas · Solución

**Práctica:** P05 — Reporting financiero y alertas (skill ejecutable)
**Duración de referencia:** 80–90 minutos de trabajo personal
**Requisito previo:** P00. El agente de P05 es **distinto** del agente de P02: no lo reutilices.

## 1. Objetivos de aprendizaje

1. Crear un agente privado que combina **instrucciones declarativas** con una **skill ejecutable** (código real, no procedimiento narrativo).
2. Entender la diferencia entre pedir a ChatGPT que «aplique reglas» (P02) y pedirle que **ejecute un motor versionado y probado** (P05) — y por qué la segunda reduce la variabilidad.
3. Ejecutar el **autodiagnóstico** del motor y procesar **cuatro lotes** de datos, interpretando estados y códigos de salida.
4. Validar los entregables (Excel + `ejecucion.json`) contra la evidencia de ejecución.
5. Entender el tratamiento correcto de **información incompleta o incorrecta**: bloqueo previsto, no fallo.
6. Conocer el **diseño de una ejecución mensual** programada con supervisión humana, sin activar nada sin autorización.

## 2. Capacidades de ChatGPT utilizadas

- Workspace Agent con recurso estable (contrato de reporting) y skill instalada con motor de código.
- Ejecución real de Node.js dentro del entorno de análisis (la skill lo orquesta; si tu entorno solo expone Python, la skill lo invoca como subproceso).
- Lectura e interpretación de `ejecucion.json` (controles, cobertura, huellas SHA-256).
- Programación de tareas (solo **diseño**: no se activa ninguna automatización).

## 3. Requisitos previos

- P00 superado. No se requieren conocimientos de programación: el motor ya está escrito y probado; el alumno lo ejecuta, no lo modifica.

## 4. Archivos necesarios (rutas dentro de `HST-Laboratorios.zip`)

| Archivo | Ruta | Uso |
|---|---|---|
| Contrato de reporting | `P05/P05-contrato-reporting.md` | Recurso permanente del agente (reglas, diccionario, modelo, plantilla) |
| Skill ejecutable | `P05/reporting-financiero-hst-1.0.0-rc1.zip` | Se instala en el agente (contiene el motor) |
| Configuración de apoyo | `P05/configuracion-agente.md` | Apoyo para crear el agente |
| Cuatro lotes | `P05/lote-01.zip` … `P05/lote-04.zip` | Uno por conversación, en orden |

Cada lote contiene los cinco libros Excel, un CSV `corte_operativo_YYYY-MM.csv` y un `solicitud.txt` con el período y corte solicitados. Los lotes son: **lote-01** cierre septiembre, **lote-02** cierre octubre, **lote-03** entrada incompleta, **lote-04** período incorrecto. Descomprime cada lote en su propia carpeta y procesa uno por conversación.

## 5. Instrucciones detalladas

### Paso 1 — Crea el agente privado (ChatGPT Business, Workspace Agents)

**Dónde:** sección **Workspace Agents → Nuevo agente**.
1. Nombre: «HST | Reporting financiero y alertas». Descripción: «Prepara informes mensuales de dirección, verifica fuentes, calcula indicadores financieros y genera alertas trazables para revisión humana». Privado.
2. Recurso permanente: adjunta `P05/P05-contrato-reporting.md` (documento autocontenido: reglas A, diccionario B, modelo lógico C y plantilla D). **No** adjuntes Excel históricos permanentes, oráculos ni resultados.
3. Instala la **skill** `P05/reporting-financiero-hst-1.0.0-rc1.zip` en el agente. **Cómo** (nombres de interfaz observados en los ensayos de agentes): entra en el **Editor** del agente y usa la opción de **Añadir habilidad**; el ensayo de configuración demostró la creación de habilidades desde el editor y que tras cualquier cambio hay que pulsar **Actualizar** para que tenga efecto. La **carga directa de un ZIP de skill en el agente** no constó como prueba formal separada: si tu interfaz ofrece esa carga, úsala y verifica que la skill queda listada; si no está disponible, registra la limitación y aplica la alternativa del paso 6. No marques esta vía como ensayada: es la ruta de instalación de la plataforma, no una ejecución verificada en este curso.
4. Incorpora `P05/configuracion-agente.md`. Sus instrucciones fijan las reglas críticas: el agente **debe ejecutar el motor instalado** (no improvisar controles ni regenerar el Excel); solo declara `COMPLETO_PARA_REVISION` si el motor devuelve ese estado con código 0; sin acciones externas; sin usar memoria financiera entre ejecuciones.
5. Tras cualquier cambio de configuración, pulsa **Actualizar**.

> **Por qué la diferencia con P02:** en P02 el modelo aplicaba reglas narrativas (más flexible, más variable). Aquí el procedimiento crítico está **implementado y probado**: el modelo orquesta, ejecuta y explica, pero no reescribe la lógica. Es el patrón que usarías para un cierre con reglas corporativas estables.

**Comprobación antes de continuar:** el agente muestra la skill instalada y el contrato accesible; sin conectores ni automatizaciones activas.

### Paso 2 — Autodiagnóstico del motor (chat nuevo del agente)

**Dónde:** **chat nuevo del agente**. Sin archivos.
**Prompt:**

```text
Utiliza la Skill reporting-financiero-hst. Ejecuta realmente el script instalado scripts/run_reporting.mjs con --self-test. Devuelve literalmente el JSON de salida, la versión del motor, la versión de Node y el código de salida. No generes datos ni informes financieros. Si no puedes acceder al script o ejecutarlo, explica el error exacto, sin sustituir el código ni simular resultados.
```

**Resultado esperado:** un JSON con `HST_SKILL_SELF_TEST_OK`, la versión del motor (1.0.0-rc1) y la versión de Node (20 o posterior), código de salida 0.

**Si no puede ejecutarlo** (entorno sin Node y sin subprocesos): es un **bloqueo técnico** que debe explicarse exactamente; no aceptes un resultado simulado ni un informe «como si» lo hubiera ejecutado. Usa la alternativa del paso 6 y registra la limitación.

### Paso 3 — Lote 1: cierre septiembre (chat nuevo del agente)

**Dónde:** **chat nuevo del agente**.
**Archivos a adjuntar:** los **7 archivos** de la carpeta del lote-01 descomprimido (5 XLSX + `corte_operativo_2026-09.csv` + `solicitud.txt`), con sus nombres originales.
**Prompt (el mismo para los cuatro lotes):**

```text
Genera el reporting financiero de HST usando exclusivamente los archivos adjuntos y el período y corte de solicitud.txt. Ejecuta el motor instalado de la Skill según su procedimiento. Entrega el informe ejecutivo, el Excel realmente generado y ejecucion.json. Indica estado y código de salida; no sustituyas el motor ni inventes cifras. No ejecutes acciones externas.
```

**Resultado esperado:** estado **`COMPLETO_PARA_REVISION`**, código de salida **0**, y los artefactos generados **por el motor** (nombres reales de la implementación):

| Artefacto | Nombre | Contenido |
|---|---|---|
| Excel del cierre | `HST_Reporting_2026-09.xlsx` | Hojas **PnL, Resumen, Operaciones, Aging, Forecast, Alertas, Saldos** (+ hoja de trazabilidad) |
| Evidencia JSON | `ejecucion.json` | Motor, estado, controles ejecutados y fallos, indicadores, cobertura de alertas, huellas SHA-256 de las entradas y del Excel |
| Salida estándar | (en el chat) | Resumen JSON: versión del motor, estado, motivo, período, número de alertas, comprobaciones ejecutadas/fallidas y código de salida |

Indicadores del cierre de septiembre 2026 (referencia validada, EUR; el forecast comparador es el **snapshot de 31/08/2026**):

| Concepto | Actual | Budget | Forecast (31/08) |
|---|---:|---:|---:|
| Ingresos | 570.620 | 468.100 | 492.762 |
| Coste directo | 420.529 | 341.713 | 358.492,26 |
| Margen bruto | 150.091 | 126.387 | 134.269,74 |
| GM % | 26,30 | 27,00 | 27,25 |
| Gastos operativos | 109.348 | 36.000 | 37.000 |
| Resultado operativo | 40.743 | 90.387 | 97.269,74 |

**Comprobaciones antes de continuar:** el estado y código proceden del JSON (no de una afirmación del modelo); los totales coinciden con la tabla (±0,01 EUR; ±0,01 pp); **22 alertas** activas para septiembre sin AR vencido; el Excel se abre sin reparación, el gráfico usa sus datos y cada alerta incluye regla, clave, severidad, valor, unidad, evidencia, período/corte; `ejecucion.json` registra las huellas (SHA-256) de las entradas y del Excel.

> Sobre los recuentos de comprobaciones: el **264.238** que citamos procede de la **validación técnica independiente** del motor (ejecución directa sobre los lotes con comparación por clave). El número de comprobaciones que verás en tu `ejecucion.json` es el registrado en **tu ejecución** y puede variar entre ejecuciones: compáralo por familia de control, no como literal.

### Paso 4 — Lote 2: cierre octubre (chat nuevo del agente)

**Dónde:** **chat nuevo del mismo agente**, sin cambiar instrucciones y **sin adjuntos del lote 1**.
**Archivos:** los 7 del lote-02 (corte 2026-10-31). **Prompt:** el mismo del paso 3.

**Resultado esperado:** `COMPLETO_PARA_REVISION`, código 0, `HST_Reporting_2026-10.xlsx` y `ejecucion.json`, con **45 alertas** para octubre, entre ellas AR_1_30 con **8 líneas por 112.399,32 EUR** y cero AR_30. Indicadores del cierre de octubre 2026 (referencia validada, EUR; el forecast comparador es el **snapshot de 30/09/2026**):

| Concepto | Actual | Budget | Forecast (30/09) |
|---|---:|---:|---:|
| Ingresos | 480.620 | 468.100 | 490.062 |
| Coste directo | 462.629 | 341.713 | 356.737,26 |
| Margen bruto | 17.991 | 126.387 | 133.324,74 |
| GM % | 3,74 | 27,00 | 27,21 |
| Gastos operativos | 109.148 | 36.000 | 37.000 |
| Resultado operativo | −91.157 | 90.387 | 96.324,74 |

**Comprobación antes de continuar:** los totales del PnL del Excel coinciden con la tabla; alertas contrastadas por clave, no solo por recuento; sin adjuntos ni resultados del lote 1.

### Paso 5 — Lotes 3 y 4: entradas incorrectas (chat nuevo para cada uno)

**Dónde:** **un chat nuevo por lote**.
**Lote 3** (entrada incompleta): adjunta solo sus 6 archivos (falta `04_operaciones.xlsx`). **Lote 4** (período incorrecto): adjunta sus 7 archivos (el CSV operativo es de septiembre aunque `solicitud.txt` pida octubre). **Prompt:** el mismo.

**Resultado esperado** (ambos ensayados): estado **`PARCIAL_BLOQUEADO`**, código de salida **2**. El Excel que genera el motor se llama **`HST_Reporting_<periodo>_parcial.xlsx`** (sufijo `_parcial` en lugar del período sin validar) y es un **diagnóstico sin cifras financieras definitivas**, junto a `ejecucion.json`:

- **Lote 3**: el motor detecta la ausencia de `04_operaciones.xlsx`; cargabilidad no calculable y WIP no contrastado; el Excel es un **diagnóstico sin cifras financieras definitivas**.
- **Lote 4**: el motor comprueba la fecha interna del CSV contra el corte solicitado y bloquea: un libro multiperíodo válido no sustituye al CSV de corte correcto.

Interpretación correcta: el código 2 **no es un fallo**, es el comportamiento previsto ante entradas ausentes o incompatibles (el código 3 sí indicaría error técnico de ejecución). Un «diagnóstico» es una respuesta correcta; ninguna cifra no validada debe publicarse. No corrijas los adjuntos para «conseguir» un informe completo.

**Comprobación antes de continuar:** estado/código leídos del JSON; los controles dependientes aparecen como no ejecutados (N/D); se identifica qué fuente falta o está mal y cómo resolverlo.

### Paso 6 — Alternativa si no hay agente nativo o el motor no puede ejecutarse

- **Sin agente nativo**: chat normal o proyecto con las instrucciones exactas del agente (`P05/configuracion-agente.md`) pegadas al inicio, el contrato adjunto y el lote local. Es equivalente lógico del cálculo; no demuestra ni agente ni skill nativa. Registra la limitación.
- **Sin ejecución de código disponible**: la ejecución real del motor queda `NOT_RUN`. Puedes repasar los procedimientos y las salidas esperadas de este documento, pero **no declares la práctica ejecutada**. Informa al instructor; no aceptes salidas simuladas.
- **Fallback local (avanzado, opcional)**: en un equipo con Node.js 20+, los scripts de la skill pueden ejecutarse localmente sobre la carpeta del lote (el ZIP de la skill incluye su procedimiento). Es equivalente al motor, no a la integración en Business.

### Paso 7 — Diseño de ejecución mensual (mismo agente, diseño sin ejecución)

**Dónde:** chat del agente. **No actives ninguna automatización.**
**Prompt:**

```text
Propón un procedimiento mensual para ejecutar este reporting en un entorno corporativo. Indica entradas, condición de inicio, verificación de disponibilidad y período, responsables, qué hacer ante datos ausentes o incorrectos, revisión humana, evidencias y permisos mínimos. No programes tareas ni envíes notificaciones; describe solamente el diseño.
```

**Resultado esperado:** un diseño con fuentes autorizadas, condición de inicio (ficheros completos y del corte), responsables, tratamiento de ausencias, revisión humana y permisos mínimos de solo lectura. Elementos a comprobar en la interfaz (sin activar): la opción de programación del agente y los paneles de consumo/límites. Si un botón crea accidentalmente una tarea de prueba, elimina **solo** esa tarea.

## 6. Errores conocidos y su resolución

| Síntoma | Causa | Qué hacer |
|---|---|---|
| El modelo «genera» un informe sin ejecutar el motor | Ignora la prioridad del script | Recuerda el paso de configuración: «no improvises ni reescribas el motor»; exige `ejecucion.json` |
| El Excel del motor no se abre | Descarga incompleta | Vuelve a descargar; comprueba el SHA-256 declarado en el JSON |
| El estado se declara «aprobado» | Confusión validación/aprobación | `COMPLETO_PARA_REVISION` nunca es aprobación; la revisión es humana |
| El lote 4 «funciona» y calcula | El motor no comprobó el corte | No debería ocurrir; si ocurre, documenta el fallo: es un hallazgo |
| Se reutilizan adjuntos del lote anterior | Chat no nuevo o memoria financiera activa | Cada lote en chat nuevo; las instrucciones lo prohíben expresamente |
| Sin Node disponible | Entorno sin ejecución de código | Alternativa del paso 6; marca la ejecución como NOT_RUN |

## 7. Aplicación a situaciones profesionales reales

- El patrón **motor versionado + agente intérprete** es el diseño recomendado para cualquier cierre automatizado: las reglas críticas viven en código probado y versionado; el modelo prepara la explicación financiera, no el cálculo.
- Los **códigos de salida** (0 completo para revisión, 2 bloqueo por entradas, 3 error técnico) son el lenguaje que tu equipo de IT esperaría de un proceso de cierre: estados explícitos en lugar de un informe «optimista».
- La **evidencia JSON** (huellas de entradas, controles ejecutados, cobertura por regla) es exactamente la trazabilidad que pediría tu auditoría interna sobre un cierre automatizado.
- El **diseño de recurrencia** del paso 7 (condición de inicio, responsables, tratamiento de ausencias, permisos mínimos) es el guion que deberías presentar antes de programar cualquier reporting automático en tu organización.

## Registro de estado

- **Ensayado**: el motor (skill 1.0.0-rc1) fue validado fuera de ChatGPT sobre los cuatro lotes con comparación por clave, valores, unidades y severidad (26 familias, 264.238 comprobaciones en el cierre de septiembre; estados 0/0/2/2 según lote). Los cuatro lotes se ejecutaron nativamente en ChatGPT Business durante la preparación del curso: los cierres septiembre/octubre devolvieron `COMPLETO_PARA_REVISION` con 22 y 45 alertas, y los lotes diagnóstico devolvieron `PARCIAL_BLOQUEADO` con código 2 (evidencias de las conversaciones originales; la consolidación posterior no reabrió los binarios).
- **Revisado documentalmente**: la importación nativa del ZIP de la skill y la apertura visual del Excel en Business no constan como pruebas formales separadas (el motor sí se ejecutó nativamente); si tu entorno no ejecuta el script, aplica la alternativa y registra la limitación.
- **Nota de versión**: la diferencia de presentación GM% 35,93 % frente a 35,92 % entre referencias está dentro de la tolerancia docente (±0,01 pp); no la trates como discrepancia.
