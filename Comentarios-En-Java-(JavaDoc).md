
![utpl](https://www.utpl.edu.ec/manual_imagen/images/institucional/UTPL-INSTITUCIONAL-FC.jpg)

# Programación Orientada a Objetos 
**Docente**: Jorge López 

- - -
# JavaDoc
JavaDoc es una herramienta que viene con JDK y se utiliza para generar documentación de código Java en formato HTML a partir del código fuente de Java, que requiere documentación en un formato predefinido.

## Comentarios en Java
Los comentarios, anotaciones en el código que el compilador ignora, pero son útiles para los programadores, existen en los lenguajes de programación desde el principio. Desde hace mucho tiempo se observó que en realidad los comentarios se usaban para dos propósitos diferentes:
* Para explicar el propósito de sentencias o grupos de sentencias. Estos comentarios son útiles para el propio autor del código, y para otros que quieran modificar ese código.
* Comentarios explicando qué hace una parte cerrada de código. Estos comentarios son útiles para quien quiere utilizar esta parte en su propio programa, y que por tanto está necesita saber lo que hace, no cómo se las ha arreglado el programador para conseguir este resultado.

> Los comentarios JavaDoc están destinados a describir principalmente clases y métodos.

Al diseñar Java se distinguieron desde el principio ambas posibilidades. Para el primer tipo, comentarios "internos" se usan los caracteres // seguidos del comentario, o  
/ *  ...  * / con el comentario en el lugar de los puntos suspensivos. La primera posibilidad indica que el resto de la línea, tras las dos barras, es un comentario, mientras que la segunda se usa para comentarios de más de una línea.  
El segundo tipo, los usados para explicar qué hace un código son los llamados en Java comentarios JavaDoc, y se escriben comenzando por /** y terminando con */, pudiendo ocupar varias líneas.
Mientras que los comentarios usuales no tienen ningún formato, los comentarios JavaDoc siguen una estructura prefijada.

## Formato
Así mismo existen un grupo de palabras reservadas con el fin de crear etiquetas que tienen que ir precedidas por el carácter @ y pese a que no son indispensables ayudan a los lectores del código a ubicarse y entender de mejor manera este.

Entre los mas comunes están:

_Etiqueta/tag :          Descripción_  
* @author :              Nombre del desarrollador 
* @version :             Versión del Método/Clase 
* @param :                Función de un parámetro 
* @return :              Informa lo que devuelve el método 
* @throws/@exception :   Lanza una Excepción en el método           
* @see :                 Asocia con otro método/Clase 
* @deprecated :          Método/Clase antigua posiblemente quede obsoleto 

> Dentro de los comentarios se admiten etiquetas HTML, por ejemplo como la etiqueta @see que también sirve para referenciar una página web como link para recomendar su visita de cara a ampliar información.

Las variables de instancia o de clase no se suelen documentar a nivel de JavaDoc; ni los campos privados, a menos que pasemos explícitamente la opción -private al comando JavaDoc .


## Resumen
JavaDoc es una utilidad de Oracle para la generación de documentación de APIs en formato HTML a partir de código fuente Java. La mayoría de los IDEs utilizan JavaDoc para generar de forma automática documentación de clases. Esta es ideal que se complemente con tantos comentarios libres adicionales como sean necesarios para interpretar bien el código. Los comentarios que no se crean siguiendo las normas de JavaDoc no aparecerán en la documentación, pero serán útiles para otros programadores o para nosotros mismos cuando tengamos que consultar el código pasado un tiempo después de haberlo generado. Un programa mal documentado es, básicamente, un programa inútil. Esto es así porque los programas no son nunca productos cerrados, acabados; siempre se encuentran errores que corregir, posibles ampliaciones. Y el código que nos parece evidente un día se convierte en críptico e inmanejable una semana después. La herramienta javadoc ayuda a mantener la documentación del código en un formato legible y práctico.

## Bibliografía

Rodríguez, Alex (En algún momento del siglo XXI) [Entrega nº80 del curso "Aprender programación Java desde cero"](https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=646:documentar-proyectos-java-con-javadoc-comentarios-simbolos-tags-deprecated-param-etc-cu00680b&catid=68&Itemid=188) Recuperado el 3 de Junio del 2021 

Baeldung (15 de mayo del 2021) [Introduction to Javadoc](https://www.baeldung.com/javadoc) Recuperado el 3 de Junio del 2021 

Caballero, Rafael  (Entre 2005 y 2006) [Uso de JavaDoc](http://gpd.sip.ucm.es/rafa/docencia/programacion/tema1/javadoc.html) Recuperado el 3 de Junio del 2021 

Anónimo (2021 Copyright date) [Java - Documentation Comments](https://www.tutorialspoint.com/java/java_documentation.htm) Recuperado el 3 de Junio del 2021 

### Créditos
***

Esta wiki es una investigación acerca de los Comentarios en Java (JavaDoc) y su uso en la programación; trabajo el cual ha sido realizado por estudiantes de la carrera *Ciencias de la Computación* de la [Universidad Técnica Particular de Loja](https://www.utpl.edu.ec/)

**Autores**: Tony Gaona, Francisco González 

**Periodo Académico**: Abril 2021 - Agosto 2021  

