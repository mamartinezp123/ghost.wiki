Luego de realizar las pruebas con el Ripper pudimos identificar que permite evaluar cada uno de los
diferentes componentes de la aplicación sin embargo en algunos casos se debe hacer una análisis
previo de los posibles componentes a testear ya que si no se ingresa información correcta
posiblemente se detenga la ejecución por un error de timeout, un ejemplo de esto es el formulario
autenticación de Ghost, donde se deben enviar datos “reales” para realizar la autenticación y con esto
pueda explorar las funcionalidades core (tuvimos que modificar el archivo “index.js” para que pudiera
replicarse este flujo y continuar con las pruebas).
## Puntos a favor:
- El Ripper que utilizamos provee la opción de enviar los datos a utilizar en los posibles campos
de entrada partir de su id y con esto poder realizar flujos completos de las funcionalidades.

 - Dependiendo del nivel de profundidad definido en la configuración se puede llegar a definir una
media del tiempo de ejecución (mientras en mokey test no se verifica el nivel de profundidad y
todos los redireccionamientos son totalmente aleatorios)

- Ya que tiene memoria de las URL que ha visito no generara 2 eventos sobre la misma
funcionalidad (mientras en mokey test si lo hace ya que no tiene memoria).

• El Ripper genera los nodos al final de la ejecución y esto permite identificar los posibles flujos
que encontró y de que manera fue diligenciada la información para los que tienen campos de
entrada.
## Puntos en contra:
- Como lo mencionamos anteriormente algunos componentes requieren autorización por esta
razón se debe hacer un análisis previo de la aplicación bajo pruebas e identificar esos
escenarios para proveer la información necesaria para probar esos flujos, lo cual requiere cierto
tiempo de análisis para realizar la correcta configuración del Ripper.

-  A mayor nivel de profundidad mayor tiempo de ejecución, se requiere de un análisis previo para
determinar hasta que nivel se debe llegar con esta prueba de reconocimiento.
- Se debe añadir una configuración para que no analice los archivos JS y CSS, ya que esto
genera un error en la aplicación y detiene las pruebas.