# P00 — Entorno y modelo de datos · Solución

**Práctica:** P00 — Entorno y selección de herramientas
**Duración de referencia:** 15–20 minutos de trabajo personal
**Requisito previo:** ninguna. Es la primera práctica del curso.

## 1. Objetivos de aprendizaje

1. Verificar que tu entorno de ChatGPT Business puede **leer un Excel, analizarlo y generar un Excel de salida** antes de empezar a trabajar con datos.
2. Explorar un modelo de datos maestro: hojas, campos, claves y relaciones entre entidades (clientes, proyectos, servicios, centros de coste).
3. Distinguir cuándo conviene un **chat**, cuándo una **skill**, cuándo un **proyecto** y cuándo un **agente**.
4. Acostumbrarte a comprobar que la herramienta ha leído realmente los datos, y no que ha improvisado una respuesta.

## 2. Capacidades de ChatGPT utilizadas

- Carga y análisis de archivos Excel (análisis de datos con Python).
- Generación y descarga de un libro Excel de resultados.
- Razonamiento estructurado sobre claves y relaciones.

## 3. Requisitos previos

- Acceso a ChatGPT Business en el workspace indicado por el instructor (en el curso se utilizó el workspace de formación *Financial AI Training*).
- Análisis de archivos y exportación XLSX habilitados. Si no lo están, consulta la «Alternativa» del paso 4.
- Carpeta local de trabajo con `HST-Laboratorios.zip` descomprimido.

## 4. Archivos necesarios

| Archivo | Ruta dentro de `HST-Laboratorios.zip` |
|---|---|
| Libro maestro (único archivo de esta práctica) | `datos-base/01_maestros.xlsx` |

No necesitas ningún otro archivo. No cargues todavía los libros 02–05.

## 5. Instrucciones detalladas

### Paso 1 — Prepara el entorno (ChatGPT Business, área de trabajo)

1. Entra en tu workspace de ChatGPT Business. La práctica se ensayó en el **workspace privado del instructor**; en tu edición el workspace de impartición puede tener otros menús o límites, así que comprueba la disponibilidad real de las capacidades indicadas y registra cualquier diferencia. No mezcles contenido personal ni de clientes.
2. Localiza en el menú lateral las secciones **Chats**, **Proyectos**, **Skills** y, si está disponible, **Workspace Agents**. Solo necesitas localizarlas: en P00 no se crean recursos.
3. Descomprime `HST-Laboratorios.zip` en una carpeta local y localiza `datos-base/01_maestros.xlsx`.

> **Por qué:** P00 es la prueba de humo del curso. Si algo falla aquí (carga, análisis, exportación), conviene saberlo antes que en mitad de un cierre mensual.

### Paso 2 — Abre un chat nuevo y adjunta el maestro (Chat nuevo)

1. Abre un **chat nuevo**.
2. Adjunta `datos-base/01_maestros.xlsx`.
3. Ejecuta el siguiente prompt:

```text
Actúa como analista de calidad de datos del equipo financiero de HST. Inspecciona el Excel adjunto y usa análisis de datos para contar clientes únicos y proyectos únicos, agrupar proyectos por modalidad y servicio y comprobar que cada proyecto tiene un cliente válido. Identifica hojas, claves y número de filas; no estimes cifras. Genera un XLSX descargable con los recuentos, comprobaciones y fuente. Si no puedes leer o calcular, indícalo. No uses datos externos.
```

> **Por qué:** el prompt obliga explícitamente a «no estimar» y a «no usar datos externos». Un modelo puede rellenar huecos con datos plausibles; en un maestro contable eso sería una contaminación grave. La orden de generar un XLSX comprueba además la capacidad de exportación.

### Paso 3 — Verifica el resultado (en tu Excel local)

1. Descarga el Excel generado y ábrelo en Excel de escritorio.
2. Comprueba estos valores contra tu propia lectura del maestro:

| Comprobación | Valor esperado |
|---|---|
| Hojas del libro | 8 (clientes, proveedores, servicios, centros_coste, cuentas, proyectos, recursos, referencias) |
| Clientes únicos | 16 |
| Proyectos únicos | 24 |
| Proyectos por modalidad | 8 RECURRENTE, 8 TM (time & materials), 8 FIJO |
| Proyectos por servicio | 6 por cada servicio (SRV-01 a SRV-04) |
| Proyectos sin cliente válido | 0 |

3. Verifica **manualmente** una relación en Excel: filtra la hoja `proyectos` por un cliente y confirma que el cliente existe en la hoja `clientes`. Los conteos de tu salida pueden presentar los datos con otro formato, pero los números deben coincidir exactamente.
4. Un hallazgo válido que observamos en el ensayo: el cliente `CLI-013` aparece en el maestro **sin proyectos asociados**. Los datos solo permiten comprobar esa ausencia; el maestro no indica la causa (si es un cliente de referencia, de baja o un error de alta), y el análisis no debe atribuirla. Si tu salida lo señala sin inventar motivos, es correcto.

> **Comprobación antes de continuar:** todos los valores de la tabla anterior coinciden y el Excel se abre sin reparaciones en Excel de escritorio. Si el modelo declara que no puede leer o calcular, no continúes: ve a la «Alternativa» del paso 4.

### Paso 4 — Elige herramienta para cada tipo de trabajo (mismo chat)

En el mismo chat, ejecuta:

```text
Resume en una tabla cuándo convendría usar en este entorno: (a) un chat con archivos adjuntos, (b) una skill instalada, (c) un proyecto con fuentes persistentes y (d) un agente con instrucciones propias. Para cada opción indica qué persiste entre usos, qué fuentes utiliza y qué tipo de tarea financiera encaja mejor. Basate solo en lo que hemos hecho hasta ahora y señala expresamente lo que no hemos comprobado todavía.
```

**Criterios de referencia** (los verás aplicar en P01–P05):

- **Chat con archivos**: análisis puntual, exploración, una pregunta concreta. Una conversación no debería depender de otra: lleva sus archivos y su encargo. Ten en cuenta que el historial de conversaciones, la memoria del workspace y los archivos compartidos pueden persistir según la configuración de tu organización; no apoyes un cálculo en esa persistencia salvo que la hayas verificado.
- **Skill**: un procedimiento repetible que quieres invocar sin volver a explicar la lógica (P01, P03).
- **Proyecto**: un espacio de trabajo continuo con fuentes estables y varias conversaciones sobre el mismo tema (P04).
- **Agente**: instrucciones permanentes + comportamiento propio para procesos multietapa o con archivos de entrada variables (P02, P05).

> **Comprobación antes de continuar:** la tabla distingue claramente qué persiste y qué no. La opción «agente» se comprobará de verdad en P02; hasta entonces es diseño, no evidencia.

### Alternativa — si el análisis de archivos no está disponible

1. Abre `01_maestros.xlsx` localmente y obtén los recuentos de la tabla del paso 3 con filtros y tablas dinámicas.
2. En el chat, explica la limitación:

```text
No tengo disponible el análisis de archivos en este entorno. Te describo las hojas y recuentos del libro 01_maestros.xlsx para que me ayudies a redactar el procedimiento de verificación que habría seguido, sin inventar resultados.
```

3. Registra la limitación y comunícala al instructor. El resto del curso se adapta: las prácticas funcionan con el método manual descrito, pero no se podrá declarar probada la capacidad nativa.

## 6. Resultados esperados

- Un Excel de síntesis con, al menos, hoja de recuentos y comprobación de relaciones.
- Los valores de la tabla del paso 3, verificados manualmente.
- Una justificación escrita de chat vs. skill vs. proyecto vs. agente.

## 7. Errores conocidos y su resolución

| Síntoma | Causa habitual | Qué hacer |
|---|---|---|
| El modelo responde de memoria sin leer el archivo | Prompt sin anclaje explícito | Repite el prompt exigiendo «usa análisis de datos» y «no estimes cifras» |
| El Excel de salida no se descarga | Exportación no habilitada en el workspace | Usa la «Alternativa» y registra la limitación |
| El recuento de proyectos por servicio no cuadra (no da 6×4) | Filtro por columna equivocada | Comprueba que agrupas por `servicio_id`, no por nombre comercial |
| El modelo inventa un preaviso o política de renovación para CLI-013 | Relleno de huecos | Pide «indica expresamente lo que no está en los datos» |

## 8. Aplicación a situaciones profesionales reales

- El paso 2 es, en esencia, una **prueba de calidad de maestros**: unicidad de claves, integridad referencial y recuento por dominios. Es el mismo control que ejecutarías al recibir el maestro de un ERP por primera vez, sea con ChatGPT o con SQL.
- La disciplina de «comprobar un recuento a mano» del paso 3 es directamente transferible: nunca confíes en una salida automatizada sin un muestreo manual independiente.
- El criterio del paso 4 (¿persiste?, ¿qué fuentes usa?, ¿qué tarea encaja?) sirve para decidir igualmente entre un Excel compartido, un procedimiento documentado y un flujo automatizado en tu organización.

## Registro de estado

- **Ensayado en ChatGPT Business (03/12/2026)**: pasos 1–3 completos con los valores indicados; salida `HST_calidad_datos.xlsx` con 6 hojas de recuentos y comprobaciones; 37 s de razonamiento visible; sin refinamientos.
- **Revisado solo documentalmente**: la justificación del paso 4 es una discusión de diseño; cada opción se demuestra de verdad en P01–P05.
