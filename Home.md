## Descripción

Proyecto para la demostración de tecnologias

EL objetivo es poder tener una herramienta de consulta para la creación de productos cosméticos.

Consultar una lista de productos y obtener sus recetas y a su vez los ingredientes de las mismas

Crear una interfaz web donde se pueda insertar los datos y consultarlos.


## Objetivos app - análisis funcional


## Componentes app

   Entidades

0. elementoCosmetico (abstracta) 
   * nombre:String
   * propiedadesCosmeticas:List<propiedadCosmetica>
   * comentario:String (recordatorios custom)

1. Producto extends elementoCosmetico
   * id:int
   * imagenes:List<ImagenProducto> 
   * etiquetas:List<Etiqueta>
   * categoriaCosmetica:CategoriaCosmetica (Crema, Gel, Sinergia, Serum, Jabón, etc)
   * recetas:List<Receta>
   
2. Ingrediente extends elementoCosmetico
   * id:int 
   * categoriaIngrediente: CategoriaIngrediente (enum (Aceite, Colorante, Alcali, PrincipioActivo, Aroma, AceiteEsencial, Sinergia, Producto ...))
   * producto: Producto (nullable)

3. IngredienteReceta:
   * ingrediente:Ingrediente
   * receta:Receta
   * porcentaje:double

4. Receta 
   * id:int
   * producto:Producto
   * ingredientes:List<IngredienteReceta>

5. Precio
   * id:int
   * ingrediente:Ingrediente
   * tienda:Tienda
   * fechaCreacion:Datetime

6. AtributoCosmetico
   * id:int
   * nombre:String
   * tipo:Enum(PropiedadCosmetica, CategoriaCosmetica, CategoriaIngrediente, Tienda)

7. Imagen
   * id:int
   * producto:Producto
   * imagen:blob

8. ImagenProducto extends Imagen
 
9. EtiquetaProducto extends Imagen

Nota: Sinergia, es la mezcla de aceites esenciales o aromas, un producto tiene una sinergia. Una sinergia es un producto que puede ser ingrediente

   * todo puede ser agregado, ingredientes y productos a productos


## Arquitectura.

MVC

## Casos de uso (lo que va a hacer el usuarie)

* Posibilitar CRUD de:
  * Productos.
  * Ingredientes.
  * Propiedades cosmeticas. 
  * Tiendas. 
  * Categorias.
* Buscar productos o ingredientes por nombre o propiedades.
* Listar productos de la bbdd.
* Listar ingredientes de la bbdd.
* Listar tiendas de la bbdd.
* Ver detalle producto.
* Ver detalle ingrediente.
* Calcular la receta de un producto en % o en gramos.
* Añadir/borrar etiquetas de producto.
* Añadir/borrar fotografias de producto.
* Añadir/modificar/borrar ingredientes a receta.
* Añadir/modificar/borrar precios a ingredientes.

## Técnologias escogidas

**Backend**: java + SpringBoot + Docker

**Frontend**: [angular](https://angular.io/) + Docker

## Autores

* Loreto
* Isaac


_2020_



