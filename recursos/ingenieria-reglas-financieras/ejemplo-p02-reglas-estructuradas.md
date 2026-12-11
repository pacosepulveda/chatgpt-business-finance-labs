# P02 — Ejemplo de reglas financieras estructuradas
**Ejemplo docente · v1.0 · diciembre 2026 · NO sustituye P02-reglas.md**

[Índice](README.md) · [Guía](guia-reglas-financieras.md) · [Validación](guia-validacion-reglas.md)

## 0. Identificación y alcance

- Fuente de referencia: P02/P02-reglas.md, HST v1.1, 2026-12-03, distribuido en HST-Laboratorios.zip de [release v1.0.0](https://github.com/pacosepulveda/chatgpt-business-finance-labs/releases/tag/v1.0.0).
- Estado: ejemplo de reorganización documental, sin regresión ejecutada contra los lotes. La fuente original prevalece en la práctica. Si hay discrepancia, documentarla y usar el original.
- Autoridad: reglas docentes HST, no políticas de ninguna empresa real. Aprobación operativa: ninguna; solo material complementario.
- Objetivo: control de compras, inventarios, devengos/WIP, cobros/pagos y contraste contable focalizado.
- Diccionario: P02/P02-diccionario.md del mismo ZIP; emplear las claves y campos allí definidos. Las fuentes estables son reglas y diccionario; los libros se adjuntan por lote.
- Entradas: 01_maestros.xlsx, 02_contabilidad.xlsx, 03_facturacion.xlsx (incluye pedidos, recepciones, aplicaciones e inventarios), 04_operaciones.xlsx (devengos, hitos y WIP).
- Propietario sugerido para revisión docente: responsable de control financiero del escenario. La revisión y aprobación siempre son humanas.

## 1. Convenciones y controles de entrada

Los IDs son específicos del ejemplo P02; no corresponden a los IDs del catálogo general.

| ID | Control obligatorio | Incumplimiento / evidencia |
|---|---|---|
| P02-DQ-01 | Verificar presencia de libros, hojas, columnas, tipos, fechas, claves únicas y FK según diccionario. | Inventario por hoja y comprobaciones realizadas; estado completado, incidencia, parcial o no evaluable. No afirmar integridad exhaustiva sin comprobación. |
| P02-DQ-02 | Aislar claves duplicadas sin eliminar silenciosamente ni multiplicar importes. | Clave, filas, controles dependientes; saldos afectados provisionales. |
| P02-DQ-03 | Si falta fuente, solicitarla o confirmar indisponibilidad; continuar solo controles independientes. | Controles dependientes NO EVALUABLES. No recuperar datos de otro lote ni sustituir ausencia por cero. |
| P02-DQ-04 | Delimitar ventana desde 01/09 del año del corte hasta corte inclusive, antes de cruces, agregados y búsqueda de huérfanos. No mezclar años 2025 y 2026. | Fecha, corte, recuentos incluidos/excluidos. Inventarios y WIP de fuente son snapshots al corte. |
| P02-DQ-05 | EUR; redondeo por línea a céntimos ROUND_HALF_UP; tolerancia 0,01 EUR y 0,01 unidades. IVA docente 21% sobre base; total=base+IVA. Comparar unidades solo si unidad canónica idéntica. | Unidad, precisión, base, IVA, total y diferencias cuando proceda. No inferir conversiones. |

Para todas las reglas: validar aplicabilidad, fuentes y claves antes de calcular; no interpretar falta como cero. Aplicar tolerancias de la fuente original en la unidad correspondiente. En controles de consistencia monetaria o de unidades, documentar la comparación; no aplicar tolerancia monetaria a claves o fechas. No se asigna una severidad nueva por ID: conservar clasificación de la regla original y marcar resultados afectados como provisionales/no evaluables cuando corresponda.

## 2. Compras y GRNI

Fuentes: maestros y tablas de compras de 03_facturacion.xlsx. Prerrequisitos: P02-DQ-01 a 05 para fuentes pertinentes. Relación pedido por pedido_linea_id; recepción por recepcion_id y pedido_linea_id; agregar recepciones por pedido y facturas por recepción. No usar cruces ambiguos.

| ID | Lógica y aceptación | Evidencia y acción |
|---|---|---|
| P02-COM-01 | Cantidad recibida no supera pedida. | Clave de pedido, cantidades y delta. Parcial legítimo no es error. |
| P02-COM-02 | Cantidad facturada no supera recibida. | Recepción, facturas, cantidades y delta. Parcial legítimo no es error. |
| P02-COM-03 | Precio de factura igual al pedido; base = cantidad × precio. Aplicar convenciones P02-DQ-05. | Cantidad, tarifa, base, IVA y total esperados/observados y diferencias. |
| P02-COM-04 | Proveedor y claves consistentes; fechas pedido <= recepción <= factura. | Claves, proveedores y fechas; registrar incoherencia. |
| P02-COM-05 | GRNI por recepción = base recibida − base facturada, sin IVA, después de agregar válidamente. | Bases, saldo por recepción, vínculos y totales. Si hay incoherencias, saldos afectados provisionales, no certificar. |

## 3. Inventarios comercial y técnico

Fuentes: 03_facturacion.xlsx y maestros. Prerrequisitos: P02-DQ-01 a 05 pertinentes, snapshots al corte.

| ID | Lógica y aceptación | Evidencia y acción |
|---|---|---|
| P02-INV-01 | Unión completa por proyecto_id, referencia_id, fecha_corte. Detectar faltantes de ambos lados. | Clave, lado ausente, cantidades; nunca emparejar referencia desconocida por similitud. |
| P02-INV-02 | Validar unidad y referencia en maestro; calcular delta técnico−comercial solo con unidad canónica idéntica. | Unidad, cantidades, delta, tolerancia. No convertir unidades sin tabla autorizada ni valorar existencias. |

## 4. Ventas, devengos y WIP

Fuentes: maestros, facturación y 04_operaciones.xlsx. Prerrequisitos: P02-DQ pertinentes, contrato/modalidad y vínculos válidos según diccionario.

| ID | Lógica y aceptación | Evidencia y acción |
|---|---|---|
| P02-VEN-01 | Devengo válido y proyecto/cliente coherentes; factura no anterior al devengo; varias parciales permitidas sin exceder la base. | Devengo, proyecto, cliente, facturas, fechas, bases; registrar incoherencias. |
| P02-VEN-02 | FIJO: un devengo por hito aceptado, en fecha de aceptación, por valor del hito; no reconocer hitos pendientes. | Hito, fecha, valor, estado, devengo. |
| P02-VEN-03 | RECURRENTE: servicio mensual completado al último día del mes por cuota_mensual. | Proyecto/mes, estado y cuota. |
| P02-VEN-04 | TM: horas CARGABLE del proyecto agregadas por mes × tarifa_hora, redondeadas a céntimos. | Proyecto/mes, horas, tarifa y base. |
| P02-WIP-01 | WIP por devengo = base devengada − base facturada; contrastar agregado por proyecto con wip.saldo_final al corte. | Devengo/proyecto, bases y saldo calculado/snapshot; marcar discrepancias. |
| P02-WIP-02 | Si falta vínculo válido, conservar base sin asignar por línea; no imputarla automáticamente ni declarar WIP completo. | Factura y base sin asignar, devengos/proyectos afectados provisionales. |
| P02-WIP-03 | Para factura sin vínculo válido, enumerar candidatos del mismo cliente, fecha de devengo no posterior a emisión y saldo disponible suficiente después de facturas válidamente vinculadas. | Candidatos y evidencia, sin confirmar correspondencia ambigua. Las pistas contables no sustituyen vínculo comercial demostrado. |
| P02-WIP-04 | Distinguir saldo calculado con vínculos disponibles de saldo validado; no sumar base sin asignar a este ni contar factura varias veces por varios candidatos. Devengos/proyectos afectados provisionales, no candidatos confirmados a facturar. | Saldo calculado/validado y base sin asignar separada. |
| P02-WIP-05 | Revisar saldo superior a 10.000 EUR por devengo (convención docente). Saldo cero no es pendiente facturable. | Saldo expuesto, umbral y exceso; candidato facturable no es orden de facturación. |

## 5. Cobros, pagos y vencimientos

Fuentes: facturas, aplicaciones y maestros pertinentes. Clave tipada tipo+factura_id+linea_id; aplicación por aplicacion_id. No contar movimiento_id como importe extra.

| ID | Lógica y aceptación | Evidencia y acción |
|---|---|---|
| P02-ARAP-01 | Filtrar aplicaciones desde 01/09 del año del corte hasta corte inclusive; excluir futuros. Para aplicación en ventana comprobar factura por clave tipada en toda la fuente. | Distinguir referencia realmente inexistente, factura fuera de ventana y fuente ausente. No registrar aplicaciones históricas válidas de otras ventanas como excepciones del período. Conteos incluidos/excluidos. |
| P02-ARAP-02 | Saldo bruto = total con IVA − aplicaciones al corte dentro de la ventana; no compensar AR/AP ni sobreaplicar; validar fechas. | Factura, aplicaciones válidas, saldo y fechas. Saldos docentes no representan cartera histórica completa. |
| P02-ARAP-03 | Días vencidos=max(0,corte−vencimiento); tramos no vencida, 1–30, 31–60, 61–90, >90. Saldo positivo >30 días: revisión prioritaria. | Días, tramo, saldo abierto; alerta de revisión no error por sí misma. |

Tabla de tramos de P02-ARAP-03 (días enteros):

| Días | Tramo |
|---:|---|
| 0 | No vencida |
| 1–30 | 1–30 |
| 31–60 | 31–60 |
| 61–90 | 61–90 |
| >90 | >90 |

## 6. Contraste contable focalizado

Fuentes: contabilidad y facturación. No rehacer P&L. Prerrequisitos: P02-DQ pertinentes y clave exacta.

| ID | Lógica y aceptación | Evidencia y acción |
|---|---|---|
| P02-CON-01 | VENTA/COMPRA origen_id=factura_id:linea_id; unión bidireccional desde inicio de ventana. | Clave, faltantes de ambos lados; nunca matching ambiguo. |
| P02-CON-02 | VENTA: debe 430 total, haber 4309 base y 477 IVA. | Cuenta, lado, importes esperados/observados y delta. |
| P02-CON-03 | COMPRA: debe 4009 base y 472 IVA, haber 400 total. | Cuenta, lado, importes esperados/observados y delta. |
| P02-CON-04 | Fecha contable debe coincidir con emisión. | Fechas; diferencia temporal sin justificación es excepción, no fraude. |

## 7. Dependencias y entrega

| Familia | Dependencias principales | Si faltan |
|---|---|---|
| Compras | Maestros, facturación con pedidos/recepciones | No evaluable en alcance afectado; no certificar GRNI incoherente |
| Inventario | Maestros, snapshots comercial y técnico | No evaluable comparación afectada |
| Venta/WIP | Maestros, facturación, operaciones | No evaluables controles dependientes; no declarar WIP completo |
| Cobros/pagos | Facturas, aplicaciones y claves pertinentes | No evaluable saldo/tramo afectado |
| Contraste | Contabilidad, facturación y clave | No evaluable conciliación afectada |

No bloquear controles independientes por una fuente irrelevante. Este mapa explica dependencias, no sustituye la validación por hoja.

Excel: Resumen, Entradas, Compras (pedido/recepción/factura y GRNI), Inventarios, WIP, Cobros_Pagos, Contraste, Excepciones, Trazabilidad o equivalentes.

Por excepción: clave, fuente/hoja, esperado, observado, delta con unidad, tipo, gravedad, raíz/derivado cuando demostrable, acción y responsable propuestos. En este ejemplo añadir ID de regla como metadato de trazabilidad. Separar registro principal de causas/alertas y evidencias vinculadas por identificador estable; agrupar efectos solo cuando relación demostrada, distinguir hipótesis y no forzar agrupación. Mostrar cantidad, tarifa, base, IVA, total y diferencias cuando proceda. No sumar deltas incompatibles ni efectos duplicados. Para alertas de umbral distinguir saldo expuesto, umbral y exceso; vencimientos con días y saldo abierto.

Separar error, pendiente válido, alerta y no evaluable; exponer cifras provisionales y motivo. Registrar controles realmente realizados por hoja, estados y método; incluir hashes de fuentes si disponibles y efectivamente calculados. Estado técnico pendiente de revisión humana. No cambiar origen ni enviar, aprobar, pagar o facturar.

## 8. Casos de prueba sintéticos propuestos (no ejecutados)

Casos pequeños para discusión; no sustituyen oráculo de los lotes P02. Las claves y datos son ilustrativos, no cifras de HST.

| Caso | ID | Entrada | Esperado |
|---|---|---|---|
| T01 | P02-COM-01/02/05 | Pedido 10×100; recepción 6×100; factura válida 4×100 | Parcial válido; GRNI 200 EUR sin IVA. |
| T02 | P02-COM-02 | Recepción 6, factura 7 | Error de cantidad; saldo afectado provisional. |
| T03 | P02-INV-01 | Referencia solo en técnico | Faltante comercial; no inventar par. |
| T04 | P02-INV-02 | Misma referencia, unidades distintas sin conversión | No comparar cantidades; incidencia de unidad. |
| T05 | P02-VEN-02 | Hito pendiente | No devengar por hito. |
| T06 | P02-VEN-04 | 8 h CARGABLE, 125 EUR/h | Base devengada 1.000 EUR. |
| T07 | P02-WIP-01/02/03 | Devengo 1.000, factura válida 600, factura sin vínculo 100 | Saldo calculado 400 provisional si afectado; base sin asignar 100 aparte; no imputar. |
| T08 | P02-WIP-05 | Saldo 10.000 / 10.000,01 | Primero sin alerta por ese umbral, segundo revisión. |
| T09 | P02-ARAP-02 | Bruto 121, aplicación válida 50, futuro 71 | Saldo 71; futuro excluido. |
| T10 | P02-ARAP-03 | Saldo positivo y 30 / 31 días | 1–30 sin prioridad por umbral; 31–60 con revisión prioritaria. |
| T11 | P02-ARAP-01 | Aplicación en ventana a factura histórica existente | Distinguir fuera de ventana de huérfano real; no falso error histórico. |
| T12 | P02-CON-02 | Venta base 100 IVA 21 total 121 | Debe 430=121, haber 4309=100, haber 477=21. |
| T13 | P02-CON-03 | Compra base 100 IVA 21 total 121 | Debe 4009=100, debe 472=21, haber 400=121. |
| T14 | P02-DQ-02 | Clave repetida | Aislar, no multiplicar ni borrar silenciosamente. |
| T15 | P02-DQ-03 | Falta 04_operaciones.xlsx | Controles dependientes no evaluables, independientes continúan; sin memoria previa. |
| T16 | P02-CON-04 | Fecha contable distinta de emisión sin justificación | Excepción, no conclusión de fraude. |

## 9. Historial

v1.0: reorganización de P02 v1.1 en tablas identificadas, dependencias y casos propuestos. No se pretende introducir criterios financieros nuevos. Pendiente de contraste semántico por responsable y regresión con lotes originales. Usar P02-reglas.md original en el laboratorio.
