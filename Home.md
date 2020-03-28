## Descripción

Proyecto para la demostración de tecnologias

EL objetivo es poder tener una herramienta de consulta para la creación de productos cosméticos.

Consultar una lista de productos y obtener sus recetas y a su vez los ingredientes de las mismas

Crear una interfaz web donde se pueda insertar los datos y consultarlos.


## Objetivos app - análisis funcional
* Posibilitar CRUD en la bbdd tanto de ingredientes, como productos, como recetas.
* Persistir productos de cosmetica,los ingredientes que los componen y las recetas.
* Facilitar la busqueda por nombre o propiedades del producto o ingrediente.
* Facilitar la visualizacion de todos los productos o ingredientes de la bbdd.
* Calcular la receta en % o en gramos.
* Guardar la etiqueta, si la hay junto a la receta.
* Guardar la fotografia, si la hay junto a la receta.

## Componentes app

## Arquitectura.

MVC

## Casos de uso (lo que va a hacer el usuarie)

1. El usuarie accedera desde una pantalla al listado de todos los productos o ingredientes o a la busqueda de un producto o ingrediente las busquedas podran ser:

     * Por el nombre del producto
       habra un campo para introducir el nombre.
     * El producto se mostrara en otra pantalla, con todos sus atributos excepto el id asignado por la bbdd,
que no se mostrara y la receta, a la que se accedera mediante un link que al pulsarlo
la despelegara en esa misma pantalla.
     * Por el nombre del ingrediente habra un campo para
introducir el nombre.
    * El ingrediente se mostrara en otra pantalla con todos sus atributos, menos el id asignado por la bbdd, y
un listado de links con los nombres de los productos en los que se ha utilizado y a los que se podra
acceder pulsandolos.
    * Buscar producto por ingrediente habra un desplegable en el que se podran
elegir uno o varios ingredientes persistidos en la bbdd.
    * Se mostrara en otra pantalla una tabla de los nombres, tipo de producto en los que se han utilizado el
o los ingredientes, pulsando en el nombre se podra acceder al producto.
   * Busqueda por propiedades habra un radius en el que podran elegir
una o varias propiedades.
   * Se mostrara un listado de los nombres y tipo de los productos y otro de los nombres de los ingredientes
con estas propiedades pinchando en el nombre se accedera al producto o al ingrediente.
   * Los listados completos de productos o ingredientes se mostraran a traves de sendos botones que habra en esta 
primera pantalla. Cada uno de ellos llevara a otra pagina con el listado elegido a traves del cual se pordra acceder
al producto o ingrediente deseado. 



## Técnologias escogidas

**Backend**: java + SpringBoot + Docker

**Frontend**: [angular](https://angular.io/) + Docker

## Autores

* Loreto
* Isaac


_2020_



