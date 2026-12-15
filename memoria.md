# Memoria · Agenda Abierta

## Arquitectura y estándares

El micrositio del Centro Cultural de Batoi consta de tres páginas enlazadas entre sí mediante un menu de navegacion

index.html: página principal , un bloque introductorio sobre los talleres y charlas abiertas, tres actividades destacadas  llamadas hacia agenda.html y contacto.html

agenda.html: programación completa de las seis actividades con fechas y horarios semánticos time
    tabla de horarios con caption y encabezados con scope

contacto.html: página de contacto y un formulario accesible (action="#") para reservar plaza o proponer nuevas actividades.

Cada documento incluye lenguaje espepañol 'es' , codificación UTF-8 , etiqueta viewport 
regiones semánticas header nav main section article y footer.


## CSS

Selectores y cascada: Se combinan selectores de elemento (body, main, table, label), de clase (.contenedor, .tarjeta, .btn-primario), 
las reglas dentro de las consultas de medios (@media) aplican los ajustes de distribución al cumplirse el ancho indicado

Flexbox y Grid: Se emplean ambos modelos 
Flexbox en body (columna a pantalla completa con main { flex: 1; }), en header y .nav-links 
Grid en .portada .contenedor 
.lista-tarjetas con gap: 2rem y form .campo  

## Imágenes

El proyecto utiliza cuatro imágenes locales en assets/img/ (tres informativas y una decorativa)

- **`taller-web.svg` (decorativa, `alt=""`, `width="640" height="420"`):** acompaña visualmente la portada junto al texto principal que ya describe la oferta del centro, por lo que lleva `alt=""`.
  - **Autoría / Procedencia / Licencia:** Proyecto 0373 LMSGI; recurso docente original; uso autorizado dentro de la actividad.
- **`robotica.svg` (informativa, `alt="Montaje de un proyecto de robótica educativa sobre una mesa"`, `width="320" height="200"`):** identifica visualmente la actividad destacada de Robótica.
  - **Autoría / Procedencia / Licencia:** Proyecto 0373 LMSGI; recurso docente original; uso autorizado dentro de la actividad.
- **`lectura.svg` (informativa, `alt="Persona leyendo un libro con una lámpara de lectura"`, `width="320" height="200"`):** identifica visualmente la actividad destacada de Lectura.
  - **Autoría / Procedencia / Licencia:** Proyecto 0373 LMSGI; recurso docente original; uso autorizado dentro de la actividad.
- **`fotografia.svg` (informativa, `alt="Cámara fotográfica utilizada durante una sesión práctica"`, `width="320" height="200"`):** identifica visualmente la actividad destacada de Fotografía.
  - **Autoría / Procedencia / Licencia:** Proyecto 0373 LMSGI; recurso docente original; uso autorizado dentro de la actividad.


## Sindicación

Formato elegido y justificación: RSS 2.0, por su estructura sencilla (rss → channel → item) y amplia compatibilidad con lectores y agregadores.
Relación con agenda.html recoge las seis actividades publicadas cada item utiliza un guid isPermaLink="false"
 y un enlace que coincide exactamente con el atributo id de su article en HTML.
Dirigido a personas interesadas en la agenda del centro. Resulta útil para recibir avisos de nuevos talleres sin revisar la web , 
agrupar varias agendas culturales en un mismo lector; como limitación, al ser un XML estático requiere actualizarse manualmente si cambian los horarios en agenda.html.

### Pruebas y validación
Servidor local: http://127.0.0.1:5500/agenda.html y http://127.0.0.1:5500/feeds/agenda.xml
Laboratorio de Batoi: RSS 2.0
Número de entradas detectadas: 6
Validador W3C: Feed RSS 2.0 válido (sin errores bloqueantes; avisos revisados).
Enlaces comprobados: http://127.0.0.1:5500/agenda.html#taller-css y http://127.0.0.1:5500/agenda.html#diseno-accesible, ambos redirigen correctamente a la tarjeta de su actividad.

## Validación y pruebas

Las tres páginas HTML (`index.html`, `agenda.html` y `contacto.html`), la hoja de estilos `assets/css/estilos.css` y el feed `feeds/agenda.xml` han sido comprobados con los validadores del W3C y probados en navegador a 390 px, 768 px, 1280 px, zoom al 200 % y navegación por teclado. El detalle completo de resultados e incidencias resueltas se recoge en los cinco ficheros de la carpeta `evidencias/`.