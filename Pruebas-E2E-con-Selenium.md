# Pruebas E2E con Cucumber y Selenium
La herramienta seleccionada por nosotros para realizar las pruebas fue cucumber y selenium a continuación describiremos los pros y contras que identificamos. El listado de funcionalidades se encuentra en el [readme](https://github.com/mamartinezp123/ghost/tree/master/ghost-cucumber-selenium), asi como los prerequisitos y pasos necesarios para ejecutar los escenarios de prueba.
## Pros
1. La herramienta es muy facil de usar, de hecho la aprendimos a utilizar en una semana.
2. Es soportada por diferentes lenguajes de programación.
3. Utiliza diferentes navegadores para realizar las prueba.
4. Es compatible con muchos sistemas operativos como Windows, Mac, Linux...
5. Interactúa fácilmente con la aplicación web.
6. La configuracion es sencilla.
## Contras
1. En algunos casos se deben generar un timeout para que las pruebas no se estanquen y generen un error inesperado por no encontrar algun elemento no renderizado.
2. No tiene una herramienta para generar un reporte integrada.
## Escenarios de prueba
* [Modulo etiquetas](https://github.com/mamartinezp123/ghost/blob/master/ghost-cucumber-selenium/features/etiquetas.feature)
* [Modulo paginas](https://github.com/mamartinezp123/ghost/blob/master/ghost-cucumber-selenium/features/paginas.feature)
* [Modulo publicaciones](https://github.com/mamartinezp123/ghost/blob/master/ghost-cucumber-selenium/features/publicaciones.feature)
* [Modulo usuarios](https://github.com/mamartinezp123/ghost/blob/master/ghost-cucumber-selenium/features/usuarios.feature)