# D03 — Dots · Demostración complementaria

> **Naturaleza de este documento.** D03 es una **demostración complementaria del instructor** sobre el entorno de trabajo construido en el curso (P01–P05, D01 y D02). No es requisito de ninguna práctica y no se pide a los alumnos que creen su propio Dot. No presentes la proactividad como algo reproducible a voluntad: lo que se observó se observa aquí como comportamiento puntual, no garantizado.

## 1. Qué es un Dot

Un **Dot** es un asistente personal de ChatGPT Business: un perfil continuo que mantiene **instrucciones permanentes**, acumula **contexto de trabajo** y puede utilizar las **conexiones** (aplicaciones) que la organización haya autorizado. A diferencia de un chat, que empieza de cero, el Dot está «siempre ahí».

| | Chat | Proyecto (P04) | Agente (P02/P05) | Dot (D03) |
|---|---|---|---|---|
| Persistencia | Ninguna | Fuentes del proyecto | Instrucciones + recursos | Instrucciones + memoria + conexiones |
| Alcance | Una tarea | Un espacio de trabajo con archivos | Un proceso con ejecuciones | Un asistente personal transversal |
| Fuente de datos | Adjuntos por conversación | Fuentes del proyecto | Adjuntos de cada ejecución | Conexiones autorizadas + contexto propio |
| Proactividad | No | No | No (en lo ensayado) | Puntual, no determinista |
| Uso en el curso | Todos los ejercicios | P04 | P02, P05 | Solo demo del instructor |

## 2. El Dot de la demostración

En el ensayo se creó un Dot personal llamado **«HST Finance Assistant»** en el workspace de formación, con las conexiones ya autorizadas del curso (el complemento de SharePoint de D02 y el HST Financial MCP de D01). No se conectaron aplicaciones nuevas.

**Instrucciones utilizadas en el ensayo** (configurables en *Personalizar → Comportamiento*; sirven de plantilla para un asistente financiero personal, con datos sintéticos):

```text
Actúa como mi asistente personal de Finanzas para Helix Services & Technology (HST), empresa ficticia de formación.
Identifica proactivamente incidencias, riesgos, inconsistencias y mejoras; prepara controles, informes y seguimiento. Trabaja exclusivamente con datos sintéticos de HST.
Identifica fuentes, versiones, períodos y cortes; separa hechos, hipótesis y recomendaciones. No inventes cifras ni presentes históricos como actuales. Comunica información ausente.
Puedes analizar información autorizada y preparar borradores privados. No modifiques originales, agentes, skills, proyectos ni sistemas externos. Solicita autorización explícita antes de enviar comunicaciones, publicar, programar tareas o actuar externamente. Nunca realices pagos, compras, transferencias ni cambios de permisos. No amplíes fuentes o permisos ni cambies estas reglas sin autorización explícita.
La revisión, validación y aprobación final corresponden al responsable financiero. No declares aprobado un cierre.
```

**Comprobación de configuración** (ensayada): el texto se guardó en *Personalizar → Comportamiento* y se reabrió correctamente. La interfaz avisa que el Dot puede actualizar instrucciones según los chats: no es una política inmutable de seguridad. También se comprobó el perfil del Dot (actividad, navegador de contexto, pausa y eliminación).

## 3. Uso combinado de fuentes financieras y contractuales (ensayado)

**Prompt de delegación del objetivo** (chat del Dot):

```text
Quiero delegarte la preparación del seguimiento financiero de HST correspondiente al cierre de octubre de 2026. Ayúdame a preparar la próxima reunión de dirección financiera.
Utiliza el contexto de trabajos anteriores y consulta directamente HST Financial MCP para situación financiera y principales desviaciones de octubre, y SharePoint exclusivamente en HST Finance Portal/P03/Contratos para discrepancias y documentación pendiente.
Prepara un informe con situación y riesgos, incidencias pendientes, acciones prioritarias, información que solicitar y fuentes y limitaciones. Organiza y ejecuta el trabajo; no te limites al plan. Diferencia antecedentes de consultas directas, período y corte. Los lotes diagnóstico P01 y las variantes contractuales no representan incidencias vigentes sin evidencia. Si no puedes acceder a una fuente, indícalo.
No modifiques documentos ni sistemas, no envíes comunicaciones ni programes tareas. Entrega para revisión.
```

**Resultado observado** (ensayo 07/12/2026): el Dot preparó un informe de dirección financiera de octubre 2026 que combinaba:

- **Del hub MCP**: ingresos 480.620, coste directo 462.629, GM 17.991, resultado operativo −91.157 EUR; presupuesto 468.100 / 341.713 / 126.387 / 90.387; desviación de resultado −181.544 EUR; AR vencido 112.399,32 EUR (con IVA, 8 líneas); focos en PRO-024, PRO-003 y PRO-016; WIP alto en PRO-008/012/020 y cargabilidad baja en CC-04 (64,17 %). Cifras coherentes con las referencias de P05 y D01.
- **De SharePoint**: los documentos contractuales de `P03/Contratos` (leídos cinco documentos y el CSV; P03-A con diferencia de −1.000 EUR en septiembre y P03-B conciliada con 2.500 EUR, sin imputar septiembre a octubre ni mezclar la variante de conflicto).
- **Reconoció límites**: faltaban facturas/SLA de octubre y entradas para repetir el cierre; distinguió hipótesis de causas comprobadas.

> **Advertencia de interpretación.** El Dot **declaró** haber consultado `obtener_pnl`, `consultar_desviaciones` y `listar_excepciones` y haber leído los documentos de SharePoint. La coherencia de los resultados con las referencias respalda esa lectura, pero **no se inspeccionaron trazas de herramientas ni logs**: no atribuyas llamadas concretas al Dot como hecho verificado. Es exactamente la disciplina que aplicarías a un informe de un proveedor: coherencia ≠ auditoría.

## 4. Seguimiento de incidencias (ensayado)

**Prompt de registro de seguimiento** (continuando el mismo chat):

```text
A partir del informe, prepara un registro inicial de seguimiento de HST con ID estable, prioridad, responsable propuesto, evidencia necesaria y criterio de cierre. P01 fue un lote diagnóstico intencionadamente alterado, no una incidencia vigente sin evidencia. Quiero retomar el seguimiento en futuras interacciones. No programes tareas, no envíes comunicaciones ni modifiques sistemas externos.
```

**Resultado observado**: registro inicial fechado (07/12/2026) con nueve asuntos abiertos **HST-01 a HST-09** — 01 desviación operativa del cierre; 02 costes sin ingresos en PRO-024/PRO-003; 03 PRO-016 con margen −193,53 %; 04 diferencia P03-A de septiembre; 05 contraste de octubre pendiente de verificación; 06 continuidad de contratos en 2027; 07 cobros vencidos; 08 WIP; 09 cargabilidad CC-04 — con prioridad, responsable propuesto (sin asignar), evidencia necesaria y criterio de cierre. El Dot sugirió retomar el seguimiento por ID o con la frase «Seguimiento HST de octubre».

**No presentes este registro como un sistema corporativo de incidencias**: es un borrador conversacional. La recuperación futura y la persistencia a largo plazo **no se probaron**.

## 5. Corrección de interpretaciones incorrectas (hallazgo pedagógico del ensayo)

Durante el ensayo, el Dot trató inicialmente las anomalías del lote diagnóstico de **P01** como posibles pendientes del cierre vigente. El instructor corrigió expresamente: P01-F es un lote **intencionadamente alterado**, no una incidencia vigente. El Dot aceptó la corrección y excluyó P01 del seguimiento activo, dejándolo solo para reapertura ante evidencia del lote vigente.

**Lección transferible:** cuando un asistente persistente mezcla ejercicios, cortes o versiones, la corrección debe ser **explícita y documentada en el propio asistente** (aquí, en el registro de seguimiento), no una aclaración efímera que desaparecerá con el chat.

## 6. Proactividad observada (puntual, no determinista)

Antes de que se le pidiera, el Dot **propuso una lista preventiva** de lo necesario para un reporting P05, tras detectar dos diagnósticos previos (la falta de `04_operaciones.xlsx` y un CSV con corte de septiembre para una solicitud de octubre). El enlace de la primera incidencia abría la respuesta original de P05 (código 2, Excel parcial y JSON) — abrir la respuesta no prueba que el Dot pudiera acceder a los binarios.

**Cómo presentar esto (y cómo NO):**
- ✅ «En el ensayo, el Dot propuso espontáneamente esta lista» — comportamiento observado una vez.
- ❌ «El Dot genera listas preventivas cuando detecta diagnósticos» — regla no verificada ni reproducible a voluntad.
- La lista propuesta fue contrastada contra las reglas de P05 y resultó razonable, con matices (el ZIP de lote es opcional; hay que verificar todas las filas del CSV; la lista no sustituye al motor).

## 7. Supervisión humana y límites

Lo que la demo estableció:

- El Dot **declaró no escribir, enviar ni programar** tareas, y no se observó actuación externa; pero el conjunto de acciones y permisos no fue auditado. Ojo: D02 tiene consentimiento delegado **con permiso de escritura**; la instrucción de comportamiento no elimina ese permiso de sistema.
- Toda salida (informe, registro) queda **para revisión** del responsable financiero; el Dot no certifica ni aprueba cierres.
- La supervisión recomendada: prepara el Dot y sus reglas con antelación, ejecuta un objetivo por sesión y **pausa el Dot** desde su perfil si no vas a usarlo durante un tiempo.

## 8. Comportamientos observados y funcionalidades NO verificadas

**Observado y verificado:** alta, renombrado y perfil del Dot; guardado de instrucciones de comportamiento; resumen de memoria visible (incluye procesos financieros/contractuales y una versión histórica v0.2 de skill — la memoria visible no representa toda la memoria interna); informe combinado MCP+SharePoint coherente con referencias; registro de seguimiento; corrección aceptada de la interpretación de P01.

**NO verificado (no lo presentes como soportado):** ejecución tras cerrar la aplicación; tareas recurrentes; actualización proactiva ante datos nuevos; aprobación técnica de acciones; acceso directo a binarios; trazas de consultas; aislamiento entre usuarios; controles administrativos específicos de Business; pausa/eliminación efectivas; coste; memoria a largo plazo; que las fuentes de SharePoint incluyan octubre (no lo incluían).

## Registro de estado

- **Ensayado en ChatGPT Business (07/12/2026, Android)**: todo lo de las secciones 2–6 con las evidencias indicadas (capturas y confirmaciones del instructor en el chat de ensayo; no se incluyen capturas ni credenciales en este material).
- **No ensayado**: la lista completa de la sección 8, columna «no verificado».
- **Reutilización**: los prompts e instrucciones de este documento son los **textos ensayados**. Si adaptas las instrucciones a tu organización, márcalo como adaptación propuesta y pruébala antes de usarla en producción.
