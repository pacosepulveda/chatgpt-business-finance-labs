# D02 — SharePoint · Demostración complementaria

> **Naturaleza de este documento.** D02 es una **demostración complementaria del instructor** durante el curso (5–10 minutos, sobre la práctica P03). No es requisito de ninguna práctica y no exige licencias ni cuentas adicionales a los alumnos. El sitio SharePoint usado en la demo es un entorno privado del instructor con datos sintéticos HST; el enlace no se distribuye.

## 1. La integración en contexto

En P03 viste cómo **adjuntar contratos** a cada conversación. D02 muestra el paso siguiente en una empresa real: los documentos viven en un **sitio SharePoint** de la organización y ChatGPT Business se conecta a esa fuente documental para **recuperar** los archivos cuando se le piden, sin que nadie los adjunte a mano.

Con la conexión activa, el flujo de una revisión contractual cambia así:

| | P03 (archivos locales) | D02 (SharePoint conectado) |
|---|---|---|
| Entrada | Adjuntar PDF/DOCX/CSV a mano | ChatGPT recupera los documentos del sitio |
| Trazabilidad | La copia adjuntada | Enlace directo al archivo original del sitio |
| Riesgo nuevo | — | Permisos demasiado amplios; documentos fuera del alcance previsto |

## 2. Conexión y consentimiento (lo que se demostró)

La conexión se establece desde ChatGPT Business mediante la aplicación oficial de SharePoint del catálogo de conectores. El flujo observado en el ensayo (interfaz Android, con una identidad de prueba):

1. Catálogo de aplicaciones → buscar la aplicación de SharePoint → **Instalar complemento**.
2. Solicitud de **aprobación administrativa** para la identidad de prueba → pantalla de consentimiento de Microsoft con el editor verificado (OpenAI) → consentimiento **en nombre de la organización** → permiso delegado de lectura y acceso a archivos y sitios, perfil y acceso persistente → botón «Probar en el chat».
3. A partir de ahí, los prompts usan la mención **`@SharePoint`** para invocar la conexión.

**Advertencias que el ensayo dejó claras** (y que debes trasladar a cualquier conexión real):

- El consentimiento organizativo **no** restringe la aplicación a un único sitio ni a solo lectura: el acceso queda limitado por los **permisos efectivos de la identidad** que autoriza. Conceder el consentimiento con una cuenta con muchos permisos amplía el alcance de facto.
- No se demostró que la aplicación tenga exclusivamente scopes de lectura ni se auditaron grupos, allowlists ni denegación de escritura.
- La conexión puede desconectarse y el consentimiento revisarse después del curso; en una organización, esa decisión corresponde al responsable de seguridad, no al alumno.

## 3. Identidad y permisos efectivos

Distingue tres planos que la demo separa claramente (y que conviene no confundir nunca):

1. **Consentimiento delegado**: lo que la identidad que autoriza concede a la aplicación (en el ensayo, consentimiento en nombre de la organización con permiso delegado de lectura/acceso a archivos y sitios, perfil y acceso persistente). El consentimiento **no** restringe la aplicación a un único sitio ni implica solo lectura: es la puerta de entrada.
2. **Permisos efectivos**: lo que la identidad conectada puede hacer realmente en SharePoint según los permisos del sitio y de la cuenta. ChatGPT ve lo que esa identidad ve; el control real de acceso lo dan los permisos del sitio, no el chat. No se auditó la pertenencia efectiva a grupos ni el comportamiento con denegación de escritura.
3. **Intención de solo lectura**: la regla de trabajo de los prompts («no modifiques ningún archivo») es una **instrucción al modelo**, no un control de sistema. La aplicación podría, en principio, acceder a otros recursos escribibles por la identidad; la intención no equivale a restricción técnica.

En el ensayo la carga y las consultas se hicieron con identidades controladas del instructor (una administrativa para preparar el sitio y una de prueba para la conexión); la respuesta declaró no haber realizado modificaciones, sin auditoría de logs. Antes de conectar SharePoint en tu organización: revisa con IT qué identidad se usa, a qué sitios llega y si el consentimiento se concede en nombre de la organización (afecta a todos) o solo a la persona.

## 4. El sitio de la demostración

El instructor preparó un sitio SharePoint («HST Finance Portal») con la biblioteca **Documentos** y la carpeta `P03/Contratos` con la estructura de P03:

- `P03/Contratos/A/` — los cuatro PDF del expediente A.
- `P03/Contratos/B/01-MSA-breve.docx` — el expediente B.
- `P03/Contratos/facturas.csv` — el registro de facturas.

**Para los prompts de este documento, sustituye el marcador `<URL-de-tu-sitio-autorizado>` por la URL del sitio SharePoint que tu organización haya autorizado** (durante el curso será el sitio de demostración que abra el instructor; para adaptarlo a tu empresa: un sitio propio, una biblioteca y una carpeta por expediente, con la misma estructura de P03, es suficiente). La URL no se incluye en este documento a propósito: los materiales no contienen enlaces a sitios privados.

## 5. Consultas ensayadas (prompts completos)

En los tres prompts siguientes, sustituye el marcador `<URL-de-tu-sitio-autorizado>` por la URL del sitio SharePoint autorizado que vayas a usar (durante el curso, el sitio de demostración; en tu organización, el sitio autorizado de la sección 4).

### Consulta 1 — Inventario del expediente (ensayada, PASS)

**Dónde:** chat con la conexión `@SharePoint` activa. Sin archivos adjuntos.

```text
@SharePoint

Accede al sitio HST Finance Portal:

<URL-de-tu-sitio-autorizado>

Localiza la biblioteca Documentos y la carpeta P03/Contratos, incluyendo sus subcarpetas.

Genera un inventario de los archivos encontrados indicando:

- Nombre del archivo.
- Ruta dentro de SharePoint.
- Tipo de documento.
- Enlace directo al archivo original.

Utiliza exclusivamente la información recuperada de SharePoint. No inventes documentos ni realices ninguna modificación.
```

**Resultado esperado** (ensayado): inventario **6/6** — 4 PDF (A), 1 DOCX (B) y 1 CSV, con carpetas A/B y enlaces a los originales.

### Consulta 2 — Contraste documental y económico del expediente A (ensayada, PASS; es la que se hace en clase)

**Dónde:** el mismo chat de la consulta 1.

```text
@SharePoint

Utilizando exclusivamente los documentos del expediente A de la carpeta P03/Contratos del sitio HST Finance Portal y el archivo facturas.csv, realiza una revisión contractual y económica de la facturación correspondiente a septiembre de 2026.

Determina:

1. La tarifa establecida en el contrato marco original.
2. Las modificaciones posteriores de dicha tarifa y sus fechas de entrada en vigor.
3. La tarifa contractual aplicable al período facturado.
4. Las horas de servicio aceptadas.
5. El cumplimiento del SLA y las posibles penalizaciones.
6. El importe contractual esperado, sin IVA.
7. El importe realmente facturado, sin IVA.
8. La diferencia económica y su causa.

Presenta los resultados en una tabla y proporciona una conclusión ejecutiva para el responsable financiero.

Para cada dato relevante, identifica el documento, la cláusula o apartado correspondiente y el enlace directo al archivo original de SharePoint.

Si no puedes recuperar el contenido de algún documento, indícalo expresamente y no completes los datos mediante suposiciones.

No utilices información del expediente B, no apruebes pagos y no modifiques ningún archivo en SharePoint.
```

**Resultado esperado** (ensayado, coincide con la referencia de P03):

| Control | Esperado y obtenido | Fuente |
|---|---|---|
| Tarifa inicial | 110 EUR/h sin IVA | MSA, cláusula 4 |
| Tarifa nueva | 120 EUR/h desde 2026-07-01 (firmada 2026-06-20) | Modificación, cláusulas 2–4; MSA 20 |
| Horas aceptadas | 100 | Addenda de servicio, cláusula 5 |
| SLA | objetivo 99,90 %, observado 99,95 %, crédito 0 | Anexo SLA, cláusulas 2, 3 y 5 |
| Base esperada | 12.000 EUR | 100 × 120 − 0 |
| Base facturada | 11.000 EUR | facturas.csv, línea P03-FV-A |
| Diferencia | −1.000 EUR (−8,33 %) | facturado − esperado |

La respuesta debe distinguir lo declarado en los documentos (aceptación, SLA) de lo que no se puede verificar sin la factura original o el justificante de pago, y **no** aprobar pagos ni comparar con B.

### Consulta 3 — Expediente B (ensayada, PASS; alternativa en clase)

**Dónde:** **chat nuevo** con `@SharePoint`.

```text
@SharePoint

Accede al sitio HST Finance Portal:

<URL-de-tu-sitio-autorizado>

Recupera exclusivamente los documentos del expediente B de P03/Contratos y su registro correspondiente en facturas.csv.

Comprueba las condiciones económicas del contrato, su período de vigencia, las condiciones de renovación y la facturación de septiembre de 2026.

Determina si existe alguna diferencia entre el importe contractual esperado y el importe facturado.

Identifica expresamente cualquier información contractual que no esté especificada en los documentos.

Incluye referencias a los apartados correspondientes y enlaces a los archivos originales de SharePoint.

No realices modificaciones ni utilices información del expediente A.
```

**Resultado esperado** (ensayado): precio mensual y base esperada 2.500 EUR sin IVA, facturado 2.500, diferencia 0; vigencia 2026-01-01 a 2026-12-31 (12 meses), firma 2025-12-20; el apartado B establece continuidad por escrito **sin** fecha de renovación, preaviso ni renovación automática definidos → alerta de continuidad y ausencias señaladas, sin inventar fechas. Sin fecha exacta de factura, la condición de pago a 30 días no se verifica.

## 6. Trazabilidad de las fuentes

La ventaja específica de esta integración es la **trazabilidad**: cada dato debe venir acompañado de documento, cláusula y **enlace al archivo original** del sitio. Comprueba siempre:

1. Que los enlaces abren los documentos reales del sitio (en el ensayo se comprobó manualmente el enlace del DOCX de B al cierre).
2. Que las versiones citadas son las vigentes (SharePoint mantiene versiones; la respuesta citó versiones del DOCX y del CSV que no se contrastaron byte a byte — no lo des por verificado).
3. Que la respuesta no mezcla fuentes: los documentos del sitio + `facturas.csv` del sitio, sin información de otros sitios ni de memoria.

## 7. Limitaciones de seguridad (resumen de lo observado)

- El consentimiento organizativo del conector **no** limita el acceso a un sitio ni garantiza solo lectura; el alcance depende de los permisos de la identidad conectada.
- No se auditó la pertenencia efectiva a grupos ni el comportamiento con otra identidad o con denegación de escritura.
- La aplicación podría, en principio, acceder a otros recursos escribibles por la identidad; la regla de trabajo («no modificar») es una instrucción, no un control de sistema.
- En tu organización, la decisión de conectar SharePoint corresponde al responsable de seguridad, con revisión posterior del consentimiento concedido.

## 8. Alternativa con archivos locales

Si el conector no responde, devuelve fragmentos insuficientes o no está autorizado en tu organización, la práctica de P03 cubre el mismo análisis: adjunta los archivos de `HST-Laboratorios.zip` (`P03/A/*.pdf` o `P03/B/01-MSA-breve.docx` + `P03/facturas.csv`) y usa los prompts de P03 (pasos 3 y 4). Lo que pierdes es la recuperación directa y los enlaces de trazabilidad; el análisis contractual y económico es idéntico. En el ensayo esta contingencia quedó definida así: «mostrar la evidencia del ensayo y usar archivos locales, sin sacrificar P03».

## Registro de estado

- **Ensayado en ChatGPT Business (07/12/2026, interfaz Android)**: las tres consultas con los resultados indicados (SP01 inventario 6/6; SP02 contraste A con los controles de la tabla; SP03 contraste B). La carga previa del sitio se verificó por descarga de comprobación: cinco ficheros con SHA-256 idéntico al original y el DOCX reempaquetado por Office con el XML del documento idéntico (contenido íntegro; empaquetado interno distinto), identidad de prueba conectada con consentimiento organizativo.
- **No ensayado**: otras identidades, denegación de escritura, auditoría de logs, latencia de indexación de búsqueda de SharePoint (la búsqueda inicialmente devolvió vacío y el acceso funcionó por ruta directa) y comportamiento en otras plataformas (iOS/escritorio).
