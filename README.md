# APA Tools ES

Generador independiente de referencias y citas APA 7 en español, para estudiantes. Versión inicial 0.1.0. Funciona localmente, sin servidor, dependencias, registro ni envío de datos.

## Uso
Abre `index.html` en un navegador moderno. Selecciona un tipo de fuente, introduce los metadatos comprobados y genera la referencia. Para publicar, GitHub Pages puede servir el archivo desde la rama principal. El ejemplo incluido es ficticio.

## Alcance
Libros de autor, artículos científicos, tesis publicadas en repositorios y páginas web comunes. Admite autores personales (apellidos e iniciales) e institucionales, hasta 20 autores, sin fecha y algunos DOI. Citas narrativas y parentéticas. La copia enriquecida depende de permisos del navegador; si no está disponible, selecciona y copia manualmente. No verifica fuentes, no consulta metadatos externos, no cubre todas las excepciones de APA, ni sustituye la revisión humana. Las convenciones de citas en español pueden variar por institución.

## Referencias de diseño
- https://apastyle.apa.org/style-grammar-guidelines/references/examples
- https://apastyle.apa.org/style-grammar-guidelines/references/basic-principles
- https://apastyle.apa.org/style-grammar-guidelines/citations

No afiliado a la American Psychological Association.

## Pruebas
Con Node.js instalado: `node test.cjs`. Las pruebas verifican el motor de referencias, no el navegador ni el portapapeles.

## Contribuir
Consulta CONTRIBUTING.md. Las aportaciones deben resolver problemas reales y ser revisables. No se aceptan contribuciones artificiales para inflar estadísticas.

## Licencia
MIT. Consulta LICENSE.
