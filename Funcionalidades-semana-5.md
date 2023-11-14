Integrantes:

Nombre | Correo
-- | --
Juan Camilo Villada Peñaranda | j.villadap@uniandes.edu.co
Carlos Andres Tiguaque Tocora | c.tiguaque@uniandes.edu.co

Nombre	Correo
Juan Camilo Villada Peñaranda	[j.villadap@uniandes.edu.co](mailto:j.villadap@uniandes.edu.co)
Carlos Andres Tiguaque Tocora	[c.tiguaque@uniandes.edu.co](mailto:c.tiguaque@uniandes.edu.co)

### Funcionalidades a probar 

|Funcionalidad|Escenarios|
|-------------|----------|
|Credenciales <br> o Iniciar sesión| 1 |
|Posts <br> o Ver todos los posts o Ver un post <br> o Crear un post <br> o Editar un post <br> o Eliminar un post| 4 |
|Páginas <br> o Ver todas las páginas o Ver una página <br> o Crear una página <br> o Editar una página <br> o Eliminar uns página| 4 |
|Tags <br> o Ver todos los tags o Ver un tag <br> o Crear un tag <br> o Editar un tag <br> o Eliminar un tag| 3 |
|Propiedades Blog <br> o Configuraciones del Blog| 1 |
|Miembros <br> o Crear miembros <br> o Eliminar miembros|2|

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