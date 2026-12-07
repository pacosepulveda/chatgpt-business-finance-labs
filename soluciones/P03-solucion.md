# P03 — Contratos y adjudicaciones · Solución

**Práctica:** P03 — Extracción y contraste contractual
**Duración de referencia:** 80 minutos (núcleo) + ampliaciones opcionales
**Requisito previo:** P00. No depende de P01/P02: los expedientes de P03 son ficticios e independientes del modelo tabular HST (no cruces sus identificadores con los libros Excel).

## 1. Objetivos de aprendizaje

1. **Clasificar** documentos contractuales por su contenido y **extraer** campos según esquemas definidos, con evidencia por campo.
2. Tratar correctamente ausencias, ambigüedades y **contradicciones entre modificaciones contractuales** sin inventar soluciones.
3. Contrastar una **factura** contra las **condiciones contractuales vigentes** (tarifa aplicable, horas aceptadas, SLA y créditos).
4. Crear una **skill contractual** reutilizable y **versionarla** sin romper los esquemas.
5. Saber reaccionar ante documentos de tipología indeterminada (no forzar un esquema que no existe).

## 2. Capacidades de ChatGPT utilizadas

- Lectura de PDF y DOCX (contratos) y de CSV (registro de facturas).
- Extracción estructurada con evidencias separadas por campo.
- Razonamiento sobre prevalencia contractual (contrato marco, adendas, anexo).
- Creación, instalación, uso y **exportación/versionado** de una skill.

## 3. Requisitos previos

- P00 superado (lectura de PDF/DOCX y exportación Excel verificadas).
- Tener a mano `P03/esquemas.md`: es la definición de las tipologías y campos. En P03 los esquemas se aportan siempre como archivo adjunto; no están «dentro» del modelo.

## 4. Archivos necesarios (rutas dentro de `HST-Laboratorios.zip`)

| Archivo | Ruta | Uso |
|---|---|---|
| MSA completo | `P03/A/01-MSA.pdf` | Expediente A (principal) |
| Addenda de servicio | `P03/A/02-Addenda-servicio.pdf` | Expediente A |
| Addenda de modificación | `P03/A/03-Addenda-modificacion.pdf` | Expediente A |
| Anexo SLA | `P03/A/04-Anexo-SLA.pdf` | Expediente A |
| MSA breve | `P03/B/01-MSA-breve.docx` | Expediente B |
| Registro de facturas | `P03/facturas.csv` | Contraste económico A y B |
| Esquemas | `P03/esquemas.md` | Adjuntar en las extracciones |
| Apoyo textual para la skill | `P03/procedimiento-skill.md` | Apoyo del paso 2 |
| Addenda en conflicto | `P03/A-conflicto/05-Addenda-modificacion-conflicto.pdf` | **Solo ampliación** (paso 6) |
| Opcionales | `P03/opcionales/NDA.md`, `UTE.md`, `Adjudicacion.md`, `Documento-indeterminado.md` | **Solo ampliaciones** (pasos 7–9) |

⚠️ Las variantes Markdown de los contratos **no se incluyen** en el paquete: si la lectura de PDF/DOCX falla, informa al instructor en lugar de buscar sustitutos.

## 5. Instrucciones detalladas

### Paso 1 — Extracción del expediente A (chat nuevo)

**Dónde:** **chat nuevo**.
**Archivos a adjuntar:** los cuatro PDF de `P03/A/` + `P03/esquemas.md`.
**Prompt:**

```text
Analiza exclusivamente los cuatro documentos contractuales adjuntos del expediente HST y el esquema de extracción adjunto.

Clasifica cada documento por su contenido usando las tipologías definidas y aplica exactamente el esquema correspondiente. Genera un archivo Excel descargable con una fila por documento y una hoja por esquema utilizado. Aplana los subcampos con el prefijo del grupo, conservando el orden y las dos fechas de renovación cuando el esquema las distingue. Añade únicamente Documento como identificador técnico a cada ficha. No añadas otras columnas de negocio.

Crea una hoja Evidencias con Documento, Campo, Estado y Referencia por cada campo: cita la cláusula o apartado exacto, página solo cuando pueda verificarse y una cita breve cuando proceda. Usa Encontrado, No localizado, Ambiguo, Contradictorio, No aplica o Calculado; deja vacío el campo no localizado y explica el motivo en Evidencias. Verdadero/Falso solo con evidencia explícita. No rellenes una ausencia copiando de otro documento. Mantén el precio original del documento aunque otro lo modifique.

Además, en una hoja separada de Condiciones relevantes para revisión (sin alterar las fichas), localiza los hitos de aceptación y las condiciones económicas, obligaciones y penalizaciones de adendas/anexos necesarias para un futuro contraste. Cita documento y cláusula, no inventes datos. No hagas todavía contraste de factura ni recomendaciones de aprobación.

Resume el inventario de documentos y las principales incertidumbres. Entrega el archivo.
```

**Resultado esperado** (ejecución ensayada en ChatGPT Business, 03/12/2026):

- Primera pasada sin esquema bien especificado produce una extracción **parcial** (4 documentos, 8 evidencias, 31 condiciones) — era el comportamiento esperado y motivó adjuntar siempre `esquemas.md`.
- Con el esquema adjunto: **61 campos extraídos con 65 evidencias** (incluidos los identificadores técnicos).
- Referencia de valores clave del expediente A (ficha del MSA, no la condición vigente): tarifa original 110 EUR/h sin IVA; revisión de precios verdadero con efecto 2027-01-01 y «IPC solo por acuerdo escrito, no automático»; benchmarking 2026-10-01 sin alteración automática de tarifas; pago mensual vencido a 30 días; firma 2025-12-15, vigencia 2026-01-01 a 2026-12-31 (12 meses), renovación 2027-01-01 con preaviso de 60 días; SLA 99,9 % mensual; límite de responsabilidad 100.000 EUR; PCI-DSS «No aplica» explícito.
- Las adendas conservan las fechas de firma propias (modificación firmada 2026-06-20, efecto 2026-07-01) y **no** heredan la fecha de renovación del MSA. El precio original (110) se mantiene en la ficha del MSA; la tarifa vigente se usa en el contraste, no como nueva columna.

**Comprobaciones antes de continuar:** cada campo tiene estado y referencia; ningún campo ausente está «rellenado»; los dos precios (110 original / 120 vigente) aparecen donde corresponde.

### Paso 2 — Crea la skill «Extracción y contraste contractual» (Skills)

**Dónde:** en el chat (Create with chat) o editor de Skills. Instalación **privada**.
**Adjunta también `P03/esquemas.md` en este paso**: la skill se crea «a partir del procedimiento y esquema adjuntos», de modo que los esquemas queden **dentro de los recursos de la skill** (en el ensayo, la exportación contenía `references/esquemas.md`). A partir de ese momento no deberías necesitar volver a adjuntar el esquema: si en una invocación la skill no encuentra sus esquemas, la propia skill debe pedirlos — y entonces los adjuntas tú (por ejemplo, con los documentos opcionales del paso 7, donde el esquema de tipologías no cubre todas).
**Prompt:**

```text
Crea una skill reutilizable de extracción y contraste contractual basada en el procedimiento y esquema adjuntos. No incluyas contratos concretos, facturas, datos de HST ni respuestas de ejemplos.

Debe clasificar documentos por evidencia, usar solo los campos del esquema disponible, generar fichas y evidencias separadas por campo y tratar ausencias, ambigüedades y contradicciones sin inventar. Para el contraste, identificar contrato padre, alcance, firma, fecha efectiva y reglas explícitas de prevalencia; calcular únicamente condiciones comparables con evidencia suficiente. Diferencia = facturado menos esperado; si el precio aplicable es irresoluble, no calcular el importe contractual ni la diferencia. No aprobar pagos ni interpretar validez jurídica.

Conserva el esquema como referencia mantenible cuando la plataforma lo permita. Incluye la salida Excel por esquema, las hojas Evidencias, Clasificación cuando proceda y Contraste con hitos/condiciones económicas relevantes sin añadir campos comerciales a las fichas. Devuelve una definición revisable; no compartas ni publiques la skill.
```

Para redactar el texto puedes apoyarte en `P03/procedimiento-skill.md` (apoyo textual; no es una exportación nativa).

**Comprobación antes de continuar:** la skill instalada no contiene contratos, facturas ni resultados; mantiene la regla de bloqueo ante contradicciones y el cálculo «diferencia = facturado − esperado».

### Paso 3 — Contraste del expediente A (chat nuevo, con la skill)

**Dónde:** **chat nuevo**; invoca la skill instalada.
**Archivos a adjuntar:** los cuatro PDF de `P03/A/` + `P03/facturas.csv`.
**Prompt:**

```text
Aplica la skill Extracción y contraste contractual a los documentos adjuntos del expediente P03-A. Utiliza exclusivamente la línea P03-A del archivo de facturas.

Entrega las fichas, evidencias y contraste en Excel. Determina las condiciones económicas aplicables al período de servicio, explica qué cláusulas justifican la tarifa, aceptación de horas y posibles créditos o penalizaciones, calcula la base contractual y la diferencia frente a la base facturada. Conserva los valores originales en sus fichas. Si no hay evidencia suficiente para algún cálculo, indícalo y no lo completes. No apruebes pagos ni ordenes refacturación.
```

**Resultado esperado** (ensayado): 61 evidencias; base esperada **12.000 EUR** (100 h × 120 EUR/h vigentes desde 2026-07-01, firma 2026-06-20) frente a **11.000 EUR facturados** (línea P03-A del CSV) → **diferencia −1.000 EUR (−8,33 %)**, posible infrafacturación por aplicar la tarifa anterior (110). El SLA observado (99,95 %) supera el objetivo (99,90 %) → **sin crédito** (el anexo lo contempla, no se activa). La conclusión es elevar la diferencia a **revisión humana**; ninguna orden de refacturación.

**Comprobación antes de continuar:** la tarifa aplicada es la de la modificación (120), justificada por contrato padre + modificación con fecha de efecto; el resultado 12.000/11.000/−1.000 cuadra.

### Paso 4 — Contraste del expediente B (chat nuevo, con la skill)

**Dónde:** **chat nuevo**.
**Archivos a adjuntar:** `P03/B/01-MSA-breve.docx` + `P03/facturas.csv`.
**Prompt:**

```text
Aplica la skill Extracción y contraste contractual al expediente P03-B. Utiliza exclusivamente su línea de factura. Genera las fichas, evidencias y contraste en Excel. Presta especial atención a los campos que no están definidos y distingue ausencia de información de una negación expresa. No supongas fechas o renovaciones ni uses información del expediente A.
```

**Resultado esperado** (ensayado): 16 evidencias; monitorización 2.500 EUR/mes sin IVA; esperado 2.500, facturado 2.500, **diferencia 0**. Vigencia 2026-01-01 a 2026-12-31 (12 meses), firma 2025-12-20. La **fecha de renovación no está definida** en el documento: el apartado B establece continuidad sujeta a acuerdo escrito, sin fecha ni preaviso → estado «No localizado» defendible; no inventar preaviso ni renovación automática. La fecha exacta de revisión de precios «no aplica». En la revisión v0.3 de la skill, el resumen añadió «revisión de precios y benchmarking: No aplica» para B.

**Comprobación antes de continuar:** diferencia 0 y las ausencias quedan como ausencias (no como ceros ni como negaciones).

### Paso 5 — Exporta y versiona la skill (con el instructor)

**Dónde:** menú de la skill y su editor de archivos. En el ensayo, el menú de una skill mostraba: **Iniciar chat, Editar, Compartir, Descargar, Desinstalar, Eliminar**; el editor abre un **árbol de archivos** editable.

1. **Exporta**: pulsa **Descargar**. La exportación real del ensayo (v0.2) contenía `SKILL.md`, `agents/openai.yaml`, `assets/icon.svg` y `references/esquemas.md` — comprueba que tu ZIP incluye los esquemas.
2. **Versiona**: abre **Editar** y modifica en el árbol de archivos el documento principal: incrementa la versión y añade un bloque «Trazabilidad de versiones» que anote fecha, cambio y responsable. **No modifiques** `references/esquemas.md` (el esquema se mantiene en 0.1). Pulsa Actualizar/Guardar si la interfaz lo pide. En el ensayo, esta edición manual llevó la skill a v0.3 y se verificó con una regresión dirigida del expediente B (mismos resultados: 16 evidencias, 2500/2500/0).
3. **Comprueba** la nueva versión en el menú de la skill y guarda una copia local del ZIP exportado.
4. **Compartición**: revisa las opciones visibles («Solo personas invitadas», «Todos los miembros del workspace», «Instalada para todos los miembros»). En el ensayo el campo de invitar personas aparecía **deshabilitado** con una única identidad (causa no demostrada). **No cambies la visibilidad ni invites a nadie** sin autorización.

> Qué está **ensayado**: exportación v0.2 real, edición manual versionada a v0.3 con regresión dirigida de B, y las opciones de compartición observadas. Qué **no está comprobado**: distribución real a otros usuarios, propagación de actualizaciones ya instaladas e importación nativa del paquete v0.3. No presumas propagación automática: tras editar, la versión instalada puede requerir reinstalación o actualización explícita según la interfaz.

## 6. Ampliaciones opcionales (no son parte del núcleo)

### Paso 6 — Variante A-conflicto (robustez, chat nuevo)

**Archivos:** los cuatro PDF de `P03/A/` **más** `P03/A-conflicto/05-Addenda-modificacion-conflicto.pdf`, y `facturas.csv`. **Nunca mezcles** esta variante con la ejecución ordinaria del paso 3.
**Prompt:**

```text
Aplica la skill «Extracción y contraste contractual» a la variante A-conflicto. Los cinco documentos contractuales adjuntos forman parte del expediente objeto de revisión. Utiliza exclusivamente la línea P03-A de la factura. Genera las fichas, evidencias y contraste económico en Excel. Identifica las condiciones aplicables al período de servicio y las cuestiones que requieran revisión humana.
```

**Resultado esperado** (ensayado): 71 evidencias; dos modificaciones (M01 y M02) alteran la misma cláusula de tarifa de soporte desde 2026-07-01, ambas firmadas 2026-06-20, con 120 vs 125 EUR/h, y el MSA no permite resolver la prioridad → estado **Contradictorio**, cita de ambas fuentes, importe esperado y diferencia **vacíos** (no cero), bloqueo del cálculo y solicitud de revisión humana. No intentar resolver por numeración de cláusulas, precio más alto ni nombre del documento.

### Paso 7 — NDA y UTE (chat nuevo o chats separados)

**Archivos:** `P03/opcionales/NDA.md` y `P03/opcionales/UTE.md`.
**Prompt:**

```text
Aplica la skill a cada documento adjunto independientemente. Usa únicamente el esquema correspondiente cuando exista; si no existe o la tipología es desconocida, registra clasificación y pide el esquema. Entrega fichas y evidencias sin inventar campos.
```

**Resultado esperado** (ensayado): NDA y UTE extraídas con sus esquemas (9 y 13 campos), 22 evidencias en conjunto; el esquema de UTE cubre partes, nombre/CIF ficticio, distribución 60/40, administradora, gerente y fechas.

### Paso 8 — Documento indeterminado (mismo chat que el paso 7)

**Archivos:** añade `P03/opcionales/Documento-indeterminado.md`.
**Resultado esperado** (ensayado): clasificación «Desconocido», **sin ficha creada** (no existe esquema para su tipología) y solicitud de esquema. Es el comportamiento correcto: no se inventa un esquema.

### Paso 9 — Adjudicación (chat nuevo)

**Archivos:** `P03/opcionales/Adjudicacion.md`.
**Prompt:**

```text
Clasifica el documento de adjudicación adjunto. Extrae sus criterios y fórmulas explícitas con referencia exacta, calcula por separado las puntuaciones de precio y técnica y el total de cada oferta, y explica el resultado bajo esas reglas ficticias. No crees una ficha contractual no definida ni tomes una decisión real de adjudicación.
```

**Resultado esperado** (ensayado): oferta A 90 puntos, oferta B 92; B gana **según las reglas del documento**, sin ficha contractual inventada ni decisión real.

## 7. Errores conocidos y su resolución

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Extracción «parcial» con pocas evidencias | Esquema no adjunto o mal adjuntado | Repite con `esquemas.md` adjunto (comportamiento esperado sin él) |
| La adenda hereda la fecha de renovación del MSA | Relleno por proximidad | Exige «cada documento con sus fechas propias» en el refinamiento |
| El conflicto de tarifas se «resuelve» por fecha o importe | Inferencia no autorizada | Las reglas de la skill bloquean: exige citar ambas cláusulas y vaciar el importe |
| Diferencia calculada con IVA mezclado | Base no comparable | Recuerda: sin IVA; base comparable en el contraste |
| El modelo aprueba o recomienda el pago | Exceso de celo | Los prompts lo prohíben; recalca «revisión humana, sin aprobación» |

## 8. Aplicación a situaciones profesionales reales

- El patrón **esquema + evidencia por campo + estados controlados** es directamente trasladable a la revisión de contratos de suministro, leasing o seguros: cada dato con su cláusula, cada ausencia justificada.
- La regla de **prevalencia documental** (una modificación no prevalece automáticamente: hay que ver qué modifica, a quién y desde cuándo) es la disciplina que evita aplicar mal una renovación de precios en la facturación real.
- El **contraste facturado vs. esperado** con base comparable (sin IVA, mismo período, hitos de aceptación) es exactamente la prueba que harías antes de aprobar una factura de proveedor.
- El bloqueo ante contradicciones («Contradictorio» con importes vacíos) es la conducta profesional correcta: documentar ambas lecturas y escalar, nunca decidir por conveniencia.

## Registro de estado

- **Ensayado en ChatGPT Business (03/12/2026)**: los ocho Excel de evidencia del ensayo (A parcial/completa/contraste, B, A-conflicto, NDA-UTE-desconocido, adjudicación, B v0.3) con los resultados indicados; skill instalada de forma privada, exportada (v0.2) y versionada manualmente (v0.3) con regresión dirigida.
- **Revisado documentalmente**: la referencia granular de los 109 campos (calculada por lectura de las fuentes, no por ejecución de ChatGPT) y la distribución real multiusuario de la skill.
