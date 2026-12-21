# ChemMathIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25501569.svg)](https://doi.org/10.5281/zenodo.25501569)

Práctica adaptativa de Química Básica .. Aplicación web de un solo fichero.

**Usar la app:** https://ninaalmonte.github.io/chemmathia/

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- Diagnóstico inicial con una pregunta por resultado de aprendizaje (1 resultados de la Guía Docente, con su texto literal).
- Práctica adaptativa: modelo de Elo por resultado de aprendizaje con olvido por tiempo; repaso espaciado de los errores, intercalado y elección de la pregunta con ~70 % de probabilidad de acierto. Siempre explica por qué toca cada pregunta.
- 4 preguntas de opción múltiple con explicación, propuestas por IA y revisadas por el profesorado.
- Progreso por resultado de aprendizaje y exportación anónima con seudónimo.
- Panel del profesorado: analítica de ítems (dificultad, discriminación, distractores que nadie elige) y exportación del banco a Moodle XML, GIFT y CSV.
- Explicación ampliada opcional con IA (clave propia).

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador y se envía únicamente al proveedor elegido. No hace falta servidor.

## Privacidad

Las respuestas y el progreso se guardan solo en el navegador. La práctica funciona sin clave y sin conexión. Solo si se pide una explicación ampliada salen hacia el proveedor de IA la pregunta y la opción elegida, sin datos personales, tras un aviso previo. La exportación lleva un seudónimo aleatorio y no incluye nombre ni texto libre.

## Límites

- El dominio es una estimación orientativa, no una nota.
- Las preguntas las propuso una IA a partir de la Guía Docente; el profesorado las revisó, pero pueden contener errores: comunícalos para corregirlos en una versión nueva.
- Los indicadores de la analítica de ítems no son fiables con menos de 10 respuestas por pregunta.
- LTI, inicio de sesión institucional e identidad federada necesitan un servidor: no están incluidos.

## Adopción por otra universidad

El currículo está en el propio `index.html` como datos (`const CURR = {…}`). Para adaptar la app a otra asignatura: genera el currículo con ForjaIA a partir de su Guía Docente (o edita ese objeto), revisa las preguntas y publica una versión nueva con sus autores.

## Autoría

Nina Querubys Almonte Figuereo (Universidad Autónoma de Santo Domingo).

A partir de las deficiencias matemáticas que presentan los estudiantes para avanzar en la asignatura de Química Básica 014

ORCID: Nina Querubys Almonte Figuereo [0009-0000-7542-5300](https://orcid.org/0009-0000-7542-5300)

## Cómo citar

Almonte Figuereo, N. Q. (2026). *ChemMathIA* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25501569

## Licencia

MIT (software). Véase [LICENSE](LICENSE).

---
Creada con ForjaIA siguiendo el método Forja.
