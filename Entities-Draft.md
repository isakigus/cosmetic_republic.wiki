_Nota: no usar plurales para los nombres_

_FK: Foreing Key_

## Entidades

0. elementoCosmetico
   * peso:double (en gramos) 
   * nombre:String
   * propiedadCosmetica:List<propiedadCosmetica>
   * comentario:String (recordatorios custom)

1. Producto extends elementoCosmetico
   * id:int
   * imagen:blob
   * categoriaCosmetica:CategoriaCosmetica 
   * ingredientes:List<Ingrediente> <- (yo meteria esto en receta, asi se desacoplan las entidades)(El producto es el que tiene los ingredientes, la recta solo los pinta de una u otra manera)
   * etiqueta:blob
  
2. Ingrediente extends elementoCosmetico
   * id:int
   * CategoriaIngrediente: enum (Aceite, Colorante, Alcali, PrincipioActivo, Aroma, AceiteEsencial, ...)
   * PropiedadIngrediente: List<PropiedadIngrediente> 
   * product: Producto (nullable)

3. PropiedadIngrediente
   * id:int
   * nombre:String

4. PropiedadCosmetica
   * id:int
   * nombre:String

5. CategoriaCosmetica
   * id:int
   * nombre:String

5. CategoriaIngrediente
   * id:int
   * nombre:String

5. Tienda
   * id:int
   * nombre:String
   * ingrediente:List<ingrediente> 

Nota: Sinergia, es la mezcla de aceites esenciales o aromas, un producto tiene una sinergia. Una sinergia es un producto que puede ser ingrediente

   * todo puede ser agregado, ingredientes y productos a productos


## Queries

 1. select product from Product where name like 'input' 

    select product from Product where propiedaCosmetica like 'input'

    select product from Product where categoriaCosmetica like 'input'

      -> subquery or join con 3.1

 2. select ingrediente from Ingrediente where name like 'input'

    select ingrediente from Ingrediente where propiedaCosmetica like 'input'

      -> subquery or join con 3.2

 3. select receta from Receta where productId like 'input' <- sacamos ingredientes ratio con ingredientes
    
    select receta from Receta where ingredienteId like 'input' <- sacamos productos con ingredientes
