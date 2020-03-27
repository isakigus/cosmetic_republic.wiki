_Nota: no usar plurales para los nombres_
_FK: Foreing Key_

## Entidades

1. Producto
   * id (int)
   * nombre (String)
   * imagen (String) no seria mejor blob?.
   * propiedadCosmetica(object, N) one to many
   * categoriaCosmetica(object, 1) FK
   * comentario:String
   * peso:double
   * ingredientes:List<Ingrediente>
   * etiqueta:Etiqueta
   * receta:Receta
  
2. Ingrediente
   * id (int)
   * nombre (String)
   * imagen (String)No hace falta.
   * propiedadCosmetica(object, N) one to many
   * peso:double
   * comentario:String
   * precio:double
   * tienda:Tienda
   
3. Receta 
   * id (int)
   * producto(Object, 1) FK
   * ratio (String) (ingrediente en gramos por cada 1000g)
   * ingrediente(Object, 1) FK (Creo que no hace falta, ya tiene el producto que        lleva los ingredientes)
   * pesoTotal:double
   * costeTotal:double

4. PropiedadCosmetica
   * id (int)
   * nombre (String)

5. CategoriCosmetica
   * id (int)
   * nombre (String)

6. Tienda
   * id (int)
   * nombre (String)

7. Aceite
   *  id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * comentario:String
   * peso:double

8. Colorante
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * comentario:String
   * peso:double
   * color:String

9. Alcali
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String

10. PrincipioActivo
   *  id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String
   * solubleEn:String

11. Aroma
   *  id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String

12. AceiteEsencial
   * id:int
   * nombre:String
   * propiedadCosmetica:List<PropiedadCosmetica>
   * peso:double
   * comentario:String

13. Sinergia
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
