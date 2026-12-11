# Plantillas reutilizables de reglas financieras
**v1.0 · diciembre 2026**

[Guía](guia-reglas-financieras.md) · [Catálogo](catalogo-reglas-financieras.md) · [Validación](guia-validacion-reglas.md)

Copia y adapta los bloques Markdown. Los campos entre corchetes son obligatorios cuando correspondan: resuélvelos con el propietario del proceso; no los inventes ni apruebes automáticamente. Los ejemplos no son políticas corporativas.

## A. Documento de reglas de un proceso

```markdown
# [Nombre del proceso] — reglas de negocio

- ID del conjunto: [identificador]
- Versión: [versión]
- Estado: BORRADOR
- Vigencia: [desde / hasta]
- Propietario / aprobador: [roles]
- Ámbito: [entidad, proceso, jurisdicción, moneda]
- Fuente de autoridad: [política, cláusula, procedimiento y versión]
- Diccionario: [archivo y versión]
- Entradas: [fuentes autorizadas y esquema]
- Exclusiones: [fuera de alcance]

## Convenciones
- Corte y fechas: [criterios]
- Granularidad, moneda, signos: [criterios]
- Redondeo, precisión y tolerancias: [criterios]
- Versiones y escenarios: [criterios]
- Precedencia: [regla aprobada; si no existe, escalar conflicto]
- Ausencia: no sustituir por cero ni recuperar otro lote.
- Restricciones: solo lectura y propuesta; aprobación humana.

## Inventario de controles
| ID | Nombre | Dependencias | Severidad | Resultado afectado |
|---|---|---|---|---|
| [ID] | [nombre] | [IDs] | [según política] | [alcance] |

## Reglas
[Insertar reglas de la plantilla B]

## Entregables y evidencia
[Plantilla E, estados, evidencias por registro, totales y limitaciones]

## Pruebas y aceptación
[Casos de prueba, oráculo, cobertura y responsable]

## Historial
| Versión | Vigencia | Cambio | Motivo | Pruebas | Aprobador |
|---|---|---|---|---|---|
```

## B. Regla atómica

```markdown
## [FIN-AREA-NNN] — [Nombre]
- Objetivo: [riesgo o cálculo]
- Autoridad y propietario: [referencia y rol]
- Alcance/vigencia: [entidad, período, población]
- Fuentes: [tabla.campo, clave, cardinalidad y diccionario]
- Prerrequisitos: [IDs y condición]
- Aplicabilidad: [condición; fuera de ella NO APLICABLE]
- Lógica: [fórmula/condición inequívoca]
- Precisión/tolerancia: [unidad, redondeo, límite inclusivo o no]
- Resultado esperado: [estado por condición]
- Severidad e impacto: [qué queda bloqueado o provisional]
- Ausencia: [NO EVALUABLE o parcial; qué continúa]
- Evidencia: [clave, fuente, esperado, observado, delta, método]
- Acción: [responsable y propuesta, no ejecución automática]
- Pruebas: [IDs de casos con entradas y salidas esperadas]
```

## C. Tabla de decisión

```markdown
## [ID] — Clasificación de [objeto]
Aplicar en orden; primera condición verdadera gana.
Validar primero [prerrequisitos].
| Prioridad | Condición | Resultado | Gravedad | Acción |
|---|---|---|---|---|
| 1 | [dato requerido ausente] | NO EVALUABLE | [impacto] | Solicitar fuente |
| 2 | [fuera del ámbito] | NO APLICABLE | — | Registrar motivo |
| 3 | [incumplimiento] | ERROR | [severidad] | [revisión] |
| 4 | [umbral] | ALERTA | [severidad] | [revisión] |
| 5 | [condición válida] | CORRECTO | — | Registrar evidencia |
| 6 | Cualquier otra condición | NO EVALUABLE | [impacto] | Escalar ambigüedad |
```

Ajusta el orden: una regla inequívocamente no aplicable no requiere entradas propias. Comprueba solapamientos, fronteras y cobertura.

## D. Regla de cálculo o conciliación

```markdown
## [ID] — [indicador]
- Unidad/grano: [EUR por línea, proyecto/mes, etc.]
- Población: [filtros y corte]
- Fuente izquierda/derecha: [tablas y claves exactas]
- Cardinalidad: [1:1, 1:N; preagregar por clave]
- Cálculo: [fórmula y orden de redondeos]
- Comparador: [versión, escenario y definición]
- Delta = observado − esperado [unidad]
- Tolerancia: [valor y regla de igualdad]
- Tratamiento de huérfanos: [ambas direcciones]
- Datos nulos, duplicados o denominador cero: [criterios]
- Control total: [recuento y reconciliación antes/después]
- Evidencia y acción: [detalle y revisión]
```

## E. Contrato de evidencia

```markdown
### Ejecución
- run_id, corte, versión de reglas y diccionario
- fuentes y versiones, hashes solo si calculados
- método y herramienta realmente ejecutados
- población, incluidos/excluidos y controles pendientes

### Resultado por regla
| regla_id | alcance | estado_ejecución | resultado | severidad | motivo |
|---|---|---|---|---|---|

### Detalle
| excepción_id | regla_id | clave | fuente/hoja/fila | esperado | observado | delta/unidad | causa o hipótesis | impacto | acción/responsable |
|---|---|---|---|---|---|---|---|---|---|

### Conclusión
[Completo para revisión / parcial / bloqueado según reglas]
[Aprobación humana pendiente]
```

## F. Pruebas y cambios

```markdown
| caso_id | regla_id | versión | entrada sintética | esperado | evidencia esperada | criticidad |
|---|---|---|---|---|---|---|
| [id] | [id] | [v] | [normal] | [resultado] | [clave/valor] | [nivel] |
| [id] | [id] | [v] | [error] | [resultado] | [clave/valor] | [nivel] |
| [id] | [id] | [v] | [frontera] | [resultado] | [clave/valor] | [nivel] |
| [id] | [id] | [v] | [ausente] | [resultado] | [clave/valor] | [nivel] |

Cambio propuesto: [ID, antes/después, autoridad y vigencia]
Impacto: [reglas, indicadores, pruebas, Skills/agentes y consumidores]
Regresión: [casos ejecutados, evidencia, fallos y decisión]
Aprobación: [responsable humano y fecha]
```

## G. Prompts auxiliares para trabajar con las reglas

**Extraer criterios (borrador):**

> Lee únicamente las políticas autorizadas adjuntas. Propón un inventario de reglas atómicas con ID, referencia exacta, ámbito, fórmula, excepciones y evidencia. Separa reglas explícitas de interpretaciones e información faltante. No inventes umbrales, no apruebes nada. Entrega preguntas al propietario.

**Revisión crítica:**

> Revisa el archivo de reglas y el diccionario. Identifica ambigüedades, contradicciones, campos inexistentes, unidades, límites, cardinalidades y dependencias. Para cada hallazgo cita ID y fragmento, explica impacto y propone cambio sin aplicarlo. No decidas una política ausente.

**Diseñar pruebas:**

> Diseña casos sintéticos normales, erróneos, de frontera, ausentes y combinados para cada ID. Propón resultados esperados con cálculo verificable. No uses las respuestas del agente como verdad; señala lo que requiere revisión financiera independiente.

**Ejecutar:**

> Aplica exclusivamente la versión aprobada adjunta, al lote y corte indicados. Declara fuentes efectivamente leídas y reglas aplicables; ejecuta cálculos verificables. Registra evidencias, controles parciales/no evaluables y efecto sobre la conclusión. No modifiques fuentes ni ejecutes acciones externas. Si hay conflicto o falta información, escala.

**Modificar:**

> Propón una nueva versión con cambios mínimos para los hallazgos demostrados. No cambies criterios financieros sin autorización. Entrega diferencias, impacto y casos de regresión; conserva la versión anterior.

Los prompts son auxiliares, no sustituyen reglas ni validación. No adjuntes datos reales sin autorización.
