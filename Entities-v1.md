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

5. Precio
  *  id:int
  * ingrediente:Ingrediente
  *  tienda:Tienda
  * fechaCreacion:Datetime

6. AtributoCosmetico
   * id:int
   * nombre:String
   * clase:Enum(PropiedadCosmetica, CategoriaCosmetica, CategoriaIngrediente, Tienda)

7. Imagen
   * id:int
   * producto:Producto
   * imagen:blob

8. ImagenProducto extends Imagen
 
9. EtiquetaProducto extends Imagen

Nota: Sinergia, es la mezcla de aceites esenciales o aromas, un producto tiene una sinergia. Una sinergia es un producto que puede ser ingrediente

   * todo puede ser agregado, ingredientes y productos a productos


## Queries

 1. select producto from producto where name like 'input'

    select producto from Producto where propiedaCosmetica like 'input'

    select producto from Producto where categoriaCosmetica like 'input'

    select * from producto
    
    insert into producto values ()

    insert into producto values () where id 'input'

    delete from producto where id 'input'


 2. select ingrediente from ingrediente where name like 'input'

    select ingrediente from ingrediente where propiedaCosmetica like 'input'
    
    select ingrediente from ingrediente where categoriaIngrediente like 'input'

    select * from ingrediente

    insert into ingrediente values ()

    insert into ingrediente values () where id 'input'

    delete from ingrediente where id 'input'

    

 3. select propiedadCosmetica from propiedadCosmetica where id 'input'
    
    select * from propiedadCosmetica

    insert into propiedadCosmetica values ()

    insert into propiedadCosmetica values () where id 'input'

    delete from propiedadCosmetica where id 'input'


 4. select tienda from tienda where id 'input'
    
    select * from tienda

    insert into tienda values ()

    insert into tienda values () where id 'input'

    delete from tienda where id 'input'


 5. select atributoCosmetico from atributoCosmetico where id 'input'
    
    insert into atributoCosmetico values ()

    insert into atributoCosmetico values () where id 'input'

    delete from atributoCosmetico where id 'input'


6. insert into etiquetaProducto values ()
   
   insert into etiquetaProducto values () where id 'input'
 
   delete from etiqueta where id 'input'


7. insert into imagenProducto values ()
   
   insert into imagenProducto values () where id 'input'

   delete from imagenProducto where id 'input'


8. select ingredienteReceta from ingredinteReceta where id 'input'

   insert into ingredinteReceta (colum) values ()
 
   insert into ingredienteReceta values () where id 'input'

   delete from ingredinteReceta where id 'input'

9. select precio from precio where id 'input'

   insert into precio values ()

   insert into precio values () where id 'input'

   delete from precio where id 'input'

 





