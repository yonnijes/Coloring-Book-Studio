Coloring Book Studio

1. Descripción del proyecto

Coloring Book Studio es una skill para OpenCode diseñada para crear libros para colorear personalizados a partir de cualquier tema, historia, personaje o concepto.

El sistema transforma una idea inicial en un libro estructurado, con ilustraciones originales en blanco y negro, páginas visualmente coherentes y archivos finales listos para imprimir.

El proyecto prioriza el uso de las capacidades disponibles en OpenCode, evitando dependencias obligatorias de servicios externos o APIs de terceros.

2. Objetivo principal

Permitir que un usuario genere un libro para colorear completo mediante instrucciones en lenguaje natural, desde la planificación del contenido hasta la exportación del PDF final.

El resultado debe cumplir tres condiciones:

* Ilustraciones atractivas y adecuadas para colorear.
* Consistencia visual entre todas las páginas.
* Calidad técnica suficiente para impresión.

3. Alcance funcional

3.1. Configuración del libro

El usuario podrá indicar:

* Tema o historia del libro.
* Público objetivo y rango de edad.
* Cantidad de páginas.
* Idioma.
* Formato de página: A4 o Letter.
* Orientación: vertical u horizontal.
* Estilo de ilustración.
* Nivel de complejidad de los dibujos.
* Inclusión o exclusión de texto.
* Personajes principales y secundarios.

Si faltan datos no esenciales, el agente podrá proponer valores predeterminados y continuar.

3.2. Planificación del contenido

Antes de generar ilustraciones, el agente deberá:

1. Interpretar la idea del usuario.
2. Definir el concepto general del libro.
3. Crear una secuencia lógica de páginas.
4. Describir la ilustración correspondiente a cada página.
5. Definir los personajes y elementos recurrentes.
6. Establecer una dirección artística común.

La planificación deberá aprobarse o ajustarse antes de comenzar la generación masiva de ilustraciones cuando el usuario solicite revisión previa.

3.3. Dirección artística

El agente deberá definir y mantener:

* Estilo de dibujo.
* Grosor de líneas.
* Nivel de detalle.
* Proporciones de los personajes.
* Características visuales recurrentes.
* Composición de las páginas.
* Uso del espacio en blanco.

Se deberá mantener una referencia visual de los personajes y elementos recurrentes para evitar inconsistencias entre páginas.

4. Motor de generación de ilustraciones

El sistema utilizará una arquitectura híbrida con dos métodos de generación.

4.1. Generación nativa de imágenes

Prioridad principal: utilizar la herramienta generate_image de OpenCode cuando esté disponible.

Características:

* El agente principal construye los prompts.
* Se utiliza el modelo de imagen disponible en OpenCode.
* Las imágenes se guardan directamente en el directorio del proyecto.
* Se pueden utilizar imágenes de referencia para mantener la consistencia visual.
* Cada ilustración corresponde a una página independiente.

No se deberá asumir que el modelo de texto también es el modelo encargado de generar imágenes.

4.2. Generación mediante SVG

Si generate_image no está disponible o falla, el agente deberá utilizar generación programática mediante SVG.

Características:

* El propio agente escribe el código SVG.
* Se utilizan formas vectoriales, trazados y elementos geométricos.
* Se podrán reutilizar componentes para personajes y objetos.
* Los archivos SVG se convierten posteriormente a PNG.
* Las ilustraciones deben cumplir los mismos criterios visuales que las generadas mediante imágenes.

Este método no debe depender de servicios externos.

4.3. Selección automática

El comportamiento será:

1. Comprobar si generate_image está disponible.
2. Si está disponible, intentar generar la ilustración.
3. Si la herramienta falla o no está disponible, utilizar SVG.
4. Procesar ambos resultados mediante el mismo flujo de normalización.
5. Validar la calidad antes de incorporar la página al libro.

No se deberá seleccionar el motor según el nombre del modelo, sino según las herramientas realmente disponibles.

5. Especificaciones de las ilustraciones

Las ilustraciones deberán cumplir las siguientes reglas:

* Blanco y negro.
* Fondo blanco.
* Trazos negros claramente definidos.
* Contornos cerrados siempre que sea posible.
* Sin sombras ni degradados.
* Sin colores.
* Sin texturas grises.
* Sin marcas de agua.
* Sin elementos cortados accidentalmente.
* Sin detalles excesivamente pequeños.
* Espacio suficiente para colorear.
* Composición centrada y equilibrada.

Las ilustraciones deben ser apropiadas para su público objetivo.

5.1. Adaptación por edad

El nivel de complejidad deberá adaptarse al público:

* Preescolar: formas grandes, pocos detalles y contornos simples.
* Infantil: ilustraciones sencillas con detalles moderados.
* Escolar: escenas más elaboradas y elementos adicionales.
* Adolescentes y adultos: mayor complejidad, patrones y detalles.

6. Control de calidad

Cada página deberá pasar por una validación técnica y visual.

6.1. Validación técnica

Comprobar:

* Archivo existente.
* Formato válido.
* Dimensiones correctas.
* Imagen legible.
* Fondo adecuado.
* Ausencia de corrupción del archivo.

6.2. Validación visual

Comprobar:

* Que la ilustración represente correctamente el contenido planificado.
* Que los contornos sean visibles.
* Que no existan elementos innecesarios.
* Que no haya zonas oscuras excesivas.
* Que los espacios sean adecuados para colorear.
* Que no existan errores evidentes de composición.
* Que los personajes mantengan su identidad visual.

Si una página no supera la validación, el agente deberá intentar corregirla o regenerarla.

7. Procesamiento de imágenes

Todas las ilustraciones deberán pasar por un proceso común de normalización.

Operaciones posibles:

* Conversión a escala de grises.
* Ajuste de contraste.
* Limpieza del fondo.
* Eliminación de ruido.
* Conversión a blanco y negro mediante umbral cuando corresponda.
* Redimensionamiento.
* Ajuste de márgenes.
* Normalización de resolución.

El procesamiento no deberá deteriorar los detalles importantes de la ilustración.

8. Exportación

8.1. PNG

Cada página deberá exportarse individualmente en formato PNG.

Requisitos:

* Alta resolución.
* Fondo blanco.
* Orientación correcta.
* Dimensiones uniformes.
* Calidad apta para impresión.

Resolución objetivo: 300 DPI.

8.2. PDF

El sistema deberá generar un único PDF con todas las páginas del libro.

Características:

* Formato A4 o Letter.
* Orientación seleccionada.
* Márgenes configurables.
* Una ilustración por página.
* Fondo blanco.
* Sin pérdida innecesaria de calidad.
* Orden correcto de las páginas.
* Listo para imprimir.

El PDF deberá utilizar las dimensiones físicas seleccionadas y respetar la resolución de las imágenes originales.

9. Estructura de archivos

Cada libro generado deberá tener su propio directorio.

Estructura propuesta:

books/
└── nombre-del-libro/
    ├── book.json
    ├── planning/
    │   ├── outline.md
    │   ├── character-bible.md
    │   └── art-direction.md
    ├── pages/
    │   ├── page-001.png
    │   ├── page-002.png
    │   └── page-003.png
    ├── source/
    │   ├── page-001.svg
    │   └── page-002.svg
    ├── output/
    │   ├── coloring-book.pdf
    │   └── preview.png
    └── quality-report.md

Los archivos SVG solo serán necesarios cuando se utilice ese motor o cuando se decida conservar los originales.

10. Configuración del libro

Cada proyecto deberá disponer de un archivo book.json con información estructurada.

Ejemplo:

{
  "title": "Aventuras en el bosque",
  "language": "es",
  "target_age": "5-8",
  "page_count": 10,
  "page_size": "A4",
  "orientation": "portrait",
  "resolution_dpi": 300,
  "style": "cartoon",
  "complexity": "medium",
  "include_text": false,
  "image_engine": "auto"
}

11. Arquitectura de la skill

La implementación deberá utilizar una única skill de OpenCode.

Identificador:

coloring-book

Nombre visible:

Coloring Book Studio

Ubicación:

.opencode/
└── skills/
    └── coloring-book/
        ├── SKILL.md
        ├── references/
        │   ├── art-direction.md
        │   ├── character-consistency.md
        │   ├── prompt-template.md
        │   ├── print-specifications.md
        │   └── quality-checklist.md
        └── scripts/
            ├── process_image.py
            ├── render_book.py
            └── validate_book.py

El agente principal será responsable de coordinar todas las etapas.

No se requieren subagentes en la primera versión.

12. Tecnologías

Tecnologías previstas:

* OpenCode: agente y ejecución de la skill.
* generate_image: generación nativa de ilustraciones cuando esté disponible.
* SVG: generación vectorial alternativa.
* Python: procesamiento y automatización.
* Pillow: procesamiento de imágenes.
* CairoSVG: conversión de SVG a PNG.
* ReportLab: generación de PDF.

Las dependencias deberán mantenerse al mínimo necesario.

No se deberá incorporar una API externa obligatoria para generar imágenes.

13. Restricciones

* No desarrollar una aplicación web.
* No desarrollar una interfaz gráfica independiente.
* No requerir una API key externa para el funcionamiento básico.
* No depender obligatoriamente de OpenAI, Gemini o ComfyUI.
* No crear subagentes en la primera versión.
* No generar el PDF antes de validar las páginas.
* No sacrificar la calidad de impresión para acelerar el proceso.
* No asumir que todos los modelos de OpenCode tienen capacidad de generación de imágenes.

14. Criterios de aceptación

La primera versión se considerará funcional cuando pueda:

1. Recibir un tema mediante lenguaje natural.
2. Crear la planificación completa del libro.
3. Definir una dirección artística.
4. Generar ilustraciones mediante generate_image cuando esté disponible.
5. Generar ilustraciones SVG como alternativa.
6. Procesar las ilustraciones.
7. Validar las páginas.
8. Mantener una coherencia visual razonable.
9. Exportar cada página en PNG.
10. Crear un PDF completo listo para imprimir.
11. Organizar los archivos de cada libro.
12. Informar al usuario de los resultados y posibles errores.

15. Desarrollo por etapas

Fase 1 — MVP

* Crear la estructura de la skill.
* Implementar la planificación.
* Integrar generate_image.
* Implementar el fallback SVG.
* Procesar imágenes.
* Exportar PNG y PDF.
* Validar técnicamente los archivos.

Fase 2 — Calidad visual

* Mejorar la consistencia de personajes.
* Incorporar referencias visuales.
* Mejorar la detección de defectos.
* Implementar regeneración selectiva de páginas.
* Incorporar reportes de calidad.

Fase 3 — Funcionalidades avanzadas

* Portadas personalizadas.
* Contraportadas.
* Índices.
* Numeración de páginas.
* Texto narrativo opcional.
* Plantillas de estilos.
* Libros con historias secuenciales.
* Generación de colecciones temáticas.

⸻

Principio fundamental

Coloring Book Studio debe funcionar como un flujo de creación editorial automatizado: planificar, ilustrar, validar, procesar y publicar.

La prioridad es obtener libros visualmente coherentes, atractivos y realmente utilizables para colorear e imprimir, independientemente del motor de ilustración utilizado.