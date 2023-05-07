Ejecutamos exactamente las mismas funcionalidades y escenarios que se especifican en este [readme](https://github.com/mamartinezp123/ghost/blob/master/ghost-cucumber-selenium/README.md), salvo un único escenario donde hicimos un pequeño cambio:

- Modificar contrasena de usuario -> Modificar contraseña de usuario con contrasena vacia.

## Pros de Usar Kraken

- Se pueden implementar ambos patrones: PageObject y GivenWhenThen. PageObjet es sin duda el más práctico y sencillo de implementar.
- Las prueban se corren muy fácilmente una vez se escribe el codigo en JS. 
- Se generan reportes fáciles de leer y sreenshots de los distintos estados de las pruebas. 

## Contras de Usar Kraken

- Se presentaron muchos inconvenientes a la hora de instalar y ejecutar Kraken en windows. La versión local y global de node no era capaz de correr las pruebas, aún cuando la instalación se veía en orden. Cuando se cambió a Mac, las pruebas se pudieron ejecutar sin problema. Por otro lado, un compañero del grupo pudo usar WebStorm IDE y allí todo pareció correr en orden. 
- Hay que correr un archivo de feature a la vez. En el repositorio hemos incluido una [carpeta](https://github.com/mamartinezp123/ghost/tree/master/KrakenTests/features/standBy) en donde almacenamos los .feature que no se ejecutan. En el folder [features](https://github.com/mamartinezp123/ghost/tree/master/KrakenTests/features) se encuentra el archivo sobre el cual se direcciona la prueba. Hay que ir cambiando los archivos de locación para ir probando distintos escenarios. 