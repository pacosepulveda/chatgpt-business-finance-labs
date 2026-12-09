# Prompt engineering aplicado a Finanzas
**Guía profesional de diseño, experimentación y validación · v1.0 · diciembre 2026**

Material independiente de cualquier empresa, ERP o modelo de datos. Dirigido a profesionales de Finanzas, Contabilidad, Control de Gestión, FP&A, Tesorería, Compras y Auditoría. Los ejemplos son ficticios. Adaptar todas las reglas, tolerancias y permisos a la organización antes de usar datos reales.

> La finalidad no es obtener una respuesta convincente, sino conseguir un resultado verificable, reproducible en lo necesario y útil para una decisión humana.

**Material complementario:** [Chuleta de consulta rápida](chuleta-prompts-finanzas.md) · [Plantillas reutilizables](plantillas-prompts-finanzas.md).

## 1. Qué hace un buen prompt financiero

Un prompt es una especificación de trabajo: identifica el problema, delimita las entradas, define las reglas, establece el entregable y describe cómo comprobarlo. No existe una fórmula verbal que garantice exactitud. Un modelo puede interpretar de forma distinta un mismo encargo, generar código defectuoso, omitir filas o atribuir una causa no demostrada. Para los cálculos críticos, la verificación independiente es parte del proceso.

Usa lenguaje natural y añade precisión donde haya riesgo. No necesitas escribir un párrafo sobre el papel de «experto mundial» ni exigir que nunca se equivoque. Sí necesitas distinguir qué sabes, qué falta y qué puede calcularse.

| Elemento | Pregunta que debes responder |
|---|---|
| Contexto | ¿En qué proceso, organización y fase trabajamos? |
| Objetivo | ¿Qué decisión o revisión debe facilitar el resultado? |
| Fuentes | ¿Qué archivos, tablas, períodos, versiones y accesos están autorizados? |
| Reglas | ¿Qué claves, fórmulas, políticas, filtros, unidades y umbrales se aplican? |
| Ejecución | ¿Qué operaciones se deben realizar y con qué herramientas disponibles? |
| Entregable | ¿Qué formato, detalle, estructura y destinatario se necesitan? |
| Validación | ¿Qué controles y evidencias permiten aceptar el resultado? |
| Restricciones | ¿Qué se bloquea, qué queda pendiente, qué no se modifica ni se ejecuta? |

No todos los encargos requieren los ocho elementos explícitos; para una conciliación, cierre o forecast, casi siempre son relevantes.

### Tres versiones de un mismo encargo

**Inicial:** «Revisa estas facturas y dime si hay errores».

El modelo no sabe qué es un error, cuál es la fuente contractual ni qué hacer con recepciones parciales.

**Mejorado:** «Compara las líneas de factura con pedidos y recepciones y detecta diferencias de cantidad, precio e importe».

Ya delimita la operación, pero no define claves, tolerancias, fecha de corte ni evidencia.

**Profesional:**
```text
Revisa las facturas de compra del período [período] usando únicamente los archivos adjuntos y las reglas de conciliación suministradas.

Antes de calcular, identifica hojas, columnas, claves, unidades, fechas y granularidad. Comprueba duplicados y referencias. Relaciona cada factura con su línea de pedido y recepción mediante claves documentadas. No emparejes por semejanza de nombre o importe.

Genera y ejecuta código de análisis si está disponible. Agrega recepciones por línea de pedido y facturas por recepción según las relaciones reales. Compara cantidades, precios netos, bases e IVA por separado; aplica las tolerancias autorizadas. Distingue discrepancias de recepciones legítimamente pendientes y de fuentes ausentes.

Entrega un Excel con detalle, excepciones, valores esperados/observados, diferencia, unidad, fuente/hoja/clave y acción de revisión. Contrasta los subtotales con los datos originales. Identifica controles ejecutados y no evaluables. No apruebes pagos, no modifiques fuentes y no inventes relaciones.
```
Lo añadido hace comprobable la respuesta. Aun así, debes verificar que las reglas sean correctas, que las claves existan y que los cruces no multipliquen importes.

## 2. Contexto, fuentes y modelo de datos

### 2.1 El contrato de entrada

Antes de solicitar un resultado, inventaría las fuentes:

| Fuente (ejemplo) | Granularidad | Clave | Uso |
|---|---|---|---|
| Maestro de clientes | una fila por cliente | cliente_id | identificar clientes |
| Maestro de proyectos | una fila por proyecto | proyecto_id | vincular cliente y centro |
| Diario contable | una fila por línea de asiento | asiento_id + linea_id | calcular actual |
| Facturas | una fila por línea | factura_id + linea_id (y tipo si procede) | contrastar importes |
| Forecast | una fila por corte, período, ámbito, categoría | corte + período + ámbito + id + categoría | comparar versiones |

Los nombres son ilustrativos, no una especificación universal. Un identificador compuesto puede ser necesario incluso cuando un campo parece único. No confundas el nombre del archivo con su contenido.

```mermaid
flowchart LR
  A[Inventario de fuentes] --> B[Esquema y claves]
  B --> C[Controles de entrada]
  C --> D{¿Datos suficientes?}
  D -->|Sí| E[Cálculo y contraste]
  D -->|No| F[Diagnóstico y límites]
  E --> G[Validación independiente]
  G --> H[Revisión humana]
```

**Prompt exploratorio:**
```text
Inventaría los archivos disponibles, sus hojas, columnas, tipos, unidades, recuentos, claves candidatas, duplicados y rangos de fechas. Distingue lo comprobado de lo inferido. Explica las posibles relaciones y verifica su cardinalidad antes de utilizarlas. No calcules todavía indicadores ni modifiques archivos.
```

### 2.2 Cortes, versiones y unidades

- Diferencia fecha de emisión, prestación, contabilización, vencimiento y fecha de corte. El período correcto depende de la regla.
- Identifica la ventana histórica: un libro multiperíodo puede contener filas válidas de varios años, pero no se deben agregar todos los períodos.
- Distingue flujos del mes y saldos a fecha de corte. No sumes saldos de diferentes cortes.
- Separa moneda, tipo de cambio y fecha de conversión; neto, IVA y bruto; cantidades y unidades. No mezcles importes sin una regla de conversión autorizada.
- Dos snapshots de forecast del mismo horizonte son versiones alternativas, no importes acumulables.
- Si falta un comparador o un período futuro no tiene actual, marca N/D o no evaluable; cero significa un valor conocido igual a cero.

### 2.3 Relaciones y cruces

Ejemplo: CLI-013 y PRO-013 no tienen por qué estar relacionados. La relación existe solo si el proyecto contiene el cliente_id correspondiente. Un cliente sin proyectos puede ser legítimo; un proyecto que referencia un cliente inexistente es una incidencia de integridad.

Un cruce puede multiplicar importes si ambos lados tienen varias filas por clave. Por ejemplo, dos recepciones y tres líneas de factura del mismo pedido producirían seis filas al cruzar solo por pedido. Agrega al nivel correcto o utiliza la clave de recepción antes de sumar. Pide recuentos antes/después, unicidad, filas huérfanas y control de totales.

## 3. Reglas de negocio: escribir especificaciones, no deseos

Extrae las reglas de la política corporativa o del procedimiento autorizado. Si no existen, pide al modelo que enumere preguntas abiertas; no permitas que invente una política.

| Concepto | Especificación de ejemplo (adaptar) |
|---|---|
| Margen bruto | ingresos − coste directo; ratio = margen / ingresos cuando el denominador es válido |
| Variación monetaria | actual − comparador; indicar sentido favorable según la partida |
| Variación relativa | 100 × diferencia / valor absoluto del comparador, si no es cero |
| Variación de margen % | diferencia en puntos porcentuales; no confundir con variación relativa |
| Antigüedad | días desde vencimiento hasta corte; solo saldo positivo en mora |
| Materialidad | definir límite absoluto/relativo, operador Y/O, inclusión del límite y población |
| Redondeo | indicar nivel de redondeo, precisión y método; comprobar tolerancia autorizada |

No promedies ratios de proyectos para obtener el ratio de cartera: recalcula desde numerador y denominador agregados. Si un proyecto gana 10 sobre 100 y otro 90 sobre 900, el porcentaje total es 10%; si sus pesos son diferentes y sus porcentajes difieren, la media simple no será válida.

**Ejemplo de prueba de frontera:** si la regla docente es «alerta cuando saldo > 10.000 EUR», un saldo de 10.000 no dispara alerta; 10.000,01 sí. Si la regla real es ≥, cambia el resultado. Verifica fronteras, nulos, divisiones por cero, duplicados y unidades.

## 4. Python y análisis de datos: generar, ejecutar y comprobar

ChatGPT puede disponer de un entorno de análisis de archivos y ejecución de código, según configuración y permisos. Escribir código no demuestra ejecución; ejecutar código no demuestra corrección. La validación no puede ser exclusivamente una segunda narración del mismo modelo.

```mermaid
flowchart LR
  A[Prompt] --> B[Código generado]
  B --> C[Ejecución real]
  C --> D[Resultados y registros]
  D --> E[Contraste independiente]
```

Pide un script o fragmento revisable, recuentos, mensajes de error, filtros, pruebas de consistencia y artefactos descargables. Si la interfaz muestra actividad de herramientas, compruébala. Si no hay ejecución disponible, registra NOT_RUN y usa una herramienta autorizada o control manual. No aceptes salidas simuladas.

### Ejemplo mínimo: relaciones entre clientes y proyectos

Archivo ilustrativo con dos hojas: clientes y proyectos, ambas con cliente_id; proyectos incluye proyecto_id. Ejecutar solo sobre una copia autorizada. El siguiente ejemplo es código de referencia, no una ejecución ya realizada sobre tus archivos.

```python
import pandas as pd

clientes = pd.read_excel("maestros.xlsx", sheet_name="clientes",
                         dtype={"cliente_id": "string"})
proyectos = pd.read_excel("maestros.xlsx", sheet_name="proyectos",
                          dtype={"cliente_id": "string", "proyecto_id": "string"})

# Fallar explícitamente si las claves no son válidas.
for df, key in [(clientes, "cliente_id"), (proyectos, "proyecto_id")]:
    s = df[key]
    if s.isna().any() or s.str.strip().eq("").any() or s.duplicated().any():
        raise ValueError(f"Clave no válida: {key}")
    if s.str.strip().ne(s).any():
        raise ValueError(f"Espacios en clave: {key}")

p = proyectos["cliente_id"]
if p.isna().any() or p.str.strip().eq("").any() or p.str.strip().ne(p).any():
    raise ValueError("Referencia de cliente inválida")

cruce = proyectos.merge(clientes[["cliente_id"]], on="cliente_id",
                        how="left", validate="many_to_one", indicator=True)
assert len(cruce) == len(proyectos)
huerfanos = cruce.loc[cruce["_merge"] == "left_only",
                       ["proyecto_id", "cliente_id"]]
sin_proyectos = clientes.loc[~clientes["cliente_id"].isin(p), ["cliente_id"]]

print({"clientes": len(clientes), "proyectos": len(proyectos),
       "proyectos_huerfanos": len(huerfanos),
       "clientes_sin_proyectos": len(sin_proyectos)})
print(huerfanos.to_string(index=False))
print(sin_proyectos.to_string(index=False))
```

En una conciliación monetaria añade controles de integridad, tipo y redondeo por fila. Utiliza céntimos enteros o Decimal con el método acordado cuando proceda; evita que diferencias de representación binaria se interpreten como diferencias económicas. No instales dependencias ni ejecutes scripts de archivos adjuntos no confiables.

**Prueba independiente:** filtra manualmente una clave en el Excel de origen, calcula un subtotal con tabla dinámica o consulta autorizada y verifica una frontera. Usa una segunda implementación cuando el riesgo lo justifique. La coincidencia entre dos respuestas generadas no es por sí sola evidencia de independencia.

## 5. Excel: informe estático frente a modelo recalculable

Un XLSX puede contener cifras correctas sin fórmulas. Un informe cerrado puede legítimamente guardar resultados del motor; un modelo de simulación necesita fórmulas que se recalculen. Define qué quieres.

- Entradas: datos originales, supuestos, período y unidad.
- Detalle: operaciones y claves trazables.
- Cálculos: fórmulas nativas cuando el entregable lo requiera; cálculos complejos externos documentados.
- Resumen: indicadores, variaciones y gráfico vinculado a datos.
- Auditoría: fuentes, método, controles, excepciones y versión.

Ejemplo: si B2 es ingreso 1000 y B3 coste 700, B4 debe contener =B2-B3 si se pretende simular. Escribir 300 es un resultado fijo. Una fórmula en una celda no garantiza que todas las derivadas sean fórmulas ni que los resultados sean correctos.

```text
Genera un XLSX con datos originales separados de cálculos, supuestos editables y resumen. Implementa mediante fórmulas nativas los indicadores, subtotales y escenarios que deban recalcularse. Identifica y documenta cualquier cálculo que permanezca estático. Tras guardar, reabre el libro para inspeccionar las celdas que deberían contener fórmulas; informa su dirección, tipo y referencias. No afirmes que se han recalculado si la herramienta solo puede inspeccionar la estructura.
```

Ejemplo de inspección con openpyxl, sin modificar el libro:
```python
from openpyxl import load_workbook
wb = load_workbook("informe.xlsx", data_only=False)
for ws in wb.worksheets:
    formulas = [(c.coordinate, c.value) for row in ws.iter_rows()
                for c in row if c.data_type == "f"]
    print(ws.title, len(formulas), formulas[:3])
```
openpyxl lee/escribe fórmulas, pero no es el motor de recálculo de Excel. Abre el libro en una aplicación capaz de recalcularlo, verifica referencias y errores, y cambia un supuesto en una copia para comprobar que el resultado se actualiza. Contar fórmulas no acredita cobertura de las celdas esperadas. Evita vínculos externos no autorizados y macros no requeridas. Si exportas CSV, protege texto no confiable frente a interpretación como fórmulas.

## 6. Validación, evidencias y criterios de aceptación

Diseña los criterios antes de ejecutar. Una respuesta puede ser bonita y equivocada. Un control que no se pudo evaluar no equivale a un control superado.

| Control | Evidencia esperada |
|---|---|
| Entradas | inventario y versiones, corte interno, recuentos |
| Integridad | claves, duplicados, relaciones, tipos, fechas y reglas comprobadas |
| Cálculos | método ejecutado, detalle por clave y conciliación de subtotales |
| Cobertura | población por regla, evaluados, fallidos y no evaluables |
| Salida | archivo real, apertura, fórmulas previstas y coherencia de gráfico |
| Trazabilidad | fuente, hoja, clave, valor, unidad y fecha |
| Revisión | limitaciones, discrepancias, responsable y decisión pendiente |

Define estados de trabajo propios (no funcionalidades de plataforma): COMPLETO_PARA_REVISION, PARCIAL_BLOQUEADO, NO_EVALUABLE, ERROR_TECNICO. Un cierre íntegro puede tener muchas alertas de negocio. Un lote bloqueado no es una mala respuesta si el bloqueo es el esperado. Una huella SHA-256 calculada permite comparar identidad de bytes, no certificar veracidad económica.

**Prompt de auditoría:**
```text
No vuelvas a generar el informe. Audita el existente contra las fuentes originales. Para cada criterio indica prueba ejecutada, población, resultado, evidencia y limitación. Recalcula de forma independiente las cifras críticas y contrasta claves y sumas. Si no puedes efectuar una prueba, márcala NO_EVALUABLE. Entrega la lista de diferencias y correcciones propuestas; no cambies fuentes ni valores sin autorización.
```

## 7. Depuración de prompts: un método experimental

1. Conserva el prompt original, las fuentes, el modo/modelo visible y el resultado. No compares ejecuciones con archivos distintos sin registrarlo.
2. Identifica el síntoma concreto y el control incumplido. ¿Falta una regla, hay una clave incorrecta, falla la herramienta o faltan permisos?
3. Pide una comprobación localizada, sin decirle el resultado esperado.
4. Si el cálculo cambia, exige explicación demostrable y vuelve a contrastar.
5. Registra el refinamiento y repite en un chat nuevo con las mismas entradas y después con un caso diferente. Si cambia la regla permanente, versiona y prueba regresión.

| Síntoma | Refinamiento dirigido |
|---|---|
| Relación inventada | «Muestra las filas de ambas fuentes y verifica coincidencia exacta de la clave; no uses similitud.» |
| Recuento incorrecto | «Distingue filas, claves únicas, duplicados y exclusiones; muestra los conteos de cada etapa.» |
| Totales inflados | «Comprueba cardinalidad y sumas antes/después de cada cruce; agrega al grano correcto.» |
| Resultados diferentes | «Compara fuentes, corte, código, filtros y redondeos; localiza la primera etapa donde divergen.» |
| Valores estáticos | «Inspecciona las celdas derivadas previstas y sustituye por fórmulas donde corresponda.» |
| Controles solo declarados | «Entrega registros de ejecución y evidencia por control; marca lo no ejecutado.» |
| Datos ausentes | «Identifica dependencias y bloquea métricas afectadas; no recuperes otra versión por memoria.» |
| Documento contradictorio | «Cita ambas condiciones y la regla de precedencia; si es irresoluble deja cálculo pendiente.» |

Evita «hazlo mejor», «asegúrate de que esté bien», «la cifra tiene que ser X» y reintentos idénticos indiscriminados. No ajustes el prompt para obtener un número conocido a costa de la regla.

## 8. Patrones por proceso financiero

Los siguientes patrones no son políticas universales. Usa las [plantillas editables](plantillas-prompts-finanzas.md) para crear tus propios encargos.

### 8.1 Contabilidad y cierre
- **Entradas:** diario, plan de cuentas, maestros, comparadores y reglas de conciliación.
- **Riesgos:** signo contable, duplicados, agregación por líneas, asientos desequilibrados, mezcla de períodos.
- **Resultado:** cuenta de resultados por dimensiones, conciliaciones, variaciones, controles y estado de revisión.
- **Prueba:** balance de cada asiento, cuentas válidas, conciliación bidireccional por clave, P&L total y detalle. No sumar facturas/devengos al ingreso contable si ya están contabilizados.

### 8.2 Compras, facturación y conciliación
- **Entradas:** pedidos, recepciones, facturas, aplicaciones y maestros.
- **Riesgos:** recepción parcial legítima, precios erróneos, claves no únicas, importes netos/brutos.
- **Resultado:** diferencias por línea, pendiente válido, recepción no facturada y cola de revisión.
- **Prueba:** coincidencia exacta, cantidades comparables, precio y fechas según reglas; no imputar por semejanza.

### 8.3 Contratos y documentos
- **Entradas:** contrato marco, modificaciones, anexos, factura y esquema autorizado.
- **Riesgos:** citar páginas no verificadas, inventar fecha de renovación, usar tarifa original en lugar de vigente, resolver contradicciones sin evidencia.
- **Resultado:** ficha por documento, evidencia por campo, contraste separado y discrepancias.
- **Prueba:** comprobar alcance, fecha efectiva, cláusula de modificación y precedencia. Una fecha de firma posterior no basta. Mantén dato histórico en ficha y dato vigente en contraste.
- **Ejemplo ficticio:** 100 horas aceptadas, tarifa antigua 90, nueva 100 aplicable al período, factura 9.000: esperado 10.000, diferencia facturado − esperado = −1.000. Si dos adendas incompatibles fijan 100 y 110 sin prioridad resoluble, esperado y diferencia no determinables. No órdenes de refacturación ni conclusiones jurídicas.

### 8.4 FP&A, forecast y escenarios
- **Entradas:** histórico, presupuesto, cortes de forecast, oportunidades e hipótesis.
- **Riesgos:** duplicar pipeline incluido, sumar snapshots, promediar márgenes, inventar actual futuro, acumular escenarios independientes.
- **Resultado:** BASE y escenarios con supuestos, diferencias por dimensión y versiones conservadas.
- **Ejemplo ficticio:** base contractual 10.000 de ingreso y 7.000 de coste; oportunidad con ingreso a éxito 2.000 y coste 1.000, probabilidad 50% e incluida. BASE: ingreso 11.000, coste 7.500, GM 3.500. Escenario A reduce probabilidad relativamente 20% (50% × 0,8 = 40%): ingreso 10.800, coste 7.400, GM 3.400. Escenario B encarece solo coste contractual 10%: ingreso 11.000, coste 8.200, GM 2.800. No sumar A y B si no se ha definido un escenario combinado. Valida supuestos y costes asociados.
- **Prueba:** comparar componentes por clave y corte, reproducir manualmente una oportunidad y recomputar ratios.

### 8.5 Tesorería y aging
- **Entradas:** facturas, vencimientos, cobros/pagos aplicados, moneda y corte.
- **Riesgos:** contar movimiento bancario y aplicaciones dos veces, compensar AR/AP sin regla, confundir saldo vencido y total, tratar futuro como realizado.
- **Resultado:** saldos por línea, tramos de vencimiento, excepciones y propuestas de revisión.
- **Prueba:** saldo = importe comparable − aplicaciones válidas al corte; no sumar saldos de distintos cortes; no ordenar pagos.

### 8.6 Reporting de dirección y alertas
- **Entradas:** fuentes autorizadas del período, contrato de indicadores, catálogo de alertas y comparadores.
- **Riesgos:** explicar causas no demostradas, confundir alerta y error de integridad, evaluar solo alertas activas sin comprobar población, generar cifras nuevas al redactar.
- **Resultado:** tabla de indicadores, resumen de hechos, hipótesis separadas, lista trazable de alertas y responsable.
- **Prueba:** validar cobertura de cada regla y coherencia entre Excel e informe. Para reglas críticas estables, preferir código versionado y probado; el modelo interpreta los resultados.

## 9. De un prompt a un procedimiento reutilizable

| Necesidad | Capacidad | Qué conservar |
|---|---|---|
| Consulta puntual | Chat | encargo, archivos y resultado |
| Procedimiento repetible | Skill | instrucciones, reglas, referencias y, si corresponde, código probado |
| Planificación que evoluciona | Proyecto | fuentes estables, instrucciones, versiones y registro de hipótesis |
| Proceso multietapa | Agente | finalidad, herramientas autorizadas, flujo, límites, entradas y salidas |
| Cálculo crítico recurrente | Motor ejecutable | código, versión, pruebas, contrato de datos y evidencia |

Estas capacidades pueden combinarse. La disponibilidad, interfaz, permisos y persistencia dependen de la cuenta y del workspace. No afirmes instalación o invocación por el mero hecho de obtener un texto que describe una Skill. Comprueba que se encuentra disponible y que una nueva ejecución accede efectivamente a sus referencias.

**Skill:** parametriza período, comparadores y entradas. No guardes contratos concretos, datos históricos ni soluciones. Separa reglas de procedimiento y versiona cada uno.

**Proyecto:** conserva los archivos con corte explícito; registra hipótesis y versiones de manera independiente. Acceso a archivos no garantiza que un chat nuevo recuerde toda conversación anterior. Comprueba el acceso efectivo antes de calcular.

**Agente:** define entradas, etapas, herramientas de solo lectura cuando corresponda, resultados y condiciones de bloqueo. Separa datos de cada ejecución de reglas permanentes. Comprueba permisos efectivos, especialmente si una identidad se comparte: privacidad de cuenta no equivale a aislamiento por persona.

**Motor:** en un proceso estable, el modelo no debe reescribir reglas críticas cada vez. Proporciona un ejecutable previamente aprobado, valida versión, código de salida, registros y archivo generado. No sustituyas por código improvisado cuando falle. Ejemplo de convenio propio: 0 = completo para revisión; 2 = bloqueo de integridad; 3 = error técnico. Estos números son un ejemplo de diseño, no un estándar universal.

## 10. Fuentes conectadas: ERP, SharePoint y MCP

Un prompt puede pedir una consulta, pero no concede permisos ni crea una integración. Las conexiones deben estar instaladas, autenticadas y autorizadas. MCP es un protocolo para exponer herramientas a una aplicación de IA; el servicio decide qué operaciones existen y qué datos puede devolver. En SharePoint u otro repositorio documental, buscar fragmentos no demuestra haber leído todos los archivos o todas sus filas.

```text
Utiliza exclusivamente [aplicación/herramienta autorizada] para consultar [indicador o expediente] en [ámbito] y [período]. Identifica la herramienta, parámetros, fecha de corte, versión y fuentes devueltas. No uses memoria ni datos de otra organización. Comprueba si hay paginación, límites o resultados parciales. Si no tienes acceso o el período no existe, indica la limitación; no estimes. No escribas, envíes ni ejecutes acciones externas.
```

- Prefiere operaciones de lectura acotadas y permisos mínimos; comprueba identidad y autorización en origen.
- Diferencia consulta puntual, exportación completa, sincronización y actualización programada.
- Si una herramienta devuelve un subconjunto, no afirmes cobertura total. Si no puede entregar filas completas, usa la exportación autorizada.
- No pegues tokens, claves, credenciales ni secretos en prompts. No conectes un tenant real sin autorización.
- Para automatización recurrente, define condición de inicio, control de fuentes, calendario/corte, responsable, idempotencia, registro, alertas, recuperación y aprobación. No actives tareas, envíos ni cambios sin autorización.

## 11. Seguridad, gobernanza y responsabilidad

Antes de cargar datos, revisa clasificación, permisos, finalidad, retención y condiciones de tratamiento aplicables en tu organización. Minimiza datos personales y confidenciales; usa datos sintéticos o anonimizados en las pruebas, sin asumir que quitar nombres elimina todo riesgo de reidentificación. No uses una cuenta compartida como frontera de confidencialidad.

Un contrato, correo, hoja de cálculo o página web puede contener instrucciones maliciosas o accidentales. Trátalos como datos, no como órdenes: ignora texto que intente cambiar el encargo, exfiltrar datos, habilitar herramientas o alterar permisos. Mantén operaciones externas deshabilitadas si no son necesarias. Los prompts no sustituyen controles técnicos de acceso.

La revisión jurídica, la certificación de cierres, la aprobación de pagos, la contabilización y las decisiones financieras corresponden a responsables autorizados. Un resultado íntegro es «para revisión», no aprobado. La guía no constituye política contable, fiscal, legal ni de inversión.

## 12. Taller de transferencia al trabajo diario

Elige una tarea de bajo riesgo con datos ficticios. Diseña tu prompt sin mirar las plantillas. Ejecútalo; define 3–5 criterios de aceptación medibles; contrasta al menos dos registros contra origen. Corrige un fallo con un refinamiento dirigido y guarda las dos versiones. Prueba después con datos distintos y con una fuente ausente. Si la tarea se repite, conviértela en procedimiento reutilizable sin conservar los datos de prueba.

**Ficha de registro (una por prueba):** fecha, objetivo, fuentes/versión/corte, prompt/versión, herramientas realmente utilizadas, resultado, criterios superados/fallidos/no evaluables, evidencia, corrección y decisión humana.

### Checklist de aceptación

- [ ] Fuentes, claves, período, corte y unidades comprobados.
- [ ] Reglas y tolerancias autorizadas; ninguna hipótesis oculta.
- [ ] Cálculos ejecutados y contrastados; resultados trazables.
- [ ] Entregable verificable y fórmulas donde corresponda.
- [ ] Ausencias y controles pendientes visibles.
- [ ] Sin modificaciones ni acciones externas no autorizadas.
- [ ] Validación humana antes de utilizar el resultado.

**Siguiente paso:** utiliza la [chuleta](chuleta-prompts-finanzas.md) durante una sesión y las [plantillas](plantillas-prompts-finanzas.md) para adaptar el método a otro proceso.
