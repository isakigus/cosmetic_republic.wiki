_Nota: no usar plurales para los nombres_

_FK: Foreing Key_

## Entidades

1. Producto
   * id:int
   * nombre:String
   * imagen:String  no seria mejor blob?(depende si queremos guardar o no las imagenes en la bbdd).
   * propiedadCosmetica:List<PropiedadCosmetica> 
   * categoriaCosmetica:CategoriaCosmetica 
   * comentario:String <- qué es comentario? los usuarios van a comentar el producto?
   * peso:double <- que unidades?
   * ingredientes:List<Ingrediente> <- (yo meteria esto en receta, asi se desacoplan las entidades)
   * etiqueta:Etiqueta (esta entidad no está creada)
   * receta:Receta <- receta ya tiene producto no sería necesario
  
2. Ingrediente
   * id:int
   * nombre:String
   * imagen:String (No hace falta.)
   * propiedadCosmetica:List<PropiedadCosmetica> 
   * peso:double  <- que unidades?
   * comentario:String <- qué es comentario?
   * precio:double <- solo 1 precio?
   * tienda:Tienda <- solo 1 tienda?
   
3. Receta 
   * id:int
   * producto(Object, 1) FK
   * ingrediente(Object, 1) FK (Creo que no hace falta, ya tiene el producto que lleva los ingredientes)
   * peso:double
   * coste:double

4. PropiedadCosmetica
   * id:int
   * nombre:String

5. CategoriaCosmetica
   * id:int
   * nombre:String

6. Tienda
   * id:int
   * nombre:String
   * ingrediente:List<ingrediente> 
   * precio:List<precio> <- precio ingrediente relación temporal

7. Aceite (no es un producto? o ingrdiente?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * comentario:String
   * peso:double

8. Colorante (no es un ingrediente?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * comentario:String
   * peso:double
   * color:String <- (no es una propiedad cosmética?)

9. Alcali (no es un ingrediente?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String

10. PrincipioActivo (no es un ingrediente?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String
   * solubleEn:String  <- (no es una propiedad cosmética?)
 
11. Aroma (no es un ingrediente?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double (los aromas pesan??)
   * comentario:String

12. AceiteEsencial (no es un ingrediente?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String

13. Sinergia (no es un producto?)
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * comentario:String
   * componentes:List<Ingredientes>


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
