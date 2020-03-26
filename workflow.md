Flow de creación de ramas de git

1. Crear rama desde develop con cada issue que toque código

   **IMPORTANTE** el nombre de la ramas debe ser
  
   `issue/{number-isue}{issue_name}`

    issue_name: debe sustituirse los espacios por '_' (guión bajo) y quitar acentos o caracteres no ascii
   
    ` 1-initial setup backend -> _issue/initial_setup_backend_`

2. Hacer los commits sobre esta rama hasta que el trabajo finalizado

3. Crear PR de la rama del issue hacia develop
   vincular la PR al issue

¿Qué se considera finalizado?

1. Código que funcione y probado.
2. Tests hechos si procede
3. Código esta bajo las convenciones de estilo acordadas (PDTE: hacer guia de estilos)