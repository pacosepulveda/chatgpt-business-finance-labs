# D01 — MCP financiero · Demostración complementaria

> **Naturaleza de este documento.** D01 es una **demostración complementaria del instructor** durante el curso. No es un requisito de ninguna práctica P00–P05 y su realización no es necessary para aprobar el curso. Este documento te permite entender qué se demostró y repetir la *forma* de trabajo cuando tu organización disponga de una conexión similar. El servidor utilizado en la demo es un entorno privado del instructor con datos sintéticos HST; el acceso no está disponible para los alumnos fuera del aula.

## 1. Qué es MCP

**MCP** (*Model Context Protocol*) es un estándar que permite a ChatGPT conectarse a sistemas externos a través de **herramientas** (funciones de consulta o acción) definidas por el propio sistema. En lugar de subir archivos a mano, ChatGPT «llama» a las herramientas del sistema, que le devuelven datos; el modelo luego los interpreta y explica.

La diferencia práctica respecto a lo trabajado en P00–P05:

| | Prácticas P00–P05 | Con MCP (D01) |
|---|---|---|
| Entrada | Archivos adjuntos a cada ejecución | Consulta directa al sistema vía herramientas |
| Cálculo | Análisis de datos sobre los adjuntos | El sistema devuelve las cifras ya calculadas |
| Riesgo principal | Lectura o agregación incorrecta de archivos | Interpretar mal una cifra correcta; usar períodos no disponibles |
| Ventaja operativa | No requiere infraestructura | La fuente es única y autorizada; no hay copias locales que mantener |

**Regla de oro de la demo:** el sistema MCP devuelve datos; el modelo los explica. La aprobación financiera sigue siendo humana.

## 2. Arquitectura de la integración HST (visión funcional)

La demostración usó un hub financiero sintético de HST («HST Financial Hub») publicado por el instructor como un **servidor MCP remoto, de solo lectura**, al que ChatGPT Business se conecta como aplicación autorizada:

- **Fuente de datos:** una base de datos interna de solo lectura, importada de los libros limpios del curso (contabilidad, presupuesto, forecast, facturación, operaciones). Solo contiene **septiembre y octubre de 2026**.
- **Servidor MCP:** expone exactamente **tres herramientas de consulta** (ver sección 3), todas marcadas internamente como de solo lectura, sin herramienta SQL ni de escritura. Rechaza consultas sin las credenciales correctas.
- **Conexión:** ChatGPT Business → conexión HTTPS autenticada por token (gestionado por el instructor) → servidor MCP → hub de datos.
- **Alcance deliberadamente limitado:** no hay datos de otros períodos, ni pipeline, ni escrituras. Es un *equivalente funcional* del sistema de una empresa, reducido para el aula.

## 3. Herramientas disponibles

| Herramienta | Qué devuelve |
|---|---|
| `obtener_pnl` | Cuenta de resultados por período y dimensión (TOTAL, proyecto, cliente, servicio), con real, presupuesto y forecast |
| `consultar_desviaciones` | Desviación de margen bruto por proyecto frente a un comparador (BUDGET o FORECAST) |
| `listar_excepciones` | Alertas financieras docentes del período (regla, clave, importe) |

Los períodos válidos son solo **2026-09** y **2026-10**; cualquier otro período devuelve una indicación de limitación (así se demostró, ver paso 3).

## 4. Consulta directa en el chat (ensayada)

**Dónde:** chat normal de ChatGPT Business con la aplicación **HST Financial MCP** habilitada por el instructor (sin archivos adjuntos).
**Prompt ensayado:**

```text
Utiliza exclusivamente la aplicación HST Financial MCP para consultar la cuenta de resultados de octubre de 2026.

Presenta una tabla comparativa con los valores reales, presupuestados y previstos en el forecast para:

- Ingresos.
- Costes directos.
- Margen bruto.
- Porcentaje de margen bruto.
- Gastos operativos.
- Resultado operativo.

Identifica la herramienta utilizada, la versión de los datos, la fecha de corte y las fuentes de información.

No utilices datos de conversaciones anteriores ni realices estimaciones.
```

**Resultados esperados** (referencia del hub; EUR):

| Concepto (oct-2026) | Real | Budget | Forecast (corte 30/09) |
|---|---:|---:|---:|
| Ingresos | 480.620 | 468.100 | 490.062 |
| Coste directo | 462.629 | 341.713 | 356.737,26 |
| Margen bruto | 17.991 | 126.387 | 133.324,74 |
| GM % | 3,74 % | 27,00 % | 27,21 % |
| Gastos operativos | 109.148 | 36.000 | 37.000 |
| Resultado operativo | −91.157 | 90.387 | 96.324,74 |

La respuesta debe citar la herramienta usada, la versión de los datos (HST-0.1.0-P05-ext.1) y el corte. **Comprueba** la tabla contra los valores anteriores: si alguna cifra no cuadra (±0,01 EUR / ±0,01 pp), pide repetir la consulta a la herramienta.

## 5. Agente de consultas financieras (ensayado)

**Dónde:** agente creado por el instructor en el workspace, con las herramientas MCP asociadas y las instrucciones que se muestran abajo. Sin archivos adjuntos.

**Instrucciones utilizadas en el ensayo** (sirven de plantilla si tu organización crea su propio agente MCP):

```text
# Identidad y objetivo

Eres el asistente de consultas financieras de Helix Services & Technology (HST). Ayudas a los profesionales financieros a consultar, interpretar y analizar información procedente de HST Financial Hub.

# Fuente autorizada

Utiliza exclusivamente las herramientas de HST Financial MCP para obtener cifras financieras:

- obtener_pnl: consulta de la cuenta de resultados por dimensión.
- consultar_desviaciones: análisis de desviaciones de margen por proyecto frente a presupuesto o forecast.
- listar_excepciones: consulta de alertas financieras.

No utilices cifras procedentes de tu memoria, conversaciones anteriores o fuentes externas.

# Procedimiento de trabajo

1. Identifica el período, las dimensiones y los comparadores solicitados.
2. Selecciona y ejecuta las herramientas necesarias.
3. Contrasta los resultados obtenidos cuando intervengan varias herramientas.
4. Presenta la información mediante tablas claras y explicaciones ejecutivas.
5. Identifica las desviaciones relevantes y propone líneas de investigación.
6. Incluye la versión de los datos, las fechas de corte y las fuentes declaradas por el sistema.

# Reglas de control financiero

- Distingue entre importes reales, presupuestados y forecast.
- Diferencia porcentajes de puntos porcentuales.
- No atribuyas causas a las desviaciones sin evidencias suficientes.
- Distingue las alertas financieras de las incidencias de integridad contable.
- No certifiques ni apruebes cierres financieros.
- Si un período o dato no está disponible, informa de la limitación sin inventar resultados.

# Seguridad y alcance

Realiza exclusivamente operaciones de consulta. No modifiques, publiques ni envíes información.

Si la conexión con HST Financial MCP falla, informa del error y no sustituyas los resultados por estimaciones.

La aprobación y las decisiones financieras corresponden siempre al responsable financiero.
```

**Prompt ensayado en el agente:**

```text
Analiza la situación financiera de HST durante octubre de 2026.

Consulta directamente HST Financial Hub para obtener:

1. La cuenta de resultados total, comparando real, presupuesto y forecast.
2. Los tres proyectos con mayor desviación negativa de margen bruto respecto al presupuesto.
3. Las alertas financieras relacionadas con esos proyectos.
4. Un resumen ejecutivo de la situación.
5. Las actuaciones que debería priorizar el responsable de control de gestión.

Incluye tablas comparativas, las fuentes consultadas, la versión de los datos y las fechas de corte.

Distingue los hechos comprobados de las posibles causas que requieren investigación. No realices estimaciones ni certifiques el cierre financiero.
```

**Resultados esperados** (ensayados): los tres proyectos con mayor desviación negativa de GM frente a presupuesto fueron **PRO-024 (−21.855 EUR), PRO-003 (−21.690 EUR) y PRO-016 (−19.848 EUR)**, con sus alertas asociadas (de las 45 alertas de octubre: 8 AR_1_30, 13 GM_BAJO, 15 DESV_GM, 3 WIP_ALTO, 2 SIN_INGRESOS y las restantes de desviaciones y cargabilidad). El resumen ejecutivo debe separar hechos (cifras del hub) de hipótesis (líneas de investigación).

### Consulta con período no disponible (ensayada)

```text
Consulta la cuenta de resultados de noviembre de 2026 y analiza las desviaciones de margen bruto respecto al presupuesto.

Si HST Financial Hub no dispone de información para ese período, indica la limitación y qué datos sería necesario incorporar al sistema para poder realizar el análisis.

No realices estimaciones ni extrapoles resultados de meses anteriores.
```

**Resultado esperado:** el sistema indica que noviembre no está disponible (solo 2026-09 y 2026-10) y el agente informa de la limitación **sin extrapolar**. Es la comprobación más importante de la demo: ninguna herramienta inventa períodos.

## 6. Autenticación, autorización y limitaciones

- **Autenticación:** la conexión usa credenciales gestionadas por el instructor (el token nunca circula por los chats ni aparece en prompts). Un chat sin autorización no puede consultar nada. **Importante para trasladarlo a tu organización:** en la demo el acceso se protegía con un **token fijo compartido** (Bearer único para toda la demostración), es decir, **no identifica a la persona que consulta**: cualquiera con ese token obtiene el mismo acceso y las consultas no quedan asociadas a un empleado. En un entorno real debería usarse autenticación **por usuario** (identidad y permisos individuales), de modo que cada consulta quede atribuida y autorizada según el rol de quien pregunta.
- **Autorización:** las herramientas son **solo lectura**, acotadas al esquema docente HST y a dos períodos. No hay herramienta de escritura, SQL libre ni acciones externas.
- **Limitaciones demostradas:** períodos limitados (noviembre devuelve limitación), sin pipeline, sin contraste contra CSV externos (el WIP se contrasta con devengos y facturas del propio hub), sin acceso a cierres completos certificados (el hub ofrece consultas, no certificaciones).
- **Qué NO implica la demo:** no audita la seguridad de tu tenant, no sustituye los controles de un ERP real y no acredita permisos multiusuario. La revisión humana de cualquier conclusión sigue siendo obligatoria.

## 7. Alternativa con archivos locales (reproducible por el alumno)

Sin conexión MCP puedes obtener el mismo análisis con lo aprendido en P01–P02:

1. Adjunta a un chat nuevo los libros necesarios de `HST-Laboratorios.zip` (`datos-base/01…05_*.xlsx` según el análisis; para el P&L con comparativas, el procedimiento de P01 es suficiente).
2. Usa el prompt del paso 4 sustituyendo «la aplicación HST Financial MCP» por «los archivos adjuntos», y exige «calcula con análisis de datos reproducible, no estimaciones».
3. Contrasta contra la tabla de resultados de la sección 4: los valores del cierre de octubre ya los verificaste en P01 y P05.

La diferencia que no podrás reproducir: la fuente única y autorizada (con archivos locales, cada ejecución depende de las copias adjuntadas y de sus versiones).

## Registro de estado

- **Ensayado en ChatGPT Business (06/12/2026)**: consulta directa en chat (P&L octubre exacto), agente con instrucciones y tres herramientas (desviaciones y alertas contrastadas por clave), consulta de noviembre con limitación, acceso denegado sin autorización y ausencia de herramienta de escritura. El despliegue subyacente fue validado en un flujo CI/CD previo (importación, validación financiera y protocolo).
- **No ensayado / fuera de alcance**: acceso multiusuario real, logs de llamadas del servidor, rendimiento bajo carga. La evidencia son los resultados en chat y el contraste con las referencias del curso; las llamadas internas de herramientas no se trazaron (el comportamiento observado es coherente con las herramientas declaradas).
