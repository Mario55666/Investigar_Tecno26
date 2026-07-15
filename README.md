# Guía Interactiva · Investigación Tecnológica (4.8.5)

Recurso educativo de una sola página (`investigacion-tecnologica-idc.html`) para el Instituto de Educación Superior Público "Diseño & Comunicación" (IDC). Presenta el contenido conceptual del apartado **4.8.5 — Investigación tecnológica** y una herramienta de formulación de proyectos con generación automática de prompts, matriz de evaluación, cronograma y ficha PDF.

No requiere backend, build ni dependencias: es HTML + CSS + JavaScript vainilla en un solo archivo. Basta con abrirlo en un navegador o servirlo como archivo estático.

## Contenido

La barra lateral organiza el recurso en 9 secciones:

| # | Sección | Contenido |
|---|---------|-----------|
| 01 | ¿Qué es la investigación tecnológica? | Definición, las tres dimensiones (conocimiento científico y técnico / diseño y experimentación / aplicación y validación), importancia formativa y profesional, referencia normativa MINEDU |
| 02 | Características principales | Cinco rasgos distintivos + tabla de tipos de innovación (incremental, disruptiva, arquitectónica, radical) |
| 03 | Tipos de innovación | Cuatro tarjetas volteables con definición y ejemplo aplicado al diseño; contraste investigación aplicada vs. proyecto de innovación |
| 04 | Conceptos clave | Nueve tarjetas expandibles (investigación tecnológica, investigación aplicada, proyecto de innovación, los cuatro tipos de innovación, prototipo/validación, documentación técnica y propiedad intelectual) |
| 05 | Ejemplos por especialidad | Problema, propuesta y evidencia esperada para Diseño de Interiores, Diseño Publicitario, Comunicación Audiovisual y Diseño de Modas, más el caso desarrollado de Diseño Publicitario |
| 06 | Proceso de desarrollo | Las ocho fases (identificación del problema → documentación técnica), productos esperados y los nueve criterios de evaluación |
| 07 | Propuesta de proyecto | Formulario de formulación de proyecto (ver detalle abajo) |
| 08 | Generador de prompts | Dos prompts de IA generados a partir de los datos del formulario: marco teórico y evaluación de la propuesta |
| 09 | Búsqueda bibliográfica | Buscador bibliométrico del IDC embebido en iframe |

## El formulario (sección 07)

Formulario de 11 bloques que guía la formulación completa de un proyecto de investigación tecnológica:

1. Datos generales
2. Alineamiento institucional (línea de especialidad + línea transversal)
3. Identificación del problema y revisión de antecedentes
4. Requerimientos y propuesta tecnológica (incluye tipo de innovación y evidencia por fase: diseño / prototipado / prueba y validación)
5. Objetivos
6. Matriz de evaluación — nueve criterios (pertinencia, innovación, funcionalidad, usabilidad, viabilidad, sostenibilidad, estética y comunicación, validación, escalabilidad), cada uno de 1 a 5, con semáforo automático
7. Inventario de recursos
8. Documentación técnica
9. Uso de inteligencia artificial generativa (declaración transparente + cláusula de uso responsable)
10. Compromiso de cumplimiento (marco normativo R.D. N.º 0377-2012-ED)
11. Cronograma de entregas (Gantt automático, calculado entre la fecha de resolución y la entrega del informe final, distribuido en las ocho fases)

Funciones disponibles:

- **DEMO** — rellena todo el formulario con un caso de ejemplo (plataforma de IA para anuncios personalizados de microempresas, Diseño Publicitario) para probar el flujo completo.
- **Guardar borrador** — persiste el formulario en `localStorage` del navegador (clave `idc_investigacion_tecnologica_propuesta`); no se envía a ningún servidor.
- **Guía de llenado** — modal con instrucciones y ejemplos para cada campo.
- **Descargar ficha PDF** — abre una ventana nueva con una ficha imprimible/exportable a PDF vía el diálogo de impresión del navegador.
- **Generador de prompts** — construye en vivo dos prompts (marco teórico y evaluación) listos para copiar y pegar en un asistente de IA, usando los datos ya cargados en el formulario.

## Personalización

- **Color de marca**: `#e14a94`, definido como variable de color repetida en línea (no hay CSS custom properties); para cambiarlo, buscar y reemplazar ese valor hexadecimal en el archivo. Los acentos por especialidad (Interiores `#009c9d`, Publicitario `#009ad3`, Audiovisual `#f3a20b`, Modas `#7a5195`) son independientes del color de marca.
- **Líneas de investigación por especialidad**: array `lineasPorEsp` dentro del `<script>`.
- **Criterios de la matriz de evaluación**: array `factoresDef`.
- **Categorías de recursos**: array `recursosDef`.
- **Fases del cronograma**: array `phases` dentro de `buildGantt()`.
- **Caso de ejemplo (DEMO)**: función `demoData()`.

## Assets externos referenciados

- `uploads/Logo_IDCblanco.png` y `uploads/Logo_IDCsinfondo.png` — logotipos del instituto (no incluidos; deben colocarse en una carpeta `uploads/` junto al HTML).
- `manifest.json` y `sw.js` — referencias opcionales para uso como PWA; su ausencia no rompe la página (se ignoran silenciosamente).
- Fuentes Google Fonts (Poppins, Source Sans 3) cargadas por CDN.
- Iframe del buscador bibliométrico: `https://mario55666.github.io/Bibliometria_IDC/`.

## Fuente del contenido

El contenido académico proviene del apartado 4.8.5 (Investigación tecnológica) y cita los Lineamientos académicos generales para los Institutos y Escuelas de Educación Superior Tecnológica (Ministerio de Educación del Perú, Resolución Viceministerial N.° 049-2022-MINEDU). La cita atribuida a Hernández (2014) se mantiene sin reproducir en el texto hasta verificar su referencia y página exactas.
