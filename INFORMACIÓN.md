***
### **PARA VER EL DIAGRAMA:**  [Diagrama de UML](https://app.genmymodel.com/api/projects/_wgXDkPnDEe2JlLbgf0QSMg/diagrams/_whIfoPnDEe2JlLbgf0QSMg/svg)
***

**Contexto**:
Se requiere desarrollar una aplicación que permita consultar información sobre series de televisión.

El elemento principal de la aplicación es una serie de la cual se requiere una imagen representativa, el nombre y un conjunto de categorías a la que pertenece (acción, drama, romance).

Una serie tiene una lista con los nombres de los directores y de los actores. Tanto de los actores como de los directores se requiere conocer su nombre, fotografía, descripción y el listado de series que ha dirigido o en las que ha actuado.

Cada serie tiene un conjunto de episodios. De cada episodio se requiere su nombre, un resumen y su duración.

Las series son emitidas en diferentes plataformas. De la plataforma se requiere el nombre, el sitio web y el listado de planes y precios que ofrece.

***
> # Clases,atributos y otros
* Serie: Donde se pueden añadir nuevas series, pero ademas tiene los atributos "nombre" e "imagen" y estos a su vez van unidos con las siguientes clases "Episodios","plataforma" y categorias
* Episodios: Donde se puede añadir nuevos episodios a la serie o series correspondientes,ademas estan los atributos "nombre", "resumen" y  "Duracion"
* Categoria: Donde se puede añadir una nueva categoria la cual lleva una agregación con serie y categoria contiene el atributo "nombre".
* Plataforma:Donde se pueden añadir plataformas unida como agregación a serie y compuesta de planes; ademas con atributos "Nombre" y "Sitio Web"
* Plan: Donde se puede añadir planes y contiene los atributos "Duración" y "Precio"
* Persona:Contiene los atributos "Nombre", "Foto" y descripcion de la que salen dos herencias "Actor" y "Director"
* Actor: Donde se puede añadir un nuevo actor y esta el atributo "Personaje"
* Director:Donde se puede añadir un nuevo director y esta el atributo ""
***
># Relaciones

 *  Serie tiene agregacion con Categoria
 * Episodio es composición de Serie
 * Serie tiene agregación con Plataforma
 * Plan es composición de Plataforma
 * Serie tiene asociación con Persona
 * Director es herencia de Persona
 * Actor es herencia de Persona
***