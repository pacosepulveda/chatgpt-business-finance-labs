# Chuleta de ingeniería de reglas financieras
**Consulta rápida · v1.0 · diciembre 2026**

[Guía](guia-reglas-financieras.md) · [Plantillas](plantillas-reglas-financieras.md) · [Catálogo](catalogo-reglas-financieras.md) · [Validación](guia-validacion-reglas.md)

## Antes de redactar

- [ ] Identifico objetivo, propietario, fuente de autoridad y versión vigente.
- [ ] Sé qué entidad, período, moneda, nivel de detalle y fuentes cubre.
- [ ] Distingo política real, convención docente y supuesto de escenario.

## Anatomía de cada regla

| Campo | Pregunta |
|---|---|
| ID y nombre | ¿Se puede citar sin ambigüedad? |
| Alcance | ¿A quién, cuándo y a qué registros aplica? |
| Fuentes y claves | ¿Qué tablas/campos y relaciones autorizadas utiliza? |
| Prerrequisitos | ¿Qué controles deben superarse primero? |
| Lógica | ¿Qué fórmula o condición exacta se evalúa? |
| Tolerancia | ¿Qué unidad, límite, comparación y redondeo? |
| Resultado | ¿Qué estados y severidad produce? |
| Fallo/ausencia | ¿Qué se bloquea, qué continúa, qué se escala? |
| Evidencia | ¿Qué datos permiten reproducirlo? |
| Pruebas | ¿Qué ejemplos normal, error, frontera y ausente lo verifican? |

## Verbos

DEBE = obligación · NO DEBE = prohibición · DEBERÍA = recomendación con excepción justificada · PUEDE = opción permitida.

Evita «significativo», «razonable», «parecido», «habitual» y «completar» si no existe un criterio verificable.

## Antes de ejecutar

- [ ] Reglas aprobadas y diccionario accesibles; versión y corte explícitos.
- [ ] Fuentes autorizadas, claves, tipos, cardinalidad y filtros comprobados.
- [ ] No mezclar períodos, escenarios, versiones o lotes.
- [ ] Datos ausentes no son cero; cruces ambiguos no son hechos.
- [ ] Cálculos críticos mediante procedimiento determinista comprobado cuando sea posible.
- [ ] Solo acciones autorizadas; no editar origen ni aprobar ni pagar.

## Antes de aceptar

- [ ] Comparar casos de prueba con un oráculo independiente.
- [ ] Verificar claves, filas incluidas/excluidas, importes, fórmulas y totales.
- [ ] Separar ejecución, resultado, gravedad y aprobación.
- [ ] Registrar fuente, esperado, observado, delta y acción por excepción.
- [ ] Indicar controles parciales/no evaluables y efecto sobre la conclusión.
- [ ] Preservar evidencia, versión y revisión humana; repetir regresión tras cambios.

**Regla de oro:** no declarar validado lo que no se ha comprobado. Markdown documenta el criterio; no garantiza que el modelo lo ejecute.
