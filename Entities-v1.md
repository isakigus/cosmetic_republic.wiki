_Nota: no usar plurales para los nombres_

_FK: Foreing Key_

## Entidades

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

5.Precio
   id:int
   ingrediente:Ingrediente
   tienda:Tienda
   fechaCreacion:Datetime

5. AtributoCosmetico
   * id:int
   * nombre:String
   * tipo:Enum(PropiedadCosmetica, CategoriaCosmetica, CategoriaIngrediente, Tienda)

6. Imagen
   * id:int
   * producto:Producto
   * imagen:blob

7. ImagenProducto extends Imagen
 
8. EtiquetaProducto extends Imagen

Nota: Sinergia, es la mezcla de aceites esenciales o aromas, un producto tiene una sinergia. Una sinergia es un producto que puede ser ingrediente

   * todo puede ser agregado, ingredientes y productos a productos


## Queries

 1. select product from Product where name like 'input' 

    select product from Product where propiedaCosmetica like 'input'

    select product from Product where categoriaCosmetica like 'input'


 2. select ingrediente from Ingrediente where name like 'input'

    select ingrediente from Ingrediente where propiedaCosmetica like 'input'
    
    select ingrediente from Ingrediente where categoriaIngrediente like 'input'


