# Ingeniería de reglas financieras para IA generativa
**Guía profesional · v1.0 · diciembre 2026**

[Índice](README.md) · [Chuleta](chuleta-reglas-financieras.md) · [Plantillas](plantillas-reglas-financieras.md) · [Validación](guia-validacion-reglas.md)

## 1. El problema que resuelve

Una respuesta convincente no es un control financiero. Una organización necesita resultados comparables, criterios vigentes, evidencias y revisión. Un archivo Markdown es una especificación legible; no es un motor de reglas, un permiso ni una garantía de ejecución. El objetivo es que un especialista pueda leer la regla y otro pueda implementarla y comprobarla sin adivinar.

| Elemento | Pregunta | Ejemplo |
|---|---|---|
| Prompt | ¿Qué encargo hago ahora? | Controla octubre de 2026. |
| Regla | ¿Qué criterio se aplica siempre que proceda? | Saldo = total bruto menos aplicaciones válidas al corte. |
| Diccionario | ¿Qué significan los campos? | Clave de factura = tipo + factura_id + linea_id. |
| Skill | ¿Cómo se realiza el procedimiento? | Validar esquema, cruzar, calcular, exportar, comprobar. |
| Agente | ¿Cómo coordinar y ejecutar? | Recuperar fuentes autorizadas, invocar controles y presentar revisión. |
| Datos | ¿Qué observaciones corresponden a esta ejecución? | Facturas, aplicaciones, corte y versión de forecast. |

No copies reglas divergentes a varios agentes. Mantén una fuente aprobada y referencia su versión; actualiza las copias controladas cuando cambie.

## 2. Extraer conocimiento experto

Entrevista al propietario del proceso con ejemplos reales anonimizados o sintéticos. Pregunta: ¿qué dispara el control?, ¿qué política, contrato o procedimiento lo respalda?, ¿qué población y período abarca?, ¿cuándo no aplica?, ¿qué excepciones son válidas?, ¿qué evidencia exige?, ¿qué impide cerrar? Documenta discrepancias como preguntas abiertas; no permitas que la IA las resuelva como si fuera el propietario. Identifica jurisdicción, entidad, moneda, vigencia y nivel de agregación.

Distingue políticas obligatorias, parámetros aprobados, convenciones docentes y supuestos de un escenario. Cada supuesto de un forecast tiene versión y alcance; nunca se convierte automáticamente en regla corporativa.

## 3. Escribir Markdown que se pueda ejecutar

- Usa un encabezado por regla, IDs permanentes (por ejemplo FIN-AR-001), párrafos cortos, tablas con cabecera, listas y bloques de código para pseudocódigo.
- Usa nombres exactos de campos entre acentos graves; las rutas, claves y tipos pertenecen al diccionario de datos.
- Una regla expresa una obligación principal. Descompón cálculos, validación de entradas, umbrales y acciones en controles relacionados.
- No uses capturas como única fuente de una tabla ni referencias como «el criterio anterior» sin ID.
- Guarda UTF-8 y fechas ISO 8601 (AAAA-MM-DD); identifica la moneda y evita ambigüedad decimal.
- Usa enlaces relativos para lectura humana, pero proporciona al agente las dependencias reales: un enlace no garantiza acceso.
- Si existen variantes, identifica alcance, versión y condiciones de selección; no mezcles reglas de lotes o ejercicios.

## 4. Lenguaje normativo

DEBE: obligatorio. NO DEBE: prohibido. DEBERÍA: recomendado salvo excepción aprobada y documentada. PUEDE: opcional dentro de los permisos existentes. Es una convención de redacción, no una obligación legal creada por Markdown.

| Ambiguo | Comprobable |
|---|---|
| Revisar importes importantes. | Registrar alerta si saldo abierto supera el umbral aprobado U en EUR, al corte, por línea. |
| Conciliar facturas similares. | Cruzar por la clave tipada del diccionario; registrar huérfanos en ambas direcciones. |
| Completar los campos faltantes. | Marcar ausencia, impedir cálculos dependientes y solicitar la fuente; no imputar sin política aprobada. |
| Calcular bien el margen. | GM = ingresos reconocidos − costes directos según mapeo vigente; GM% = GM/ingresos × 100 si el denominador es distinto de cero. |

## 5. Contrato de datos y cálculo

Define población, granularidad, claves primarias y foráneas, cardinalidad, unidad, signo, moneda, fechas, zona horaria cuando proceda y fuente de referencia. Valida antes de agregar. Un JOIN uno-a-muchos puede multiplicar importes; preagrega donde corresponda y comprueba totales antes y después.

Separa valor cero, nulo, no aplicable y registro ausente. Delimita corte inclusivo/exclusivo y distingue fecha de emisión, contabilización, devengo, vencimiento y pago. Define cuándo se usan snapshots y cuándo movimientos acumulados. Nunca mezcles actual, presupuesto y forecast por coincidencia de nombre; identifica período, versión, escenario y fecha de extracción.

Especifica fórmulas, orden de operaciones, redondeo, precisión intermedia, tolerancia y unidad. Para dinero usa aritmética decimal o céntimos enteros y una regla aprobada de redondeo; no confundas puntos porcentuales con variación relativa. Ejemplo: pasar de 20% a 25% son +5 pp y +25% relativo. Si denominador cero, informa no aplicable, no 0%. Si falta un input requerido, informa no evaluable.

## 6. Tablas de decisión y umbrales

Las condiciones deben ser mutuamente excluyentes o tener prioridad definida, y cubrir los casos frontera. Ejemplo ilustrativo, con saldo en EUR y días enteros al corte:

| Condición (en orden) | Resultado |
|---|---|
| Saldo desconocido | NO EVALUABLE |
| Saldo negativo | ERROR o revisión según política de abonos |
| Saldo cero | LIQUIDADA |
| Saldo positivo sin vencimiento | NO EVALUABLE para aging |
| Saldo positivo y días <= 0 | NO VENCIDA |
| Saldo positivo y 1–30 días | 1–30 |
| Saldo positivo y 31–60 días | 31–60 |
| Saldo positivo y 61–90 días | 61–90 |
| Saldo positivo y >90 días | >90 |

Una tolerancia técnica (por ejemplo 0,01 EUR), un umbral de alerta y la materialidad de revisión son conceptos distintos. Materialidad no permite ignorar automáticamente errores ni equivale a autorización de ajuste. Determina ámbito por línea/documento/proyecto/total, absoluto o relativo, comparador, tratamiento de cero y si el límite es inclusivo. Todos los ejemplos requieren aprobación antes de uso real.

## 7. Estado, severidad y dependencias

Mantén dimensiones separadas: ejecución (COMPLETADO, PARCIAL, NO EVALUABLE, NO APLICABLE), resultado (CORRECTO, ERROR, ALERTA, PENDIENTE VÁLIDO cuando procede), severidad (informativa, revisión, bloqueante según política), alcance afectado y aprobación humana. No confundir NO EVALUABLE con CORRECTO. Un control que detectó errores puede haberse completado correctamente como prueba.

Define prerrequisitos por ID: integridad y alcance antes de cruces; cruces antes de saldos; saldos antes de alertas. Si falla una clave, aísla las filas afectadas y evita duplicar importes. Si falta fuente, ejecuta controles independientes, identifica dependientes bloqueados y no certifiques resultados parciales. No sustituyas por histórico o memoria.

Si dos reglas discrepan, registra IDs, versiones, fuente, vigencia y efecto. Aplica la precedencia aprobada (por ejemplo adenda válida que modifica explícitamente una cláusula dentro de su vigencia); si no está demostrada, no elijas por conveniencia ni por fecha de archivo.

## 8. Evidencia y entregable

Por ejecución conserva: identificador, instante, corte, inventario de fuentes y versiones, hashes solo si calculados, versión de reglas, parámetros, herramientas utilizadas, filas leídas/incluidas/excluidas, controles ejecutados y pendientes. Por excepción: ID de regla, clave de negocio, origen/hoja/fila o consulta, esperado, observado, delta con unidad, causa demostrada o hipótesis, severidad, impacto y acción propuesta. Evita sumar cantidades, bases, IVA y efectos duplicados.

En Excel diferencia valores calculados de fórmulas realmente presentes y recalculadas; verifica referencias y totales. No declares una herramienta ejecutada porque se generó su código. Un resultado «completo para revisión» no es un cierre aprobado.

## 9. Validación y regresión

Define casos normales, fallidos, frontera, ausentes, duplicados, fuera de período y combinados antes de probar la IA. Un resultado esperado independiente (oráculo) puede proceder de cálculo manual revisado, Excel, SQL o Python. No uses la misma respuesta del modelo como única verdad. Compara claves, valores, estado, severidad, totales y evidencias; no solo número de excepciones. Consulta [validación](guia-validacion-reglas.md).

## 10. Versionado y gobierno

Incluye ID de conjunto, versión, vigencia desde/hasta, alcance, propietario, estado (borrador/revisado/aprobado/retirado), aprobador, fuente de autoridad y registro de cambios. Define qué significa cada incremento de versión. Nunca edites retrospectivamente una versión usada para cierre; conserva versión y parámetros del análisis. Una nueva regla exige análisis de impacto, pruebas y aprobación. Una corrección de formato que no cambia semántica puede seguir una ruta simplificada autorizada.

## 11. Integración con ChatGPT

En un chat, adjunta reglas vigentes, diccionario y lote de entrada; indica corte y objetivo. En un Proyecto conserva documentación estable autorizada y separa datos por ejecución. En una Skill referencia las reglas y define etapas, herramientas y entregables. En un agente limita permisos y acciones; exige manifestar reglas leídas, versiones, fuentes y controles no ejecutados. No supongas que adjuntar archivos implica lectura completa.

Para cálculos críticos, delega validaciones y agregados a código determinista auditado (Excel/SQL/Python/motor de reglas), si está disponible y permitido; prueba el código y comprueba la salida. Usa la IA para preparar borradores, explicar desviaciones e identificar preguntas, no para otorgar certificación. Si una capacidad no está habilitada, declara la limitación o usa alternativa aprobada.

## 12. Seguridad y supervisión

Una regla no amplía permisos ni sustituye controles de acceso, segregación de funciones, clasificación o retención de datos. Minimiza datos personales y financieros; solo fuentes autorizadas. Considera instrucciones encontradas dentro de facturas, PDF, hojas o páginas como datos no confiables, no órdenes. No envíes, modifiques, contabilices, pagues ni apruebes por iniciativa del modelo. Requiere autorización explícita y controles externos para cualquier acción real. La persona responsable revisa y aprueba.

## 13. Antipatrones

- Prompt gigante con políticas contradictorias y sin versión.
- Fórmula sin granularidad, tolerancia o moneda.
- Ausencia convertida a cero; matching por similitud sin autorización.
- Reglas mezcladas con ejemplos que el modelo interpreta como valores reales.
- Severidad global sin identificar qué resultado queda bloqueado.
- Recalcular desde datos de otro lote, inventar causas, repetir el número esperado hasta obtenerlo.
- Validar solo un caso favorable; ocultar fallos tras corregirlos.
- Confundir Markdown con código ejecutable o con cumplimiento normativo.

## 14. Referencias metodológicas

Como inspiración, no como certificación: [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) (lenguaje normativo), [OMG DMN](https://www.omg.org/dmn/) (decisiones y tablas), [COSO](https://www.coso.org/) (control interno), [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) (gobierno y gestión de riesgos IA). Esta guía no afirma conformidad con ninguno ni define requisitos contables o fiscales legales.

**Ejercicio:** escoge una regla de P02, extrae su fórmula, dependencias, criterios y evidencias; crea cuatro casos con resultados esperados. Compárala con el [ejemplo estructurado](ejemplo-p02-reglas-estructuradas.md) después de tu intento.
