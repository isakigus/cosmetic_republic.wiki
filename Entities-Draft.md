_Nota: no usar plurales para los nombres_

## Entidades

1. Producto
   * id (int)
   * nombre (String)
   * imagen (String)
   * propiedad_cosmetica(object, N) one to many
   * categoria_cosmetica(object, 1) FK
  
2. Ingrediente
   * id (int)
   * nombre (String)
   * imagen (String)
   * propiedad_cosmetica(object, N) one to many
   
3. Receta 
   * id (int)
   * producto(Object, 1) FK
   * ratio (String) (ingrediente en gramos por cada 1000g)
   * ingrediente(Object, 1) FK

4. PropiedadCosmetica
   * id (int)
   * nombre (String)

5. CategoriCosmetica
   * id (int)
   * nombre (String)


## Queries

 1. select product from Product where name like 'input' 

    select product from Product where propieda_cosmetica like 'input'

    select product from Product where categoria_cosmetica like 'input'

      -> subquery or join con 3.1

 2. select ingrediente from Ingrediente where name like 'input'

    select ingrediente from Ingrediente where propieda_cosmetica like 'input'

      -> subquery or join con 3.2

 3. select receta from Receta where product_id like 'input' <- sacamos ingredientes ratio con ingredientes
    
    select receta from Receta where ingrediente_id like 'input' <- sacamos productos con ingredientes
