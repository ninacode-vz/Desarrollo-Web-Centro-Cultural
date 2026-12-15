# Registro de incidencias

| # | Archivo y síntoma anterior | Causa | Cambio aplicado | Comprobación posterior |
|---:|---|---|---|---|
| 1 | `index.html`, `agenda.html` y `contacto.html`: 
Se eliminaron los párrafos y comentarios TODO: y se añadió link rel="alternate" type="application/rss+xml"
en las tres páginas 
Se comprobó en el navegador que ya no aparecen textos TODO: visibles y se revisaron las tres páginas sin que cambiara su estructura general 

| 2 | agenda.html y feeds/agenda.xml: 
el ancla de la segunda actividad en HTML tenía id="diseño-accesible" mientras el feed apuntaba a  #diseno-accesible 
Se unificó el identificador en agenda.html a id="diseno-accesible" para coincidir exactamente con el enlace del feed 
Se probaron los enlaces del feed
 
| 3 | index.html y assets/img/ : las tarjetas de actividades destacadas mezclaban títulos, descripciones e imágenes (robotica.svg, lectura.svg, fotografia.svg) y había exceso de archivos de imagen en la carpeta

| 4 | agenda.html y contacto.html: 
Textos genéricos o incompletos heredados del borrador inicial de la práctica  
se añadieron el enlace visible a feeds/agenda.xml y las normas en agenda.html, 
Se comprobó en local http://127.0.0.1:5500 que todos los enlaces, tablas y formularios funcionan y mantienen la navegación entre páginas 


