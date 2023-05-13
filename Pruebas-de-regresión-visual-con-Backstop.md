Únicamente utilizamos Resemble para ejecutar las pruebas de regresión visual, sin embargo, con el tutorial realizado sobre Backstop e información obtenida de internet identificamos los siguientes pros y contras de dicha herramienta:

## Pros de usar Backstop
- Automatización de pruebas visuales: Backstop permite automatizar pruebas visuales comparando capturas de pantalla antes y después de cambios en una aplicación web.
- Fácil integración: Se puede integrar fácilmente en flujos de trabajo existentes utilizando comandos de línea o APIs.
- Configuración flexible: Permite configurar diversos escenarios de prueba, incluyendo diferentes navegadores, tamaños de pantalla y dispositivos.
- Detección precisa de diferencias: Utiliza algoritmos avanzados para detectar cambios visuales en píxeles, proporcionando resultados precisos.
- Generación de informes visuales: Genera informes detallados con capturas de pantalla y diferencias resaltadas para facilitar la identificación y resolución de problemas.
- Retroalimentación rápida: Permite identificar rápidamente problemas visuales en aplicaciones web, lo que agiliza el proceso de desarrollo y garantiza la calidad visual.
- Compatibilidad multiplataforma: Funciona en diferentes sistemas operativos y navegadores populares, lo que facilita su uso en diferentes entornos de desarrollo.
- Regresión visual automatizada: Permite detectar fácilmente regresiones visuales cuando se realizan cambios en el código, evitando problemas en producciones futuras.
- Escalabilidad: Es capaz de manejar pruebas en proyectos grandes con múltiples rutas y escenarios, lo que lo hace adecuado para aplicaciones web complejas.
- Comunidad activa: Backstop cuenta con una comunidad activa de usuarios y desarrolladores que comparten experiencias, soluciones y mejoras.
## Contras de usar Backstop
- Curva de aprendizaje: Requiere cierto nivel de familiaridad con herramientas de línea de comandos y conocimientos básicos de JavaScript para configurarlo correctamente.
- Dependencia de imágenes de referencia: Es necesario tener una biblioteca de imágenes de referencia para comparar y realizar pruebas, lo que implica cierto esfuerzo adicional para mantener y actualizar esas imágenes.
- Configuración inicial: La configuración inicial puede ser un poco compleja y llevar tiempo, especialmente al definir escenarios y configuraciones específicas.
- Sensibilidad a cambios aleatorios: En ocasiones, pequeños cambios aleatorios en la interfaz gráfica pueden generar falsos positivos en la detección de diferencias, lo que puede requerir ajustes en las configuraciones.
- Dependencia de la estabilidad de la interfaz: Si la interfaz gráfica de una aplicación web cambia constantemente debido a actualizaciones regulares, puede generar una cantidad significativa de falsos positivos en las pruebas.
- Rendimiento: En proyectos grandes o con muchos escenarios de prueba, puede experimentarse una disminución en el rendimiento debido al procesamiento intensivo de imágenes.
- Requiere ajustes periódicos: A medida que la aplicación web evoluciona, es necesario ajustar y mantener las pruebas visuales para asegurarse de que sigan siendo relevantes y precisas.
- Limitaciones en la detección de diferencias complejas: Puede tener dificultades para detectar diferencias sutiles en ciertos casos, como animaciones complejas o efectos visuales avanzados.
- No aborda aspectos funcionales: Backstop se centra en las pruebas visuales y no aborda directamente las pruebas