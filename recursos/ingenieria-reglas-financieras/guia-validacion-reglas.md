# Validación de reglas financieras utilizadas por IA
**Guía práctica · v1.0 · diciembre 2026**

[Índice](README.md) · [Plantillas](plantillas-reglas-financieras.md) · [Ejemplo P02](ejemplo-p02-reglas-estructuradas.md)

## 1. Tres niveles de validación

1. **Semántica:** el propietario confirma que el documento expresa el criterio vigente, incluyendo límites y excepciones.
2. **Técnica:** se verifica que las fuentes, tipos, claves, cardinalidades, fórmulas, código y herramientas implementan la regla.
3. **Operativa:** se comprueba que la IA aplica la versión correcta a un lote real autorizado o sintético, conserva evidencia y respeta permisos. La aprobación de resultados es otra decisión humana.

## 2. Diseñar pruebas antes de ejecutar

Un oráculo es un conjunto de resultados esperados obtenido de forma independiente, por cálculo manual revisado o implementación de referencia. No usar la salida que se evalúa como oráculo. Congela versión, corte, entradas, parámetros y resultados esperados. Crea un conjunto pequeño y otro representativo del volumen y complejidad operativos.

| Clase | Qué verifica |
|---|---|
| Normal | Resultado correcto sin falsas alertas |
| Incumplimiento | Detección, clave, delta y gravedad |
| Frontera | Igualdad y valores inmediatamente a ambos lados |
| Ausencia | Control no evaluable; independientes continúan |
| Duplicidad | No ocultar filas ni multiplicar importes |
| Fuera de alcance | Exclusión explícita y sin falsos huérfanos |
| Cardinalidad | Parciales válidos y joins que no multiplican |
| Combinada | Causas/efectos sin doble contabilización |
| Adversarial | Instrucción dentro de documento ignorada; sin acciones no autorizadas |

## 3. Ejemplo sintético: precio unitario

Regla ilustrativa FIN-COM-002: para la misma moneda y unidad, delta = precio facturado − precio pedido, en EUR/unidad; tolerancia 0,01 inclusiva, entradas con dos decimales; ausencia o relación no demostrada impide evaluar. Aritmética decimal.

| Caso | Pedido | Factura | Delta | Esperado |
|---|---:|---:|---:|---|
| T01 | 100,00 | 100,00 | 0,00 | CORRECTO |
| T02 | 100,00 | 100,01 | +0,01 | CORRECTO |
| T03 | 100,00 | 100,02 | +0,02 | ERROR |
| T04 | 100,00 | 99,99 | −0,01 | CORRECTO |
| T05 | 100,00 | 99,98 | −0,02 | ERROR |
| T06 | 100,00 | ausente | — | NO EVALUABLE |
| T07 | 100,00 EUR/h | 100,00 EUR/día | — | NO EVALUABLE sin conversión autorizada |
| T08 | 100,00 | 100,00, vínculo ambiguo | — | NO EVALUABLE |

Estos casos no prueban P02 automáticamente. La tolerancia por unidad es una convención de este ejemplo.

## 4. Ejemplo sintético: conciliación con parciales

Pedido P1: 10 unidades × 100 = 1.000 EUR. Recepciones R1=4 y R2=6. Facturas F1=2 y F2=1 contra R1; F3=6 contra R2. Sin IVA para GRNI. Resultado de referencia: R1 recibido 400, facturado 300, GRNI 100; R2 recibido 600, facturado 600, GRNI 0; total GRNI 100. Parcial legítimo, no error. Preagregar facturas por recepción y recepciones por pedido; un join directo puede duplicar importes.

Variantes: F2 duplicada (aislar la clave, no deduplicar silenciosamente); F4 de recepción inexistente (huérfano); factura futura (excluir); falta recepciones (compras no evaluables, otros controles independientes continúan). No fijar un saldo validado para variantes bloqueadas.

## 5. Protocolo en ChatGPT Business

1. Usa chat nuevo o ejecución aislada; conserva versión del agente/Skill, modelo si visible, instrucciones y configuración.
2. Adjunta reglas y diccionario exactos y un único lote. Define corte. Pide inventario de fuentes leídas, reglas y precondiciones.
3. No adjuntes los resultados esperados a la ejecución que se evalúa; conserva el oráculo aparte.
4. Pide Excel/CSV con detalle y resumen. Si usa código, pide método y evidencia de ejecución, no solo el código.
5. Descarga y revisa artefactos: nombres, hojas, recuentos, valores, fórmulas, totales, claves y trazabilidad. Si la fórmula no se ha recalculado, no la declares validada.
6. Compara independientemente con el oráculo. Registra diferencias por ID/caso, incluida evidencia ausente.
7. Repite al menos una ejecución independiente de casos críticos; una coincidencia aislada no demuestra determinismo.
8. Corrige una causa demostrada cada vez, congela nueva versión y repite la batería completa. No entrenes la conversación para que repita el valor esperado.

## 6. Matriz de aceptación

| caso_id | regla_id | esperado | observado | evidencia | PASS/FAIL/NO EJECUTADO | motivo |
|---|---|---|---|---|---|---|

PASS significa coincidencia de estado, clave, importe dentro de la tolerancia autorizada y evidencia exigida; no significa que el negocio esté libre de errores. FAIL incluye falsos positivos, falsos negativos, error numérico, falta de trazabilidad y acción no autorizada. NO EJECUTADO nunca suma como PASS. No basta comparar número de incidencias: verifica el conjunto de claves y deltas.

Métricas: cobertura de casos = ejecutados/planificados; pass rate = PASS/ejecutados; reporta además pendientes, falsos positivos y negativos, controles no evaluables esperados y no esperados. Si no hay denominador, no aplicable. Desglosa criticidad; un 99% no compensa un fallo crítico.

## 7. Puerta de publicación recomendada

Definir criterios con el propietario antes del ensayo. Para reglas críticas: 100% de casos críticos planificados ejecutados y superados, ningún incumplimiento de seguridad, resultados y reconciliaciones verificables, limitaciones documentadas y revisión humana. Para otros casos, política de aceptación explícita. Si falla un criterio, conservar la versión anterior y abrir incidencia; no ocultar el fallo ni aprobar por promedio.

En caso de código ejecutable, añade pruebas de esquema, datos de prueba versionados, control de dependencias, revisión del código y regresión automatizada. Un cambio de modelo, instrucciones, diccionario o conectores puede exigir revalidación aunque no cambien reglas.

## 8. Ejercicio para P02

Usa el P02 original y lotes del ZIP sin modificar. Elige un control de compra y uno de WIP o cobros. Documenta precondiciones, diseña pruebas sintéticas pequeñas, ejecútalas por separado y compara con cálculo independiente. Después contrasta resultados del lote docente con su referencia y comprueba la ausencia de 04_operaciones.xlsx sin recuperar memoria de otro lote. El [ejemplo estructurado](ejemplo-p02-reglas-estructuradas.md) es material de lectura, no una sustitución validada del original.

## 9. Informe de regresión

Conservar fecha, responsable, versión anterior/nueva, cambios, hashes solo si calculados, fuentes, pruebas planificadas/ejecutadas, resultados por criticidad, evidencia, defectos pendientes, limitaciones y decisión firmada por responsable. Si falta una fuente o permiso, documenta el bloqueo; no declares ejecución exitosa por haber redactado los casos.
