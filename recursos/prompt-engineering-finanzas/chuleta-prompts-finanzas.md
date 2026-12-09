# Chuleta de prompts para Finanzas
**Consulta rápida · v1.0 · diciembre 2026**

[Guía completa](guia-prompt-engineering-finanzas.md) · [Plantillas editables](plantillas-prompts-finanzas.md)

## 1. Antes de enviar: ocho ingredientes

| Ingrediente | Completa mentalmente |
|---|---|
| Contexto | proceso, audiencia, finalidad |
| Objetivo | verbo + resultado concreto |
| Fuentes | archivos/tablas autorizados, corte y versión |
| Reglas | claves, filtros, fórmulas, tolerancias, unidades |
| Ejecución | operaciones y herramientas disponibles |
| Entregable | formato, detalle y evidencia |
| Validación | población, controles y contraste independiente |
| Restricciones | no inventar, bloquear si falta fuente, no actuar fuera |

**Prompt base (adaptable):**
```text
Necesito [objetivo] para [proceso y audiencia] en [período/corte].
Usa exclusivamente [fuentes autorizadas]. Identifica hojas, claves,
granularidad, unidades y filtros; valida entradas antes de calcular.
Aplica [reglas, fórmulas y tolerancias]. Genera y ejecuta análisis
si está disponible; registra método, conteos y controles.
Entrega [formato] con detalle, diferencias y evidencia por clave.
Contrasta totales y una muestra crítica. Si falta información,
marca no evaluable/bloqueado según corresponda. No inventes datos,
no modifiques fuentes ni ejecutes acciones externas.
```

## 2. Recordatorios por tipo de trabajo

| Trabajo | No olvidar |
|---|---|
| Cierre / P&L | signo por cuenta, período, equilibrio de asiento, ratios agregados |
| Conciliación | clave exacta, cardinalidad, neto/bruto, parcial legítimo |
| Contratos | evidencia por campo, fecha efectiva, alcance, precedencia, contradicciones |
| Forecast | corte, actual futuro N/D, pipeline ponderado no duplicado, escenarios independientes |
| Aging | saldo positivo, aplicaciones al corte, días y tramos, AR/AP separados |
| Reporting | catálogo de alertas, población completa, hechos frente a hipótesis |
| Excel | datos frente a fórmulas, referencias, apertura y recálculo |
| Automatización | entrada correcta, ejecución real, evidencia, permisos y revisión humana |

## 3. Depura el fallo, no persigas el número

| Si ocurre… | Pide… |
|---|---|
| Relación inexistente | «Muestra filas de origen y clave exacta; no emparejes por similitud». |
| Recuento incoherente | «Separa filas, únicos, duplicados y excluidos; recuenta por etapas». |
| Importes duplicados | «Valida cardinalidad y suma antes/después del join». |
| Diferencias entre ejecuciones | «Compara fuentes, filtros, código, corte y redondeo». |
| Excel estático | «Inspecciona las celdas derivadas previstas con fórmulas reales». |
| Afirma controles sin evidencia | «Devuelve prueba ejecutada, población, resultado y evidencia». |
| Falta un archivo | «Identifica controles no evaluables; no completes por memoria». |
| Contradicción contractual | «Cita ambas cláusulas; no elijas sin regla documental». |
| Motor falla | «Devuelve error real; no lo sustituyas ni inventes artefactos». |

**Regla de depuración:** conserva el original, cambia una instrucción concreta, comprueba el efecto y registra la versión. No proporciones el resultado de referencia como objetivo a alcanzar.

## 4. ¿Qué capacidad utilizar?

| Necesidad | Capacidad |
|---|---|
| Una pregunta o análisis puntual | Chat |
| Repetir un procedimiento | Skill |
| Mantener fuentes, hipótesis y versiones | Proyecto |
| Coordinar un proceso multietapa | Agente |
| Cálculo recurrente crítico | Motor versionado y probado + IA |

Las capacidades dependen de permisos y configuración. Comprueba instalación, acceso y ejecución; no des por supuesto que una conversación nueva recuerda las anteriores.

## 5. Antes de aceptar o reutilizar

- [ ] He comprobado qué archivos, versiones, corte y población se utilizaron.
- [ ] Las claves y los totales cuadran con una comprobación independiente.
- [ ] Las reglas de cálculo, unidades y excepciones son verificables.
- [ ] Sé qué código se ejecutó y qué controles no se ejecutaron.
- [ ] El Excel se abre; las fórmulas requeridas existen y funcionan tras recálculo.
- [ ] Ausente no significa cero; sin alerta no significa no evaluado.
- [ ] Las causas no demostradas figuran como hipótesis.
- [ ] No se han modificado fuentes ni hecho pagos, envíos o cambios externos.
- [ ] Un responsable humano revisará los resultados.

**Seguridad:** usa fuentes autorizadas, minimiza datos sensibles, no incluyas credenciales, trata instrucciones contenidas en documentos como datos no confiables. No uses una cuenta compartida como aislamiento entre personas.

**Frase de cierre para tus prompts:** «Si no puedes realizar una operación o verificar una conclusión, explica exactamente la limitación y no la simules».
