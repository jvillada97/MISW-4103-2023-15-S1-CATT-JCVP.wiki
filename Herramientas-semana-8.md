Integrantes:

Nombre | Correo
-- | --
Juan Camilo Villada Peñaranda | j.villadap@uniandes.edu.co
Carlos Andres Tiguaque Tocora | c.tiguaque@uniandes.edu.co

### Monkey-Cypress​
|Pros|Contras|
|-------------|----------|
|Puede ejecutarse en múltiples navegadores​|Las distintas versiones no tienen retrocompatibilidad​|
|Utiliza JS que es un lenguaje fácil de entender​|Las pruebas no siguen una lógica y no tienen en cuenta el contexto del sistema​|
|Útiles para probar escenarios en los que no hay dependencia​|Curva de aprendizaje​|
|Lanzar ejecuciones automáticas​|Se detiene cuando encuentra un error
|Generación de reportes con imágenes y vídeos|

### Rippers
|Pros|Contras|
|-------------|----------|
|Puede ejecutarse en múltiples navegadores​|Las distintas versiones no tienen retrocompatibilidad​
|Utiliza JS que es un lenguaje fácil de entender​|Curva de aprendizaje
|Útiles para probar escenarios en los que hay dependencia​|Se detiene cuando encuentra un error​
|Lanzar ejecuciones automáticas​|Dificultades en la configuración de la herramienta
|Generación de reportes con imágenes y vídeos​|
|Se puede establecer un flujo de trabajo​|
|Tiene mayor cobertura de funcionalidades|

### Kraken
|Pros|Contras|
|-------------|----------|
|* Utiliza un lenguaje natural| * No se encuentra tanta documentación en la red|
|* La forma de desarrollo permite definir escenarios claros de pruebas| * Consume muchos recursos de la maquina|
|* La interacción con el navegador permite al usuario observar lo que va pasando en la prueba| * Cuando falla una prueba no se puede detener fácilmente la ejecución del siguiente feature|
|* Permite utilizar diferentes formas de interacción con la página, por ejemplo XPath| * Es muy dependiente de las "clases" de la página|
|* Es compatible con múltiples navegadores| * El tiempo para construir un escenario de prueba es alto|

### Playwright
|Pros|Contras|
|-------------|----------|
|* Se encuentra documentación en la red| * Los eventos que se pueden usar a los elementos muchas veces son inconsistentes, funcionan en unas ocasiones y en otras no|
|* La velocidad de ejecución de los escenarios es alta| * No utiliza un lenguaje natural|
|* Genera capturas de pantalla de los eventos realizados| |
|* Es compatible con múltiples navegadores| |
|* Brinda un reporte muy detallado de la ejecución de las pruebas |  |
|* Facil instalación |  |
|* Se pueden usar JS y TS como lenguajes |  |

### Resemble.js
|Pros|Contras|
|-------------|----------|
| * Utiliza un lenguaje sencillo como javascript| * La ejecución de la comparación es lenta|
| * Detecta diferencias mínimas | * Cuando las imagenes son idénticas, genera una imagen de resultado donde no se identifica si hubo cambio o no|
| * Permite integrarse con diferentes herramientas de pruebas | * El resultado genera falsos negativos en algunas ocasiones|
| * Su configuración es sencilla ||
| * Permite hacer comparaciones masivas ||


### Backstop.js
|Pros|Contras|
|-------------|----------|
|* Genera automáticamente el reporte en HTML de la comparación de las imágenes y la diferencia entre ambas |* La configuración del archivo que se ejecuta para iniciar las pruebas de regresión es compleja y toma mucho tiempo |
|* La ejecución de las comparaciones es rápida|* Poca documentación de la herramienta en la web, es poco usada|
|* Permite ejecutar múltiples análisis de imágenes al mismo tiempo ||
|* Permite configurar la sensibilidad de las pruebas ||
|* En el archivo de configuración se pueden agregar comportamientos a las pruebas para que antes de tomar los screenshots interactúen con la página web  ||
