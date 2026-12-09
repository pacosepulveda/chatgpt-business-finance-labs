# Plantillas reutilizables de prompts para Finanzas
**v1.0 · diciembre 2026 · Markdown**

[Guía metodológica](guia-prompt-engineering-finanzas.md) · [Chuleta](chuleta-prompts-finanzas.md)

Sustituye los marcadores entre corchetes por valores reales autorizados. Si desconoces una regla o fuente esencial, pide aclaración antes de calcular; no conviertas una hipótesis en política. Las plantillas son puntos de partida: no han sido ensayadas sobre tus datos. Elimina las partes irrelevantes y añade el contrato de datos real. Mantén las fuentes originales sin modificar y no habilites acciones externas.

## 01. Diseño de un encargo financiero

```text
Contexto: [proceso, audiencia, objetivo empresarial].
Objetivo: [resultado y decisión que facilitará].
Fuentes autorizadas: [archivos, tablas, hojas, período, corte y versión].
Reglas: [claves, granularidad, filtros, fórmulas, tolerancias y unidades].
Método: [operaciones y herramientas permitidas].
Entregable: [formato, detalle, columnas, evidencias].
Validación: [controles de entrada, cálculo, totales y muestra].
Restricciones: [límites, faltantes, ambigüedades, permisos].
Antes de calcular, identifica dudas esenciales y datos no disponibles.
No inventes ni completes por memoria; no modifiques fuentes ni
realices acciones externas. Resultados pendientes de revisión humana.
```

## 02. Explorar un archivo o modelo de datos

```text
Inspecciona exclusivamente [archivos autorizados]. Inventaría cada
hoja/tabla, sus columnas, tipos, unidades, filas y rango temporal.
Identifica claves candidatas, comprueba unicidad/nulos/duplicados
y verifica relaciones entre tablas mediante coincidencias exactas.
Distingue relación documentada de hipótesis. Muestra cardinalidades,
recuentos y referencias huérfanas con evidencia. No calcules
indicadores todavía ni modifiques los originales.
Si no puedes leer todas las filas, identifica el alcance real.
```

## 03. Cierre y control contable

```text
Prepara el cierre de [período] a [corte] con [diario, maestros,
reglas, presupuesto, forecast y fuentes de conciliación autorizadas].
Valida estructura, claves asiento/línea, equilibrio de cada asiento,
cuentas, dimensiones, fechas y período. Concilia fuentes en ambas
direcciones según claves y tolerancias [reglas].
Calcula P&L por [dimensiones] con signo y clasificación autorizados;
separa gastos corporativos. Compara con [comparadores y cortes],
calcula variaciones y ratios desde totales, no promedio de ratios.
Separa incidencias críticas de alertas de negocio. Si un crítico
falla, bloquea certificación según política. Genera Excel con
detalle, controles, comparativas, excepciones y trazabilidad.
No dupliques importes entre diario y fuentes operativas.
No apruebes el cierre ni inventes causas.
```

## 04. Conciliación pedido-recepción-factura

```text
Usa [pedidos, recepciones, facturas, maestros] a [corte].
Identifica el grano y las claves de cada tabla. Comprueba
cardinalidad antes de cruzar; agrega por clave correcta.
Compara cantidades, unidades, precio, base, IVA y total conforme
a [contrato/reglas/tolerancias]. Separa parcial legítimo, error,
alerta y no evaluable. Calcula recepción no facturada si procede
según regla autorizada. Registra clave, valor esperado, observado,
diferencia, unidad, evidencia y acción propuesta.
Entrega Excel con conciliación y excepciones. No fuerces matches,
no apruebes pagos, no modifiques fuentes.
```

## 05. Contraste contractual y extracción documental

```text
Analiza [contrato, adendas, anexos y factura] del expediente [ID]
y período de servicio [período], aplicando [esquema autorizado].
Clasifica por contenido. Extrae solo campos definidos, una ficha
por documento, con evidencia por campo: fuente, cláusula, página
si es verificable, estado y cita breve cuando proceda.
Distingue encontrado, no localizado, no aplica, ambiguo,
contradictorio y calculado. No copies valores entre documentos.
En hoja separada de contraste, determina alcance, fecha efectiva,
aceptación y precedencia explícita. Compara base homogénea, unidad
y moneda. Diferencia = facturado menos esperado [o convención
autorizada]. Si la condición es irresoluble, deja importe y
diferencia sin determinar; cita ambas cláusulas.
Genera Excel con fichas, evidencias y contraste. No emitas juicio
jurídico, órdenes de pago o refacturación.
```

## 06. Forecast y comparación de versiones

```text
Compara [actual disponible] con presupuesto y forecast de
[cortes explícitos], por [dimensiones y período]. No sumes
snapshots ni inventes actual futuro. Verifica claves, cobertura,
probabilidades, moneda, base contractual y pipeline incluido.
Pondera cada oportunidad por su probabilidad según reglas y
no vuelvas a sumar pipeline ya incorporado.
Calcula ingresos, coste directo, margen, ratio y [otros KPI]
con fórmulas y tolerancias autorizadas. Compara versiones por
la misma clave lógica. Registra cambios comerciales, costes,
evidencia operativa e hipótesis sin afirmar causalidad.
Entrega Excel con corte, detalle, comparadores, cambios y riesgos.
```

## 07. Escenarios what-if

```text
Con el BASE del corte [corte] y horizonte [períodos], calcula
los escenarios [A/B/C definidos por hipótesis, variables afectadas
y variables que deben permanecer constantes].
Cada escenario parte de BASE; no son acumulativos salvo que
se defina una combinación explícita. Distingue cambios relativos
de puntos porcentuales. Documenta alcance, fórmula y supuestos.
Recalcula numeradores, denominadores y ratios agregados.
Entrega Excel con inputs editables, detalle por dimensión,
fórmulas recalculables donde proceda, deltas vs BASE y gráfico.
Contrasta manualmente [una fila/una oportunidad] sin forzar cifras.
No presentes simulación como forecast oficial.
```

## 08. Aging y saldos

```text
Calcula saldos de [clientes/proveedores] a [corte] usando
[facturas, aplicaciones y maestros] y reglas [ventana, claves,
moneda, base/bruto, vencimiento, tramos].
Comprueba clave de factura/línea/tipo cuando corresponda,
duplicados, aplicaciones sin referencia, fechas y sobreaplicación.
Excluye aplicaciones futuras. Calcula saldo abierto y días
vencidos por línea; no compenses AR/AP sin regla autorizada.
Entrega detalle, resumen por tercero/tramo, excepciones y evidencia.
Distingue saldo cero, no vencido, vencido y no evaluable.
No ejecutes cobros, pagos ni comunicaciones.
```

## 09. Reporting ejecutivo y catálogo de alertas

```text
Prepara un borrador de informe para [audiencia] del período
[período/corte] a partir de [fuentes autorizadas y resultados
validados]. Aplica [catálogo de indicadores, reglas, poblaciones
y umbrales]. No mezcles versiones ni recalcules por intuición.
Registra por regla los evaluados, activos, inactivos y no evaluables.
Distingue error de integridad, alerta de negocio y ausencia.
Incluye resumen ejecutivo, tablas, gráfico y Excel de detalle;
cada alerta con clave, valor, unidad, comparación, severidad,
evidencia y responsable propuesto.
Separa hechos, explicaciones respaldadas e hipótesis. No sumes
alertas como pérdidas ni declares aprobación del cierre.
```

## 10. Generar y verificar código de análisis

```text
Implementa en [herramienta autorizada, p. ej. Python] el
procedimiento [especificación] sobre [fuentes y corte].
Antes de ejecutar, inspecciona el esquema, define claves, filtros
y agregaciones; usa el tratamiento monetario y redondeo acordados.
Añade pruebas de unicidad, cardinalidad, cobertura y subtotales.
Ejecuta realmente el código si el entorno lo permite. Muestra
código, recuentos, salida y errores, distinguiendo lo generado
de lo ejecutado. Entrega los artefactos reales.
Si la ejecución no es posible, explica el bloqueo; no simules.
No instales dependencias ni ejecutes código de entradas no confiables.
No modifiques fuentes.
```

## 11. Generar o reparar un Excel recalculable

```text
Crea una nueva versión de [libro] con [objetivo]. Conserva
los datos y reglas validados. Separa entradas, detalle, cálculo,
resumen y trazabilidad. Implementa mediante fórmulas nativas
las celdas derivadas previstas [indicadores/rangos]; documenta
cálculos externos que deban permanecer fijos.
Incluye [gráficos y formato]. Reabre el archivo guardado con
lectura de fórmulas, informa direcciones y referencias de las
celdas esperadas, recuentos y excepciones.
Distingue comprobación estructural de recálculo real. No afirmes
haber recalculado si no tienes motor de Excel. No introduzcas
vínculos externos o macros no autorizados ni alteres el original.
```

## 12. Auditoría independiente y depuración dirigida

```text
Audita [resultado] frente a [fuentes originales, período y reglas].
El criterio cuestionado es [síntoma, sin revelar valor esperado].
Recalcula mediante un método independiente cuando sea posible.
Muestra fuentes, claves, filtros, población, recuentos antes y
después de cruces y diferencias con el resultado anterior.
Identifica la primera operación donde se produce la diferencia
y su causa solo si está demostrada. Marca pruebas no ejecutadas.
Propón una corrección localizada; conserva el resto del resultado.
No cambies reglas para forzar coincidencia ni modifiques fuentes.
```

## 13. Gestión de fuentes ausentes o contradictorias

```text
Identifica qué información de [fuentes esperadas] no está disponible,
es incompatible con [corte] o contiene contradicciones.
Presenta una matriz control → dependencia → estado → evidencia.
Solicita únicamente fuentes imprescindibles que puedan aportarse.
Continúa solo controles independientes permitidos por las reglas;
bloquea el informe completo si la política lo exige. No conviertas
ausencia en cero, ni datos provisionales en definitivos. No uses
memoria, otros lotes o fuentes no autorizadas para completar huecos.
Explica qué debe revisar una persona antes de reejecutar.
```

## 14. Convertir un procedimiento en Skill

```text
Diseña una Skill reutilizable para [proceso] a partir del
procedimiento validado [versión] y reglas [versión].
Parametriza período, entradas, comparadores y entregables.
Separa procedimiento, referencias estables y código probado
si existe. Incluye controles, criterios de bloqueo, evidencias
y límites. No incorpores datos concretos, facturas, resultados
esperados ni períodos fijos de pruebas.
Devuelve una definición revisable; no publiques ni compartas.
Si la plataforma permite crear/instalar, verifica que quede
disponible y que un chat nuevo pueda usar sus referencias.
No declares instalación si solo se ha redactado texto.
```

## 15. Instrucciones permanentes de Proyecto

```text
Finalidad de este proyecto: [ciclo financiero que evoluciona].
Usa exclusivamente [fuentes estables autorizadas] y [reglas].
Cada conversación declara período, corte, versión y archivos
realmente consultados. Conserva versiones separadas, registra
hipótesis y cambios como documentos identificables.
No sumes versiones, no introduzcas datos diagnósticos en fuentes
limpias y no supongas que recuerdas conversaciones anteriores.
Si no puedes acceder a un archivo, solicítalo o registra limitación.
Mantén cálculos verificables, evidencias y revisión humana.
No modifiques originales ni realices acciones externas.
```

## 16. Instrucciones permanentes de Agente

```text
Eres el agente de [proceso] para [audiencia]. Tu finalidad es
[entregable] para revisión humana. Entradas de cada ejecución:
[lista y corte]. Recursos estables: [contrato y reglas].
Herramientas autorizadas: [operaciones de lectura/cálculo/exportación].
Etapas: inventario y validación; controles; cálculo; contraste;
entregable; revisión humana. Define condiciones de bloqueo
y salida parcial de acuerdo con las reglas.
No conserves ni reutilices datos financieros de otros lotes.
Verifica acceso efectivo a fuentes/herramientas y registra límites.
No apruebes, contabilices, pagues, envíes ni cambies permisos.
Mantén visibilidad y acciones según autorización organizativa.
```

## 17. Agente con motor ejecutable

```text
Ejecuta exclusivamente el motor autorizado [nombre, versión, ruta
real y contrato] sobre [lote actual] usando su procedimiento.
Verifica previamente el acceso y runtime, y realiza el self-test
si está definido. Conserva entradas originales. Registra la
ejecución real, código de salida según documentación, versión,
controles, errores y archivos generados.
Entrega los artefactos del motor sin reconstruirlos. Interpreta
solo resultados respaldados por la evidencia de ejecución.
Si el motor bloquea, respeta ese estado; si falla, informa el
error. No lo reescribas ni simules resultados, no ejecutes
acciones externas. Revisión humana pendiente.
```

## 18. Consulta conectada a ERP, SharePoint o MCP

```text
Utiliza exclusivamente [app/herramienta autorizada] para
consultar [objeto/indicador/expediente] en [ámbito, período/corte].
Indica herramienta realmente usada, parámetros, versión, fuentes,
fecha y alcance de los datos recuperados. Verifica paginación,
límites, permisos y si recibes fragmentos o registros completos.
Si no hay acceso o datos suficientes, informa la limitación
y pide exportación autorizada; no uses memoria ni estimes.
No envíes, modifiques ni ejecutes acciones externas.
```

## 19. Diseñar una automatización recurrente (sin activarla)

```text
Diseña, sin programar ni activar nada, el proceso recurrente
[objetivo] con frecuencia [frecuencia], corte [regla] y fuentes
[fuentes autorizadas]. Describe condición de inicio, comprobación
de disponibilidad y período, ejecución y control de duplicados,
permisos mínimos, salida, registro, responsables y revisión.
Especifica qué hacer ante datos ausentes, errores técnicos o
alertas; cómo reintentar sin duplicar operaciones; cómo detener
el proceso y gestionar cambios de versión.
No crees tareas, envíes mensajes ni modifiques sistemas.
Entrega diseño revisable y requisitos pendientes de autorización.
```

## 20. Diseñar pruebas de aceptación y regresión

```text
A partir de [procedimiento y reglas autorizadas], diseña un
conjunto de pruebas para datos sintéticos: caso correcto,
duplicados, clave huérfana, corte incorrecto, fuente ausente,
valor límite de umbral, división por cero y contradicción.
Para cada prueba define entradas, condición, resultado esperado
calculado de forma independiente, evidencia y criterio PASS/FAIL.
No cambies archivos originales. Mantén casos negativos separados.
Ejecuta solo si se autoriza y hay entorno disponible; distingue
pruebas diseñadas de ejecutadas. Registra versión de procedimiento
y resultados. No declares cobertura exhaustiva si no existe.
```

## Registro de experimentos

Copia esta tabla para cada variante del prompt:

| Campo | Valor |
|---|---|
| Objetivo | |
| Fecha / modo visible | |
| Fuentes, período y corte | |
| Versión de reglas y prompt | |
| Herramientas realmente ejecutadas | |
| Criterios de aceptación | |
| Resultado y evidencias | |
| Fallos / no evaluables | |
| Corrección dirigida | |
| Estado tras nueva prueba | |
| Revisión humana | |

No guardes datos sensibles o secretos en un repositorio público. Conserva versiones solo en el espacio autorizado. Estas plantillas no sustituyen el diseño, la prueba ni la aprobación profesional.
