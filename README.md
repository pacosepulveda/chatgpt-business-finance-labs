# ChatGPT Business e IA generativa aplicada a Finanzas — Materiales para participantes

Materiales de trabajo del curso. El escenario **HST — Helix Services & Technology** es una empresa ficticia: todas las cifras, contratos y reglas son sintéticos y no representan datos ni políticas de ninguna organización real.

El curso se realiza en **ChatGPT Business** con archivos locales; no necesitas GitHub, Python, Node.js ni ninguna instalación adicional para completar las prácticas P00–P05.

## Contenido

| Directorio | Qué contiene |
|---|---|
| [`enunciados/`](enunciados/) | Enunciados ampliados P00–P05: contexto, objetivos, archivos, retos, entregables y criterios de aceptación |
| [`soluciones/`](soluciones/) | Soluciones detalladas P00–P05 y demostraciones complementarias D01–D03, para repasar cada práctica después del curso |
| [`recursos/prompt-engineering-finanzas/`](recursos/prompt-engineering-finanzas/) | Guía profesional, chuleta de consulta rápida y plantillas de prompts adaptables a procesos financieros |
| [`recursos/ingenieria-reglas-financieras/`](recursos/ingenieria-reglas-financieras/) | Guía, chuleta, plantillas, catálogo de 50 reglas, validación y ejemplo P02 estructurado |

## Prompt engineering para Finanzas

Recursos complementarios independientes de los laboratorios:

- [Guía completa de diseño, depuración y validación de prompts](recursos/prompt-engineering-finanzas/guia-prompt-engineering-finanzas.md)
- [Chuleta de consulta rápida](recursos/prompt-engineering-finanzas/chuleta-prompts-finanzas.md)
- [20 plantillas reutilizables en Markdown](recursos/prompt-engineering-finanzas/plantillas-prompts-finanzas.md)

Los recursos son material metodológico general, no reglas corporativas ni sustitutos de revisión humana. Se publican en el repositorio sin modificar los ZIP de la release.

## Ingeniería de reglas financieras

- [Índice y guía de lectura](recursos/ingenieria-reglas-financieras/README.md)
- [Guía metodológica](recursos/ingenieria-reglas-financieras/guia-reglas-financieras.md) · [Chuleta](recursos/ingenieria-reglas-financieras/chuleta-reglas-financieras.md) · [Plantillas](recursos/ingenieria-reglas-financieras/plantillas-reglas-financieras.md)
- [Catálogo de 50 reglas](recursos/ingenieria-reglas-financieras/catalogo-reglas-financieras.md) · [Validación y regresión](recursos/ingenieria-reglas-financieras/guia-validacion-reglas.md) · [Ejemplo P02 estructurado](recursos/ingenieria-reglas-financieras/ejemplo-p02-reglas-estructuradas.md)

Material complementario independiente; no sustituye las reglas originales de las prácticas ni modifica los ZIP. El ejemplo P02 no ha superado una regresión operativa y se ofrece solo para estudiar la estructura.

## Descargas — release [v1.0.0](https://github.com/pacosepulveda/chatgpt-business-finance-labs/releases/tag/v1.0.0)

| Fichero | Contenido |
|---|---|
| `HST-Laboratorios.zip` | Todos los archivos de trabajo: datos-base, P00–P05 (libros, reglas, lotes, contratos) y recursos |
| `HST-Soluciones.zip` | Soluciones en Markdown y PDF individual por documento, con manifiesto `SHA256SUMS.txt` propio |
| `SHA256SUMS.txt` | Huellas SHA-256 de los dos ZIP anteriores |

### Verificación de integridad

Tras descargar, calcula las huellas y compáralas con `SHA256SUMS.txt`:

```bash
sha256sum HST-Laboratorios.zip HST-Soluciones.zip
```

Los valores deben coincidir exactamente con los publicados. Además, dentro de `HST-Laboratorios.zip` hay un `SHA256SUMS.txt` con las huellas de sus 53 archivos internos, por si quieres verificar los ficheros individuales tras descomprimir.

## Cómo empezar

1. Descarga `HST-Laboratorios.zip` de la release y descomprímelo una sola vez en una carpeta local.
2. Lee [`enunciados/README.md`](enunciados/README.md) y sigue P00 en orden: los enunciados ampliados del repositorio son la guía principal de trabajo autónomo; los LEEME breves del ZIP siguen siendo compatibles.
3. Si una práctica no te sale o quieres repasarla semanas después del curso, usa la solución correspondiente en [`soluciones/`](soluciones/): cada una incluye objetivos, archivos con sus rutas exactas, prompts completos, resultados esperados, comprobaciones, errores conocidos y aplicación profesional.
4. Necesitarás una cuenta de **ChatGPT Business** con análisis de archivos y exportación de Excel habilitados.

## Reglas de seguridad

- HST es ficticio: **no introduzcas datos reales** de tu empresa en ChatGPT durante estos repasos.
- ChatGPT prepara borradores; la certificación de cierres, la aprobación de pagos y cualquier decisión financiera **siempre corresponden a una persona responsable**.
- No compartas los materiales fuera de tu organización sin autorización.

## Estado y versiones

- **v1.0.0** — publicación inicial: enunciados P00–P05, soluciones P00–P05 y D01–D03, paquetes `HST-Laboratorios.zip` y `HST-Soluciones.zip`.
- **Enunciados ampliados (diciembre 2026)** — metodología activa y recursos de prompt engineering en el repositorio; ZIP y soluciones de v1.0.0 sin cambios.
- **Ingeniería de reglas financieras (diciembre 2026)** — siete documentos complementarios; release y reglas de laboratorio sin cambios.
- Futuras incorporaciones previstas en este mismo repositorio: presentación PDF del curso y material de ChatGPT para Excel.
- Versión de los datos docentes: HST-0.1.0 (extensiones P01-ext.1, P02-ext.1, P04-ext.1, P05-ext.1; skill de reporting 1.0.0-rc1).
