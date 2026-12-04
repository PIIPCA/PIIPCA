# PIIPCA · Prototipo web v0.1

Rama de desarrollo, no sitio institucional publicado. El repositorio es público: no incorporar datos privados, contactos personales, expedientes ni documentos sin autorización.

## Vista local
Abrir index.html en un navegador, o servir la carpeta mediante `python3 -m http.server 8000` y visitar http://localhost:8000. No requiere backend ni compilación. Las fuentes web se solicitan a Google Fonts; hay alternativas locales.

## Catálogo
Editar catalogo.js exclusivamente con registros autorizados. Campos: titulo, autores (array), anio, coleccion, nivel, disciplina, resumen, palabrasClave (array), licencia, referencia, url (HTTPS), estado ("autorizado"). No inventar publicaciones. El buscador filtra por título, autor, palabras clave, colección, año, nivel y disciplina. Las fichas se generan con texto seguro; el texto completo se enlaza cuando corresponda.

## Pendientes
Revisión visual en navegadores y móvil, aprobación de contenidos, derechos y uso institucional de identidad gráfica, política de depósito, formularios, datos iniciales y autorización de despliegue. GitHub Pages no se habilita con este commit. Mantener documentos canónicos en Drive.

## Identidad
Se reutilizan las hojas CSS y los escudos del sitio anterior del proyecto. portal.css contiene sólo extensiones para las nuevas funciones.
