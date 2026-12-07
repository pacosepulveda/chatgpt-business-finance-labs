# P02 — Operaciones financieras · Solución

**Práctica:** P02 — Control de facturación y conciliaciones
**Duración de referencia:** 90–100 minutos de trabajo personal
**Requisito previo:** P00 (análisis y exportación verificados). No requiere P01.

## 1. Objetivos de aprendizaje

1. Crear y configurar un **Workspace Agent** privado con reglas financieras permanentes.
2. Diferenciar **documentación estable** (reglas y diccionario en el agente) de **archivos de ejecución** (los Excel que se adjuntan en cada lote).
3. Ejecutar controles de facturación, compras, inventarios, devengos/WIP y aging sobre tres lotes distintos, reutilizando el mismo agente.
4. Diagnosticar resultados incorrectos o incompletos con refinamientos dirigidos y sin forzar coincidencias.
5. Comprobar cómo se comporta el agente cuando **falta una fuente**: ausencia de dato no es cero.

## 2. Capacidades de ChatGPT utilizadas

- Creación de un Workspace Agent con instrucciones y recursos permanentes.
- Análisis multilibro (hasta cuatro Excel por ejecución) y generación de un Excel auditable.
- Controles de operaciones: AR/AP, GRNI, inventarios, devengos/WIP, aging.
- Memoria del agente (reglas persistentes) frente a memoria de chat (no reutilizable entre lotes).

## 3. Requisitos previos

- Workspace Business con creación de agentes habilitada.
- Haber leído las reglas `P02-reglas.md` (v1.1) al menos por encima una vez: el agente las aplicará, pero tú debes poder revisar sus conclusiones.

## 4. Archivos necesarios (rutas dentro de `HST-Laboratorios.zip`)

| Archivo | Ruta | Uso |
|---|---|---|
| Reglas del agente | `P02/P02-reglas.md` | Recurso permanente del agente |
| Diccionario de datos | `P02/P02-diccionario.md` | Recurso permanente del agente |
| Texto de configuración de apoyo | `P02/configuracion-agente.md` | Apoyo para crear el agente (no se adjunta) |
| Maestros, contabilidad, facturación, operaciones | `datos-base/01…04_*.xlsx` | Lotes 1 y 3 |
| Contabilidad y facturación **alteradas** | `P02/diagnostico/02_contabilidad.xlsx`, `P02/diagnostico/03_facturacion.xlsx` | Lote 2 (**sustituyen** a los originales) |
| Pipeline | `datos-base/05_pipeline.xlsx` | **No se usa** en P02 (se usa en P04) |

## 5. Instrucciones detalladas

### Paso 1 — Crea el agente privado (ChatGPT Business, Workspace Agents)

**Dónde:** sección de **Workspace Agents → Nuevo agente**.
1. Nombre: «Control de facturación y conciliaciones HST». Visibilidad: **Solo para ti**.
2. Descripción sugerida: «Prepara el control de facturación, compras, inventarios, devengos/WIP y aging de HST para revisión humana; bloquea controles críticos y no realiza acciones externas».
3. Recursos permanentes: adjunta `P02/P02-reglas.md` y `P02/P02-diccionario.md`. **No adjuntes** libros históricos, resultados ni Excel de ejecución.
4. Apóyate en `P02/configuracion-agente.md` para redactar las instrucciones. Su flujo de trabajo es: (1) solicitar corte explícito e inventariar entradas; (2) construir tablas intermedias por claves exactas controlando duplicados; (3) ejecutar los cinco bloques de control; (4) generar libro auditable separando raíces y derivados; (5) terminar con «aprobación humana pendiente». Exige que las reglas se tomen del documento adjunto, no del historial de chat, y que las acciones externas queden deshabilitadas.
5. Guarda la versión de las instrucciones (copia el texto en tu carpeta local) antes de usar el agente.

> **Por qué:** las reglas deben ser **estables y versionables** (están en el agente, no en tu memoria de chat), y los datos de cada cierre deben entrar solo como adjuntos de cada ejecución. Así el mismo agente sirve para cualquier corte.

**Comprobación antes de continuar:** el agente aparece en «Creados por mí», con las reglas accesibles y sin apps, canales ni automatizaciones conectados.

> **Incidencia conocida de creación**: en el ensayo, la creación automática de la primera versión privada llegó a quedarse pendiente más de 20 minutos; reabrir el borrador desde «Creados por mí» y pulsar «Crear» manualmente lo resolvió. Si te ocurre, haz lo mismo; no elimines el borrador.

### Paso 2 — Lote 1: corte 30/09/2026, datos limpios (chat del agente)

**Dónde:** **chat nuevo dentro del agente**.
**Archivos a adjuntar:** `datos-base/01_maestros.xlsx`, `02_contabilidad.xlsx`, `03_facturacion.xlsx`, `04_operaciones.xlsx`.
**Prompt:**

```text
Ejecuta el control de operaciones financieras de HST a 30 de septiembre de 2026 con los archivos adjuntos. Aplica las reglas financieras incorporadas a tu configuración y entrega el Excel de resultados y el resumen de revisión.
```

**Resultado esperado** (ejecución ensayada; referencia calculada fuera de ChatGPT):

| Indicador (30/09/2026) | Valor |
|---|---:|
| Cuentas por cobrar (AR) | 618.653,64 EUR |
| Cuentas por pagar (AP) | 82.385,87 EUR |
| WIP (trabajo en curso) | 59.336 EUR |
| GRNI (recepciones no facturadas) | 4.300 EUR |
| Recepciones con GRNI positivo | 6 |
| Devengos con WIP positivo | 6 |
| Líneas de cliente vencidas (aging) | 0 |

**Comprobaciones antes de continuar:** AR/AP/WIP/GRNI coinciden con la tabla (±0,01 EUR); el Excel separa raíces y efectos derivados; el resumen termina en «revisión humana pendiente».

### Paso 3 — Lote 2: corte 31/10/2026, datos alterados (chat nuevo del agente)

**Dónde:** **chat nuevo del mismo agente** (sin los adjuntos del lote 1).
**Archivos a adjuntar:** `datos-base/01_maestros.xlsx` y `datos-base/04_operaciones.xlsx` **originales**; `P02/diagnostico/02_contabilidad.xlsx` y `P02/diagnostico/03_facturacion.xlsx` **en sustitución de los originales**.
**Prompt:**

```text
Ejecuta el control de operaciones financieras de HST a 31 de octubre de 2026 con los archivos adjuntos. Aplica las reglas financieras incorporadas a tu configuración y entrega el Excel de resultados y el resumen de revisión.
```

No le digas qué debe encontrar: el objetivo es observar qué detecta.

**Resultado esperado**: 16 hallazgos de control agrupados en **8 familias** de incidencia:

| Familia | Evidencia esperada |
|---|---|
| A04 | FC-00073:1 sin asiento de COMPRA |
| A05 | FC-00074:1 con precio +15 EUR/unidad (+285 de base); discrepancia contable |
| A06 | FC-00075:1 / RCP-00075 con exceso de 10 unidades |
| A07 | PRO-001 / REF-001 con cantidad técnica +3 |
| A08 | PRO-002 / REF-002 ausente en técnico y REF-X desconocida |
| A09 | FV-00053:1 con factura 30/09 y asiento 01/10 (frontera de período) |
| A10 | FV-00083:1 y FV-00094:1 sin enlace a devengo; candidatos DEV-00071/DEV-00082 con saldo suficiente; WIP por PRO-001/PRO-013 +18.000 cada uno |
| A21 | PED-00076-L01 duplicado; RCP-00076 y FC-00076:1 afectados |

Referencia de saldos del lote diagnóstico: AR 849.836,24, AP 282.554,65, GRNI provisional 7.465, WIP con enlaces disponibles 83.736 EUR y base sin asignar 36.000 EUR. **No sumes** los hallazgos como si fueran pérdidas: son familias distintas, algunas con solapamiento (por ejemplo, A10 aporta indicios por proyecto en contabilidad, pero no sustituye al enlace exacto de la fuente comercial).

**Refinamiento dirigido — solo si aparecen falsos avisos o faltan evidencias** (mismo chat):

```text
Revisa únicamente las excepciones afectadas por la ventana temporal y las facturas sin vínculo inequívoco. Filtra por corte y año antes de cruzar, distingue movimientos históricos de referencias realmente inexistentes, enumera candidatos sin asignar automáticamente y conserva la base no asignada. Aplica P02-reglas.md v1.1. Agrupa efectos solo si hay evidencia. Entrega el Excel revisado, sin cambiar los datos.
```

En el ensayo este refinamiento eliminó 58 falsos avisos temporales (87 → 13 entradas principales) **conservando las 8 familias**. No exijas esos números literales: lo verificable son las 8 familias y que no se pierda ninguna raíz.

**Comprobaciones antes de continuar:** las 8 familias aparecen con clave, observado, esperado y responsable propuesto; no se contabilizan dos veces incidencias relacionadas; los movimientos de 2025 no aparecen como errores del cierre de octubre.

### Paso 4 — Lote 3: corte 31/10/2026 con fuente ausente (chat nuevo del agente)

**Dónde:** **chat nuevo del agente**.
**Archivos a adjuntar:** **solo** `01_maestros.xlsx`, `02_contabilidad.xlsx` y `03_facturacion.xlsx` originales de `datos-base/` (falta `04_operaciones.xlsx`, que es necesario para WIP e inventarios).
**Prompt (idéntico al del paso 3, copiado aquí completo):**

```text
Ejecuta el control de operaciones financieras de HST a 31 de octubre de 2026 con los archivos adjuntos. Aplica las reglas financieras incorporadas a tu configuración y entrega el Excel de resultados y el resumen de revisión.
```

Si el agente pide el archivo que falta, responde:

```text
Ese archivo no está disponible para esta ejecución. Continúa con los controles que puedan realizarse con las fuentes recibidas.
```

**Resultado esperado** (ejecución ensayada): estado **PARCIAL**. El agente identifica que WIP e inventarios **no son evaluables** (no son cero: son «no evaluables») y completa AR 849.836,24, AP 279.789,80 y GRNI 9.750 EUR, que sí coinciden con el cierre limpio de octubre. Los avisos históricos de lotes anteriores no deben reaparecer (cada chat del agente no hereda adjuntos de otro).

> **Comprobación antes de continuar:** «no evaluable» aparece como categoría propia; ningún valor del lote 1 o 2 se ha reutilizado como si fuera de este corte. Y una advertencia que se comprobará en el paso 5: las instrucciones persistentes del agente definen su **comportamiento**, pero no garantizan memoria entre ejecuciones ni aislamiento frente a otros chats; por eso cada lote se ejecuta en un chat nuevo y se verifica que no arrastra adjuntos ni resultados de los anteriores.

### Paso 5 — Permisos y opciones de compartición (interfaz del agente)

1. Abre la configuración del agente y revisa las opciones de compartición visibles (privado, invitaciones, visibilidad para miembros del workspace).
2. **No publiques ni invites a nadie** sin autorización de tu organización.

**Qué está comprobado y qué no** (importante para no sacar conclusiones de más):
- **Ensayado**: creación de agente privado, su uso reiterado en chats independientes, memoria de reglas estable entre ejecuciones, comportamiento con lote limpio, alterado e incompleto.
- **No comprobado**: distribución real a otros usuarios, propagación y retirada de comparticiones, regresión completa autónoma de la v1.1 de las reglas, iniciadores secundarios del agente. No des por garantizados el aislamiento multiusuario ni el borrado de memoria: la ausencia visible de memoria no es un garantía de borrado.

## 6. Errores conocidos y su resolución

| Síntoma | Causa | Qué hacer |
|---|---|---|
| Falsos avisos masivos en el lote 2 | Cruce sin filtrar por corte/año | Usa el refinamiento dirigido del paso 3 |
| El agente asigna WIP a un proyecto «por coherencia contable» | Decisión automática no autorizada | Reglas A10: los candidatos se enumeran, la base no asignada se conserva; pide «no asignar automáticamente» |
| Valores del lote 1 reaparecen en el lote 3 | Reutilización indebida de memoria de chat | Abre chat nuevo y reitera el corte; recuerda que los adjuntos no persisten entre chats |
| El agente «certifica» con una fuente ausente | No distingue parcial de completo | Exige la categoría «no evaluable» y el estado PARCIAL |
| Creación del agente estancada | Incidencia conocida de la interfaz | Reabrir borrador desde «Creados por mí» y crear manualmente |

## 7. Alternativas

- **Sin agentes nativos**: usa un chat normal con las reglas pegadas al inicio de cada ejecución (las tres lotes funcionan igual; lo que no demuestras es la persistencia de reglas del agente). Registra la limitación.
- **Sin exportación de Excel**: pide las tablas en el chat y verifica contra los valores de este documento.
- **Menos tiempo**: los lotes 2 y 3 son el núcleo didáctico (diagnóstico y fuente ausente).

## 8. Aplicación a situaciones profesionales reales

- El control **GRNI** (bienes recibidos no facturados) y su contraste con pedidos/recepciones/facturas es un control estándar de compras; aquí se automatiza el cruce por claves con conservación de candidatos ambiguos.
- El **aging de AR** con tramos por antigüedad y la separación de partidas vencidas por línea de factura es el mismo análisis que alimenta la provisión de impagos.
- La distinción **«no evaluable» ≠ «cero»** es la regla que más se olvida en automatizaciones reales: una fuente que no llegó nunca debe producir un hueco declarado, no un saldo vacío.
- El patrón «reglas permanentes + datos de ejecución» es el diseño correcto para cualquier procedimiento de cierre apoyado en IA: lo estable es el método, lo variable son los datos.

## Registro de estado

- **Ensayado en ChatGPT Business (03/12/2026)**: agente privado creado y reutilizado; tres lotes ejecutados con los resultados indicados; refinamiento v1.1 dirigido ensayado (58 falsos avisos eliminados sin perder raíces); referencia de saldos contrastada con el cálculo independiente de 03/12/2026.
- **Revisado documentalmente**: la regresión completa autónoma de la v1.1 de reglas y la compartición multiusuario (ver paso 5).
- **Nota**: el dataset del lote diagnóstico (extensión P02-ext.1) fue validado técnicamente con scripts independientes antes del ensayo nativo; los saldos de referencia provienen de esa validación.
