# Catálogo de 50 reglas financieras adaptables
**v1.0 · diciembre 2026 · Ejemplos docentes, no políticas corporativas**

[Guía](guia-reglas-financieras.md) · [Plantillas](plantillas-reglas-financieras.md) · [Validación](guia-validacion-reglas.md)

## Cómo interpretar las fichas

Cada fila es una semilla de regla, no una especificación lista para producción. La fuente describe la entidad lógica, no nombres de campos de un ERP. Vincúlala al diccionario real; aprueba población, vigencia, moneda, signos, precisión, tolerancia y responsable. U = umbral aprobado; T = tolerancia aprobada, ambos con unidad y comparación explícitas. No se asigna un valor universal. En los casos numéricos se indica T o U cuando resulta relevante; los demás usan igualdad exacta del ejemplo. Las cantidades monetarias ilustrativas son EUR; usa aritmética decimal.

**Precondiciones comunes:** fuentes autorizadas, versión y corte explícitos, campos requeridos válidos, claves y cardinalidades verificadas; unidades y moneda compatibles. Si no aplica, NO APLICABLE; si faltan requisitos, NO EVALUABLE o PARCIAL con impacto. No imputar, modificar origen ni realizar acciones reales. Cada incumplimiento de una condición obligatoria es ERROR; una condición de revisión es ALERTA. La severidad y el alcance de bloqueo deben aprobarse; mientras exista error de integridad no validar el agregado afectado. Un cálculo válido puede tener un resultado financiero negativo sin ser un error. Por cada fila, registrar ID, clave, fuente, esperado, observado, delta/unidad y método; escalar al propietario correspondiente. Los casos de la columna final son pruebas sintéticas con salida esperada; añadir casos de ausencia, frontera y combinados antes del uso.

## 1. Calidad e integridad de datos (6)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-DQ-001 · Unicidad | Diario; asiento + línea | Cada clave primaria debe aparecer una sola vez. Aislar todos los duplicados. | Clave y filas; A/1 dos veces → ERROR, no deduplicar. |
| FIN-DQ-002 · Referencias | Proyectos y maestro clientes; cliente_id | Cada referencia no nula obligatoria debe existir en maestro autorizado. | Clave huérfana; C9 inexistente → ERROR. |
| FIN-DQ-003 · Campos obligatorios | Facturas; línea | Los campos requeridos por esquema deben existir y no ser nulos. Cero no es ausencia. | Campo y valor; base nula → ERROR de datos, cálculo dependiente NO EVALUABLE. |
| FIN-DQ-004 · Tipos | Movimientos; fecha e importe | Validar tipo y formato según diccionario; no reinterpretar valores ambiguos. | Valor bruto y tipo; 2026-02-30 → ERROR. |
| FIN-DQ-005 · Corte | Movimientos; fecha autorizada | Incluir solo fechas en ventana aprobada; exclusiones legítimas no son errores. | Fecha, ventana y conteos; 2026-11-01 con corte 2026-10-31 → excluido. |
| FIN-DQ-006 · Cardinalidad | Pedidos y recepciones; pedido_linea_id | Preagregar lado N; verificar que totales y claves del lado 1 se conservan. | Conteos y sumas; pedido 100 con dos recepciones no debe convertirse en 200 → ERROR si ocurre. |

## 2. Contabilidad y P&L (6)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-GL-001 · Cuadre | Diario; asiento, entidad y moneda | Delta = sum(debe) − sum(haber); ERROR si abs(delta)>T. | Asiento, sumas; 100 vs 99,99 con T=0,01 → CORRECTO. |
| FIN-GL-002 · Mapeo | Diario y plan de cuentas; cuenta y vigencia | Cada cuenta incluida en P&L debe tener mapeo único válido; excluir solo por política. | Cuenta y versión; cuenta sin mapeo → ERROR, P&L afectada provisional. |
| FIN-GL-003 · Período | Diario; fecha contable y período | Fecha debe corresponder al período contable según calendario autorizado, incluidas reglas de ajustes. | Fecha y período; octubre asignado a septiembre sin excepción → ERROR. |
| FIN-GL-004 · Ingresos | Diario y mapeo; proyecto/mes | Bajo convención aprobada haber−debe para cuentas de ingresos, sumar solo cuentas mapeadas. | Detalle por cuenta; haber 120, debe 20 → 100. |
| FIN-GL-005 · Costes directos | Diario y mapeo; proyecto/mes | Bajo convención debe−haber, sumar únicamente cuentas directas definidas. | Cuenta y signo; debe 80, haber 10 → 70. |
| FIN-GL-006 · Resultado | P&L; entidad/mes | Resultado operativo ilustrativo = ingresos − directos − gastos operativos según mapeo, sin dobles imputaciones. | Tres componentes; 100−60−20 → 20. |

## 3. Facturación y compras (6)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-COM-001 · Recepción | Pedido y recepciones; línea de pedido | Sum(cantidad recibida válida) no supera cantidad pedida + T unidades; parciales legítimos permitidos. | Clave y cantidades; 4+6 de 10 → CORRECTO; 11 de 10 con T=0 → ERROR. |
| FIN-COM-002 · Precio | Pedido, recepción y factura; línea | Delta = precio unitario factura − pedido; misma moneda/unidad; abs(delta)>T EUR/unidad → ERROR. | Precios; 100 vs 100,02 con T=0,01 → ERROR. |
| FIN-COM-003 · GRNI | Recepción y facturas válidas; recepción | GRNI = base recibida − base facturada, sin impuesto; preagregar por recepción. | Bases; 400−300 → 100 pendiente válido. |
| FIN-FAC-001 · Base | Factura; línea | Base esperada = cantidad × precio − descuentos autorizados según orden y redondeo definidos; abs(delta)>T → ERROR. | Factores; 2×100−10 → 190. |
| FIN-FAC-002 · Impuesto | Factura y regla fiscal aprobada; línea | Aplicar tasa, exención y base según política vigente; sin tasa demostrada NO EVALUABLE. | Base, tasa y fecha; supuesto docente 100×21% → 21. |
| FIN-FAC-003 · Total | Factura; línea | Total = base + impuestos − retenciones u otros ajustes según definición autorizada; comprobar abs(delta)<=T. | Componentes; base 100, impuesto 21, sin retención → 121. |

## 4. Conciliaciones (5)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-CON-001 · Huérfanos | Facturas y diario; clave tipada | Unión completa; identificar faltantes izquierda/derecha dentro de población autorizada. | Clave y lado; factura F1 sin asiento → ERROR. |
| FIN-CON-002 · Importe | Facturas y diario; clave tipada | Agregar contabilidad por clave; comparar mismo concepto (base con base, bruto con bruto). | Importes; 121 vs 120 con T=0,01 → ERROR. |
| FIN-CON-003 · Fecha | Factura y asiento; clave | Comparar fechas según política de contabilización, documentar desfases autorizados. | Dos fechas; diferencia no justificada bajo igualdad exigida → ERROR. |
| FIN-CON-004 · Banco | Extracto y mayor; moneda/cuenta/corte | Conciliar saldo contable con bancario más partidas conciliatorias autorizadas; diferencia residual >T → ERROR. | Saldos y partidas; banco 100 + ingreso en tránsito 20 = mayor 120 → CORRECTO. |
| FIN-CON-005 · Inventario | Inventario técnico y comercial; proyecto/referencia/corte | Unión completa, unidad canónica idéntica; delta técnico−comercial; faltantes o abs(delta)>T unidades → ERROR. | Referencia y unidad; 10−8 con T=0 → 2, ERROR. |

## 5. Cobros, pagos y aging (5)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-AR-001 · Saldo AR | Factura venta y aplicaciones; línea | Bruto − cobros/abonos válidos al corte según signo; no incluir futuros. | 121−50=71; cobro posterior 71 excluido. |
| FIN-AR-002 · Tramo | Saldo positivo y vencimiento; línea | Días=max(0,corte−vencimiento); 0 no vencida, 1–30, 31–60, 61–90, >90. | Fechas; 30→1–30, 31→31–60. |
| FIN-AR-003 · Prioridad | Saldo y días; línea | Si saldo positivo y días>U días, ALERTA; no equivale a deterioro. | Saldo 71, días 31, U=30 → ALERTA. |
| FIN-AP-001 · Saldo AP | Factura compra y aplicaciones; línea | Bruto − pagos/abonos válidos al corte según signo; no compensar AR/AP sin política aprobada. | 121−100=21. |
| FIN-AP-002 · Sobreaplicación | Factura y aplicaciones; línea | Si aplicaciones válidas superan bruto + T, ERROR salvo tratamiento autorizado de anticipo/abono. | 121 vs 130, T=0,01 → ERROR. |

## 6. Devengos y WIP (5)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-WIP-001 · Hitos | Hitos, aceptación y contrato; hito | En supuesto docente de hito aceptado, un devengo en fecha de aceptación por valor pactado; pendiente no devengado por esa regla. | Hito 500 aceptado antes del corte → 500; pendiente → no incluir. |
| FIN-WIP-002 · Recurrente | Contrato y servicio mensual; proyecto/mes | Bajo supuesto de servicio completado, cuota pactada en fin de mes; no inferir prorrateo. | Mes completo y cuota 100 → 100. |
| FIN-WIP-003 · T&M | Horas y tarifa vigente; proyecto/mes | Sumar horas cargables válidas por tarifa aplicable; redondear según política. | 8 h×125=1.000, 2 h no cargables excluidas. |
| FIN-WIP-004 · Saldo | Devengos y facturas vinculadas; devengo | Base devengada − base facturada válida, sin IVA; vínculos ambiguos quedan sin asignar. | 1.000−600=400; factura sin vínculo → saldo provisional. |
| FIN-WIP-005 · Exposición | WIP calculado y snapshot; proyecto/corte | Comparar suma por proyecto con snapshot bajo misma definición; abs(delta)>T → ERROR. | 400 vs 390 con T=0,01 → ERROR. |

## 7. Contratos y adendas (4)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-CTR-001 · Vigencia | Contrato, adendas y fecha servicio; cláusula | Usar cláusula aplicable demostrada por fechas, alcance y modificación expresa; conflicto no resuelto → NO EVALUABLE. | Documento/página/cláusula; 110→125 desde julio, servicio agosto → 125. |
| FIN-CTR-002 · Tarifa | Contrato vigente y factura; línea | Precio factura debe coincidir con tarifa aplicable dentro de T EUR/unidad. | 125 esperado, 110 observado, T=0 → −15, ERROR. |
| FIN-CTR-003 · Cantidad | Partes aprobados y contrato; servicio/período | Contrastar cantidad facturable autorizada con factura, considerando parciales y topes. | 96 h autorizadas, 100 facturadas con T=0 → ERROR. |
| FIN-CTR-004 · SLA | Contrato y evidencias de servicio; indicador/período | Calcular métrica y eventual penalización con fórmula y exclusiones explícitas; si falta evidencia no inferir penalización. | SLA mínimo 99%, medición 98% → incumplimiento; importe solo si fórmula disponible. |

## 8. Rentabilidad y márgenes (4)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-MAR-001 · GM | Ingresos y directos conciliados; proyecto/mes | GM = ingresos−costes directos según mapeo vigente. | 100−60=40. |
| FIN-MAR-002 · GM% | GM e ingresos; mismo grano | GM/ingresos×100 si ingresos distintos de cero; cero → NO APLICABLE; nulo → NO EVALUABLE. | 40/100→40%; ingresos 0→NO APLICABLE. |
| FIN-MAR-003 · Agregado | P&L por proyecto; cartera | GM% agregado = sum(GM)/sum(ingresos)×100; no promedio simple. | 100 ingresos y GM 40; 900 y GM 90 → 13%. |
| FIN-MAR-004 · Alerta | GM% y umbral aprobado; proyecto/mes | Si GM% evaluable <U%, ALERTA; delta en puntos porcentuales. | GM%=15%, U=20% → −5 pp, ALERTA. |

## 9. Forecast y presupuesto (5)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-FC-001 · Comparador | Real, presupuesto, forecast; proyecto/mes/versión | Seleccionar versión y escenario autorizados al corte; no usar una revisión futura ni imputar faltantes. | Forecast posterior al corte → excluir, comparador ausente NO EVALUABLE. |
| FIN-FC-002 · Delta | Real y comparador; misma métrica y grano | Delta = real−comparador; favorable/desfavorable según tipo de métrica, no solo signo. | Ingresos 110 vs 100 → +10; coste 110 vs 100 → +10 desfavorable. |
| FIN-FC-003 · Delta % | Real y comparador; misma métrica | Convención ejemplo (real−comparador)/abs(comparador)×100; cero → NO APLICABLE. | 110 vs 100 → +10%; vs 0 → NO APLICABLE. |
| FIN-FC-004 · EAC | Real acumulado y forecast futuro; proyecto/año | EAC = real hasta corte + forecast posterior hasta fin de horizonte, sin solapar meses. | Real 80 + futuro 20 → 100. |
| FIN-FC-005 · Escenario | Base y supuestos; proyecto/mes | Aplicar cambios autorizados a drivers una vez; mantener base intacta y reconciliar puente. | Base 100, supuesto −10% ingresos → 90; no aplicar dos veces. |

## 10. Cierre mensual (4)

| ID · objetivo | Fuente / grano | Lógica y criterio | Evidencia y caso de prueba |
|---|---|---|---|
| FIN-CIE-001 · Completitud | Manifiesto y fuentes; ejecución | Verificar presencia, versión, corte y esquema de entradas obligatorias; dependencia ausente impide validación afectada. | Falta operaciones → controles dependientes NO EVALUABLES. |
| FIN-CIE-002 · Conciliación total | P&L por proyecto y total; entidad/mes | Sumar proyectos y partidas corporativas según alcance, comparar total oficial; abs(delta)>T → ERROR. | 100+20 corporativo vs 120 → CORRECTO. |
| FIN-CIE-003 · Estado técnico | Inventario de controles; ejecución | Si control crítico requerido falla o no se evalúa, bloquear resultado afectado; otros controles pueden continuar. | Un crítico no evaluable y 99 correctos → no certificar. |
| FIN-CIE-004 · Aprobación | Informe y registro de aprobación; ejecución | Informe calculado no equivale a aprobado; solo aprobación registrada por responsable autorizado cambia estado. | Sin aprobación → PENDIENTE DE REVISIÓN HUMANA. |

## Adaptación

Escoge los IDs necesarios y desarrolla fichas completas con la [plantilla B](plantillas-reglas-financieras.md). Define dependencias, umbrales, autoridad, severidad, datos y criterios reales antes de activar. Los IDs de este catálogo son ilustrativos y no sustituyen los IDs específicos de un proceso; evita colisiones al integrarlos. La semántica contable, fiscal y contractual depende de la organización y la normativa aplicable.
