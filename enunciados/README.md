# ChatGPT Business e IA generativa aplicada a Finanzas — Enunciados

Material docente. Helix Services & Technology (HST) es una empresa ficticia: cifras, contratos y reglas son sintéticos y no representan políticas de ninguna organización real.

## Cómo trabajar con estos enunciados

1. Descarga [HST-Laboratorios.zip de la release v1.0.0](https://github.com/pacosepulveda/chatgpt-business-finance-labs/releases/tag/v1.0.0) y extráelo una sola vez. No necesitas Git, Python, Node.js ni instalaciones adicionales para la ruta nativa.
2. Usa los enunciados ampliados de esta carpeta como guía principal. Los LEEME del ZIP conservan las instrucciones breves de la publicación original; las fuentes, reglas, lotes y soluciones siguen siendo los mismos.
3. Lee el contexto, los objetivos, las rutas de archivos, los retos y criterios de aceptación. Diseña tus prompts antes de consultar la solución.
4. Ejecuta, conserva la evidencia y comprueba resultados contra las fuentes. Si detectas un fallo, formula una corrección dirigida sin introducir el número esperado. Registra qué cambió y vuelve a comprobar.
5. Consulta las [soluciones](../soluciones/) después del intento o cuando el instructor lo indique.

## Prácticas

| Práctica | Problema financiero | Capacidad protagonista |
|---|---|---|
| [P00 — Entorno y selección de herramientas](P00.md) | Calidad de maestros | Chat y análisis de archivos |
| [P01 — Cierre mensual](P01.md) | Integridad, conciliación y P&L | Skill |
| [P02 — Facturación y conciliaciones](P02.md) | Control de operaciones | Agente |
| [P03 — Extracción y contraste contractual](P03.md) | Fichas y verificación de facturas | Skill documental |
| [P04 — Forecast, rentabilidad y escenarios](P04.md) | Planificación y comparación de versiones | Proyecto |
| [P05 — Reporting financiero y alertas](P05.md) | Cierre recurrente y reporting de dirección | Agente + Skill ejecutable |

## Recursos para diseñar tus prompts

- [Chuleta de consulta rápida](../recursos/prompt-engineering-finanzas/chuleta-prompts-finanzas.md).
- [Guía de Prompt Engineering aplicado a Finanzas](../recursos/prompt-engineering-finanzas/guia-prompt-engineering-finanzas.md).
- [20 plantillas reutilizables](../recursos/prompt-engineering-finanzas/plantillas-prompts-finanzas.md).

El objetivo no es copiar un prompt que ya contiene la solución, sino aprender a definir contexto, fuentes, reglas, método, entregable, validación y restricciones.

## Recursos para definir y validar reglas financieras

- [Ingeniería de reglas financieras: guía, chuleta y plantillas](../recursos/ingenieria-reglas-financieras/README.md).
- [Catálogo de 50 reglas ilustrativas](../recursos/ingenieria-reglas-financieras/catalogo-reglas-financieras.md).
- [Validación y regresión](../recursos/ingenieria-reglas-financieras/guia-validacion-reglas.md).
- [Ejemplo P02 estructurado](../recursos/ingenieria-reglas-financieras/ejemplo-p02-reglas-estructuradas.md): lectura complementaria; usa las reglas originales del ZIP en la práctica.

## Uso de los archivos y evidencias

- `datos-base/` contiene los cinco originales compartidos; no los modifiques. Las variantes diagnósticas sustituyen únicamente los libros indicados.
- Abre conversaciones nuevas para lotes independientes; en P04 utiliza el Proyecto para las fuentes limpias y un chat externo para el diagnóstico.
- En P05 extrae cada ZIP de entrada en una carpeta distinta y no mezcles sus contenidos.
- No adjuntes toda la distribución, soluciones, datos de otras prácticas ni archivos reales.
- Distingue archivo visible de archivo leído, código generado de código ejecutado, fórmula presente de fórmula recalculada, alerta de error y resultado calculable de aprobación.
- Guarda prompts, archivos, comprobaciones y límites. No declares probada una función nativa si solo utilizaste una alternativa.

## Seguridad y alcance

No se autorizan pagos, aprobaciones, publicación, modificación de sistemas, conexiones externas ni comunicación con destinatarios reales. Las demostraciones de integración se realizan según indicación del instructor; las prácticas tienen alternativa local. Si faltan permisos o herramientas, registra la limitación y utiliza la contingencia correspondiente.

La revisión financiera siempre es humana. Una alerta no equivale a error; una salida del modelo no equivale a validación.
