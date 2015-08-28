# Como depurador XML en 2 pasos 

PHP avisaba que algo había en la carpeta antes de convertirlo en XML con el siguiente anuncio:

_Warning: DOMDocument::loadXML(): StartTag: invalid element name in Entity, line: 61 en node_xml() (línea 195 de /var/www/matdidact/wwwroot/sites/all/modules/xml_render/xml_render.module)._

**1_ Encontrar donde esta el error en lo que ve el validador XML**
la parte importante es donde dice linea 61, se refriere a esa linea en los contenidos antes de convertirlo en XML. (el output que vemos abajo no nos sirve por que es posterior a validarlo en XML)

para saber de que está hablando hay que buscar esa linea, el en el archivo XMLcrudo-para_debug-blablabla.xml que sacamos del zip que bajamos. en dicha linea estaba esto: "...Occupational Therapists <>< />" y se debía a una referencia WEB con el link y las flechitas sin espacio, el parser XML borra el contenido por que es una tag XML mal formado.

nota: para poder ver las lineas de texto correctamente con su numero se puede usar http://www.sublimetext.com/ o cualquier otro editor de código

spoiler: la solución es poner espacios entre el link y las flechitas.

**2_ Encontrar donde esta esto en el Drupal**
tonss buscamo en toda la pagina (en la de vista de carpeta, no en edicion) las palabras "Occupational Therapists" y encontramos que el error esta acá:  http://materiales.uvq.edu.ar/field-collection/field-bloque/369/edit?destination=node/12

el contenido de ese campo estaba así: Canadian Association of Occupational Therapists. \<https://www.caot.ca\>
y debería estar así: Canadian Association of Occupational Therapists. < https://www.caot.ca >



## Recomendaciones autor/editor
* Subir las fotos con **nombres lo mas descriptivos posibles**, en si estoy hablando del caso Autora.png, es mejor poner el nombre de ella (y quizás agregarle tmb el nombre de la carpeta).

* **no guardar estilos en el contenido** como por ej: 
`style="padding-left: 10px; padding-right: 10px;"`
[link](http://materiales.uvq.edu.ar/field-collection/field-bloque/342/edit?destination=node/11)
ó
`<table border="0" cellpadding="0" cellspacing="0">`

* usar `<p></p>` para enmarcar parrafos (en vez de `</br>` que es para saltos de linea)

* usar `<ul><li></li></ul>` en vez de `<p><br/>•</p>`

* **usar una cuenta de autor diferente para cada carpeta**. esto tiene que ver con las imágenes y archivos que se suban... quedan dentro de una carpeta con el nombre del autor, que al final se baja con la carpeta.zip.

* no poner números en las los nombres de sección (unidad, apartado, sub apart)