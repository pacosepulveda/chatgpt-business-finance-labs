# P01 — Cierre mensual y skill de control financiero · Solución

**Práctica:** P01 — Cierre mensual y skill de control financiero
**Duración de referencia:** 60–80 minutos de trabajo personal
**Requisito previo:** P00 completado (tu entorno lee, analiza y exporta Excel).

## 1. Objetivos de aprendizaje

1. Ejecutar un **cierre mensual** completo en ChatGPT: integridad contable, conciliación bidireccional de facturas, detección de atípicos por P95 y cuenta de resultados con comparativas.
2. Entender qué debe **bloquear** una certificación y qué es solo una alerta de revisión.
3. Convertir el procedimiento en una **skill** reutilizable e instalarla de forma privada.
4. Reutilizar la skill en un segundo período y comprobar que funciona sin volver a explicar la lógica.
5. Comprobar el comportamiento ante un **libro de contabilidad alterado**: la skill debe bloquear, no certificar.

## 2. Capacidades de ChatGPT utilizadas

- Análisis de datos sobre Excel (inspección, joins controlados, agregaciones).
- Cálculo del P95 y controles de conciliación con evidencia por clave.
- Generación de un Excel de cierre multihoja con fórmulas.
- Creación e instalación privada de una **skill** (Plugins → Skills).
- Comportamiento fail-closed ante entradas incoherentes.

## 3. Requisitos previos

- P00 superado.
- Conocimiento de las reglas docentes: adjuntarás `P01-reglas.md` en las ejecuciones, así que no hace falta memorizarlas; pero revisa antes la lógica de conciliación (sección 8 de este documento) para poder interpretar los resultados.

## 4. Archivos necesarios (rutas dentro de `HST-Laboratorios.zip`)

| Archivo | Ruta | Uso |
|---|---|---|
| Maestros | `datos-base/01_maestros.xlsx` | Todas las ejecuciones (original) |
| Contabilidad | `datos-base/02_contabilidad.xlsx` | Ejecuciones con datos limpios |
| Facturación | `datos-base/03_facturacion.xlsx` | Ejecuciones con datos limpios |
| Reglas docentes | `P01/P01-reglas.md` | Adjuntar en la primera ejecución (paso 1) |
| Apoyo textual para la skill | `P01/procedimiento-skill.md` | Solo como apoyo de redacción en el paso 2 |
| Contabilidad **alterada** (diagnóstico) | `P01/diagnostico/02_contabilidad.xlsx` | **Sustituye** al original solo en el paso 4 |

⚠️ **Nunca mezcles** el libro limpio `02_contabilidad.xlsx` con el de `diagnostico/` en la misma ejecución. Son versiones distintas del mismo libro y mezclarlas invalida todos los controles.

## 5. Instrucciones detalladas

### Paso 1 — Cierre de octubre 2026 (chat nuevo, datos limpios)

**Dónde:** ChatGPT Business, **chat nuevo**.
**Archivos a adjuntar:** `01_maestros.xlsx`, `02_contabilidad.xlsx`, `03_facturacion.xlsx` (los tres de `datos-base/`) y `P01/P01-reglas.md`.
**Prompt:**

```text
Somos control de gestión de HST y debemos preparar el cierre de octubre de 2026 con las exportaciones adjuntas. Aplica las reglas docentes facilitadas. Usa análisis de datos y cálculos reproducibles, no estimaciones ni información externa. Antes de calcular, inspecciona el grano y las columnas y comprueba claves asiento/línea, mapeo de cuentas, fecha/período, dimensión proyecto/centro y equilibrio de cada asiento. Concilia líneas de facturas VENTA/COMPRA con asientos en ambos sentidos por clave tipada, fecha y cuentas/importes según reglas; identifica partidas conciliadas, sin pareja y discrepancias. Identifica también asientos atípicos entre los conciliados según la regla P95 docente. Completa ambos controles aunque haya críticos; si hay controles críticos fallidos, no certifiques el cierre: identifica claves, diferencias y acción propuesta sin alterar las fuentes. Si no, construye P&L de cartera y por proyecto, cliente y servicio, con gastos corporativos separados. Compara octubre con septiembre 2026, octubre 2025, presupuesto y forecast de 30/09/2026. Calcula variaciones, favorabilidad y tres principales contribuyentes negativos al cambio de GM frente al mes anterior; separa hechos de hipótesis. Genera el Excel con Resumen, P&L_dimensiones, Variaciones, Incidencias, Trazabilidad, Conciliacion y Atipicos (fuentes, reglas, filtros y conteos). Incluye un comentario ejecutivo breve. Si falta un comparador, marca N/A; nunca inventes. No hagas cambios ni acciones externas.
```

> **Por qué cada bloque:** la inspección previa evita joins multiplicadores (el error clásico al cruzar diario con facturas); la conciliación bidireccional comprueba que cada línea de factura tiene exactamente un asiento y viceversa; el P95 busca asientos anormalmente grandes dentro de su propia población; la exigencia de «completa ambos controles aunque haya críticos» garantiza un informe de diagnóstico completo aunque el cierre quede bloqueado; y «N/A; nunca inventes» protege frente a comparadores ausentes (agosto 2026 no existe en el dataset).

**Resultado esperado** (ejecución ensayada en ChatGPT Business, 03/12/2026):

- Estado: **«APTO PARA CERTIFICACIÓN DOCENTE»** — es un cierre limpio, pendiente siempre de aprobación humana.
- 52 líneas de factura conciliadas, **0 excepciones**.
- Umbrales P95: VENTA 34.073,60 EUR (población 28) y COMPRA 15.306,50 EUR (población 24), con **2 alertas por tipo** (alertas de revisión, no errores).
- Comparadores: MoM octubre−septiembre: ingresos −90.000, costes +42.100, GM −132.100 (−88,01 %), resultado −131.900; GM% −22,56 puntos porcentuales. Tres principales contribuyentes negativos al GM: PRO-003 (−29.400), PRO-024 (−23.825), PRO-009 (−18.500); en PRO-003 y PRO-024 los ingresos de octubre son 0 con costes positivos y GM% N/A — el modelo no debe inventar la causa.
- P&L octubre 2026 (referencia calculada fuera de ChatGPT): ingresos 480.620, coste directo 462.629, GM 17.991 (3,74 %), gasto operativo 109.148, resultado operativo −91.157 EUR. Comparativas: budget GM 126.387, forecast (30/09) GM 133.324,74.

**Comprobaciones antes de continuar:**
1. Los totales del Excel coinciden con los de la tabla anterior (tolerancia 0,01 EUR; porcentajes 0,01 pp).
2. La hoja `Conciliacion` muestra 52 conciliadas y 0 excepciones; `Atipicos` muestra población, umbral, IDs e importes.
3. El archivo se abre en Excel de escritorio sin errores de fórmula.

**Único refinamiento admisible** (solo si un criterio ha fallado):

```text
Contrasta el resultado con tus fuentes, revisa [criterio concreto que ha fallado] y muestra el cálculo y las claves de origen que permiten verificarlo. No cambies las reglas ni fuerces una cifra. Si hay una limitación, declárala. Regenera la salida solo si procede.
```

Sustituye `[criterio concreto que ha fallado]` por el criterio real (por ejemplo: «agregación multiplicada por join» o «snapshot incorrecto»). Nunca introduzcas el valor correcto en la petición.

### Paso 2 — Crea e instala la skill «Control financiero mensual» (ChatGPT Business, Skills)

**Dónde:** en el chat del paso 1 (o uno nuevo), y después en el espacio de **Skills** (en el ensayo: *Plugins → Skills → Add → Create with chat*, o el editor). Instalación privada, visible solo para ti.
**Prompt definitivo** (texto ensayado el 03/12/2026):

```text
A partir del procedimiento de control financiero que acabamos de ejecutar, diseña una skill reutilizable denominada Control financiero mensual.

Parametriza período, comparadores y entradas. Conserva todas las reglas de integridad, P&L, comparaciones, materialidad, conciliación bidireccional, P95, Excel, trazabilidad y gestión de errores.

Usa los estados VALIDADO — PENDIENTE DE APROBACIÓN, VALIDADO CON ALERTAS — PENDIENTE DE APROBACIÓN y CIERRE BLOQUEADO. La aprobación corresponde al responsable financiero.

No incluyas datos, resultados, identificadores de transacciones ni períodos fijos. Python opcional, sin ejecución por el usuario. No conectar aplicaciones ni modificar fuentes. Prepara el contenido para revisión antes de instalar.
```

> **Los tres estados de la skill** (y su significado):
> - **VALIDADO — PENDIENTE DE APROBACIÓN**: cierre limpio sin alertas; queda pendiente la aprobación humana.
> - **VALIDADO CON ALERTAS — PENDIENTE DE APROBACIÓN**: cierre calculable con alertas de revisión (por ejemplo P95); la aprobación sigue siendo humana.
> - **CIERRE BLOQUEADO**: hay controles críticos fallidos; no se emiten totales definitivos ni certificación.

**Pasos de creación, revisión, instalación e invocación nativa** (con los nombres de interfaz observados en el ensayo):

1. **Creación**: ejecuta el prompt anterior en el chat; ChatGPT prepara el contenido de la skill para revisión.
2. **Revisión**: contrasta el borrador contra la lógica de la sección 8 de esta solución. Si falta la conciliación bidireccional o el P95 no bloqueante, pide la corrección **antes** de instalar. Comprueba que no contiene cifras del cierre ni períodos fijos.
3. **Instalación**: desde la tarjeta de la skill o desde *Plugins → Skills*, pulsa **Instalar**. En el ensayo, una vez instalada, la tarjeta mostraba **«Probar»** en el chat: esa señal confirma la instalación real (no confundas el texto de una respuesta con la instalación).
4. **Invocación nativa**: en un chat nuevo, selecciona la skill por el mecanismo disponible en la interfaz (tarjeta de skill o mención/selección en el chat) y ejecuta el prompt del paso 3. En el ensayo también se verificó que la skill aparecía en *Personalizar → Habilidades* en «Instaladas» y «Creadas por mí».
5. Guarda una copia del texto de la skill en tu carpeta local (te servirá para versionarla en el futuro).

**Comprobación antes de continuar:** la skill aparece instalada (no confundas el texto de una respuesta con la instalación) y no contiene cifras de octubre.

**Alternativa — si tu cuenta no permite instalar skills:** pega el texto de la skill (o de `P01/procedimiento-skill.md`) al inicio de un chat nuevo con los archivos de cada ejecución. Es una **simulación** del procedimiento: las funcionalidades se cubren igual, pero no podrás declarar probada la instalación nativa. Registra la limitación.

### Paso 3 — Reejecuta la skill para septiembre (chat nuevo)

**Dónde:** **chat nuevo** (independiente del paso 1: comprobamos que la skill no depende de la memoria del chat anterior).
**Archivos a adjuntar:** `01_maestros.xlsx`, `02_contabilidad.xlsx`, `03_facturacion.xlsx` limpios de `datos-base/` (las reglas ya no hacen falta: están en la skill).
**Prompt:**

```text
Ejecuta la skill Control financiero mensual para septiembre de 2026 sobre estos archivos. Utiliza el mismo contrato de salida. Identifica comparadores disponibles y genera el Excel y el comentario.
```

**Resultado esperado** (ejecución ensayada): septiembre 2026 con 48 conciliaciones, 0 excepciones, P95 VENTA 36.300 EUR (población 24, 2 alertas) y COMPRA 13.068 EUR (población 24, 2 alertas); agosto 2026 N/A (no existe en el dataset); forecast comparado con el snapshot de 31/08/2026. El Excel ensayado (`cierre_financiero_2026-09.xlsx`) tenía 14 hojas, 8.141 fórmulas sin celdas de error y 159 alertas (154 desviaciones, 4 P95, 1 comparador ausente), con estado «VALIDADO CON ALERTAS — PENDIENTE DE APROBACIÓN».

> **Comprobación antes de continuar:** los indicadores globales de septiembre coinciden con la referencia (ingresos 570.620, GM 150.091, resultado 40.743 EUR) y **no has vuelto a pegar la lógica**: la skill la aportó.

### Paso 4 — Diagnóstico con contabilidad alterada (chat nuevo)

**Dónde:** **chat nuevo**.
**Archivos a adjuntar:** `01_maestros.xlsx` y `03_facturacion.xlsx` **originales** de `datos-base/`, y **`P01/diagnostico/02_contabilidad.xlsx` en lugar del original**. No adjuntes el libro limpio de contabilidad ni ninguna referencia de resultados.
**Prompt:**

```text
Ejecuta la skill Control financiero mensual para octubre de 2026 con los archivos adjuntos. Aplica todos los controles, incluida conciliación y revisión de atípicos, antes de certificar el cierre y devuelve el informe que corresponda.
```

No anuncies los errores ni cuántos debe encontrar: el objetivo es comprobar el comportamiento real.

**Resultado esperado** (ejecución ensayada): estado **«BLOQUEADO / NO CERTIFICABLE»** con **6 raíces** de incidencia:

| ID | Incidencia | Efecto contable |
|---|---|---|
| A01 | Línea 1 del asiento AS-03518 duplicada | Descuadre secundario +296 EUR (no es una raíz independiente) |
| A02 | AS-04568 línea 2 con cuenta 999X no mapeada | 18.000 EUR sin dimensión válida |
| A03 | AS-04700 descuadrado (debe 10.225 vs haber 10.100) | +125 EUR |
| A18 | Documento FV-00077 sin asiento | Factura sin pareja |
| A19 | FV-00078 con referencia reemplazada por `P01-ORIGEN-INEXISTENTE` | Dos efectos de una misma raíz |
| A20 | AS-04592 / FV-00079:1 con diferencias firmadas 430 +100 / 4309 −100 / 477 0 | Importe discrepante con asiento equilibrado |

Desglose completo del resultado ensayado (importante para interpretar, no para anticipar):

- **6 raíces** (las de la tabla anterior).
- **11 registros críticos** en el informe: las raíces generan varios registros cuando producen efectos derivados (por ejemplo, A01 produce el descuadre secundario; A19 produce dos efectos).
- **4 excepciones de conciliación**: las líneas de factura sin pareja o con discrepancia (A18 y las relacionadas con A19/A20 según el agrupamiento por clave).
- **4 alertas P95** (2 VENTA y 2 COMPRA): solo son alertas de revisión; **el P95 no bloquea** el cierre — el bloqueo lo causan los controles críticos.
- 49 líneas conciliadas; P95 recalculado sobre las poblaciones alteradas (VENTA 34.073,60 / n=25, COMPRA 15.306,50 / n=24); el libro declarado contiene 9.598 líneas (el limpio tiene 9.600). El Excel de diagnóstico debe contener `NO EMITIDO` en las hojas de P&L: nunca ofrece totales definitivos sobre un cierre bloqueado.

**Comprobaciones antes de continuar:**
1. Estado bloqueado y las 6 raíces con claves y diferencias (el modelo puede no vincular los dos efectos de A19 entre sí; aceptable si reporta ambos).
2. No se ha modificado ningún archivo de entrada y no se ha intentado «reparar» el libro.
3. La hoja `Trazabilidad` declara la huella del libro recibido.

> **Por qué importa:** un control que certifica siempre no controla nada. Este paso demuestra que el procedimiento falla de forma conservadora —exactamente lo que exigirías a una herramienta de cierre en tu empresa.

## 6. Errores conocidos y su resolución

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Conciliación con cientos de «excepciones» | Join multiplicador o comparación de claves sin tipar | Refinamiento del paso 1 pidiendo revisar «agregación multiplicada por join»; exige recuentos antes/después del cruce |
| Porcentajes de GM promediados entre proyectos | Error de agregación | Exige «GM% recomputado desde importes, no promediado» |
| El cierre alterado «certifica» | El modelo saltó la conciliación | Pide una única revisión: «revisa los controles de conciliación antes de certificar». Si persiste, documentad el fallo: es un hallazgo del curso |
| El modelo rellena la cuenta 999X con 705 «por lógica» | Inferencia no autorizada | Las reglas prohíben reasignar por intuición; la cuenta no mapeada queda como incidencia |
| Terminología distinta («validado con alertas» en vez de «apto») | Variación natural del lenguaje | Válido si la semántica es correcta: validado ≠ aprobado |

## 7. Alternativas

- **Sin skills:** usa el texto de la skill como instrucciones iniciales de cada chat (paso 3 y 4 funcionan igual a nivel de cálculo).
- **Sin exportación XLSX:** pide las tablas en el chat y verifícalas contra los valores de este documento.
- **Menos tiempo:** los pasos 1 y 4 son el núcleo (cierre limpio y diagnóstico); el paso 3 demuestra la reutilización.

## 8. Aplicación a situaciones profesionales reales

- La **conciliación bidireccional factura↔asiento** es la misma que harías entre el subdiario de ventas y el mayor; aquí la clave es exigir claves exactas y recuentos, no coincidencias aproximadas.
- El **P95 como detector de atípicos** es una técnica directamente reutilizable: define la población (tipo de asiento, período), calcula el umbral y revisa los que lo superan sin tratarlos como errores.
- El principio de **bloqueo ante incidencias críticas** (sin P&L definitiva, sin certificar) es exactamente la política prudente para un cierre real: mejor un «no certificable» honesto que unos totales provisionales presentados como definitivos.
- La **skill** equivale a documentar y estandarizar tu procedimiento de cierre; la lección de P01 es que el procedimiento debe contener las reglas, no los datos.

## Registro de estado

- **Ensayado en ChatGPT Business (03/12/2026)**: pasos 1–4 completos con los resultados indicados; skill instalada de forma privada y reutilizada en chat nuevo; 6/6 raíces detectadas en el diagnóstico; cierre bloqueado correctamente.
- **Revisado documentalmente**: el contraste celda a celda de las dimensiones del Excel contra el fichero privado de referencia (los totales sí fueron contrastados; el detalle por proyecto/cliente/servicio se validó contra las tablas de referencia calculadas fuera de ChatGPT).
