Integrantes:


Nombre | Correo
-- | --
Juan Camilo Villada Peñaranda | j.villadap@uniandes.edu.co
Carlos Andres Tiguaque Tocora | c.tiguaque@uniandes.edu.co


### Escenarios semana 7

Para esta semana se utilizaron 3 estrategias para la generación de pruebas con técnicas de generación de datos, en primer lugar la que se usó para semanas anteriores, que es totalmente aleatoria. Para esta se usó la dependencia faker. Para la segunda técnica, generación de datos a priori, se usó Mockaroo, en donde se crearon "schemas" de datos que luego serían descargados en formato JSON y CSV y usados en los diferentes escenarios de prueba. Para la última estrategia se utilizó también Mockaroo en donde se crearon un total de 4 API's y se hacen llamados directamente a estas para obtener datos dentro de los escenarios de prueba pseudo-aleatorios.    

#### KRAKEN

| POOL DE DATOS A-PRIORI |
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Kraken|
|-|----------------|--------------|------------|------|
|1|Ingresar correo incorrecto y contraseña vacía| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X|
|2|Ingresar correo vacío y contraseña vacía| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X|
|3|Ingresar correo incorrecto y contraseña incorrecta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X|
|4|Ingresar correo vacío y contraseña incorrecta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X|
|5|Ingresar correo correcto y contraseña incorrecta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X|
|6|Ingresar correo correcto y contraseña correcta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que permita ingresar|X|

| POOL DE DATOS (PSEUDO) ALEATORIO DINÁMICO|
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Kraken|
|-|----------------|--------------|------------|------|
|1|Publicar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/post.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista el post cargado <br> * Se crea el post con la información cargada <br> * Se carga la lista de post <br> * Se valida que el post se creó correctamente. |X||
|2|Editar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/post.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que exista el post creado anteriormente <br> * Se modifica el titulo del post <br> * Se carga la lista de post <br> * Se valida que el post se modificó correctamente. |X|
|3|Eliminar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista el post creado con el Pool de datos aleatorio dinámico <br> * Se elimina el post <br> * Se carga la lista de post <br> * Se valida que el post se eliminó correctamente.|X|
|4|Publicar Página.|Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/page.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista la página cargada <br> * Se crea la página con la información cargada <br> * Se carga la lista de páginas <br> * Se valida que la página se creó correctamente. |X||
|5|Editar Página.|Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/page.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que exista la página creada anteriormente <br> * Se modifica el titulo de la página <br> * Se carga la lista de páginas <br> * Se valida que la página se modificó correctamente. |X|
|6|Eliminar Página.|Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista la página creada con el Pool de datos aleatorio dinámico <br> * Se elimina la página <br> * Se carga la lista de páginas <br> * Se valida que la página se eliminó correctamente.|X||
|7|Crear Tag.|Tags.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/tag.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista el tag cargado <br> * Se crea el tag con la información cargada <br> * Se carga la lista de tag <br> * Se valida que el tag se creó correctamente. |X||
|8|Editar Tag.|Tags.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/tag.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que exista el tag creado anteriormente <br> * Se modifica el tag <br> * Se carga la lista de tag <br> * Se valida que el tag se modificó correctamente. |X|
|9|Eliminar Tag.|Tags.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista el tag creado con el Pool de datos aleatorio dinámico <br> * Se elimina el tag <br> * Se carga la lista de tag <br> * Se valida que el tag se eliminó correctamente.|X|
|10|Despublicar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/post.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista el post <br> * Se crea el post <br> * Se carga la lista de post <br> * Se valida que el post se creó y publicó correctamente <br> * Se despublica el Post <br> * Se valida que el Post quedó en draf|X|
|11|Despublicar Pagina. |Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/page.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista la página <br> * Se crea la página <br> * Se carga la lista de páginas <br> * Se valida que la página se creó y publicó correctamente <br> * Se despublica la página <br> * Se valida que la página quedó en draf|X|

| ESCENARIO ALEATORIO|
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Kraken|
|-|----------------|--------------|------------|------|
|1|Crear Miembro.|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se genera un nombre, un correo y un texto aleatorio con ayuda de faker <br> * Se valida que no exista el miembro <br> * Se crea el miembro <br> * Se carga la lista de miembros <br> * Se valida que el miembro se creó correctamente. |X|
|2|Eliminar Miembro.|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista el miembro con nombre aleatorio generado con faker <br> * Se elimina el miembro <br> * Se carga la lista de miembro <br> * Se valida que el miembro se eliminó correctamente. |X|
|3|Cambiar password con 1 caracter|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil <br> * Se genera con ayuda de faker una contraseña de 1 caracter <br> * Se ingresa la contraseña anterior y la nueva <br> * Se intenta cambiar la contraseña <br> * Se valida que genera error.|X|
|4|Cambiar password con 9 caracter|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil <br> * Se genera con ayuda de faker una contraseña de 9 caracteres (Prueba de borde o frontera negativa) <br> * Se ingresa la contraseña anterior y la nueva <br> * Se intenta cambiar la contraseña <br> * Se valida que genera error|X|
|5|Cambiar password con 10 caracteres|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil<br> * Se genera con ayuda de faker una contraseña de 10 caracteres (Prueba de borde o frontera positiva) <br> * Se ingresa la contraseña anterior y la nueva <br> * Se intenta cambiar la contraseña <br> * Se valida que cambió correctamente|X|
|6|Cambiar perfil con datos obligatorios vacíos|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil<br> * Se generan con ayuda de faker datos no obligatorios aleatorios <br> * Se dejan en blanco los datos obligatorios <br> * Se intenta cambiar el perfil <br> * Se valida que se presenta error|X|
|7|Cambiar perfil con datos obligatorios superando limite de caracteres|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil<br> * Se generan con ayuda de faker datos no obligatorios aleatorios y datos obligatorios superando el limite de caracteres permitidos (Prueba de borde o frontera negativo) <br> * Se intenta cambiar el perfil <br> * Se valida que se presenta error|X|
|8|Cambiar perfil con datos obligatorios al máximo de caracteres|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil <br> * Se generan con ayuda de faker datos no obligatorios aleatorios y datos obligatorios al limite de caracteres permitidos (Prueba de borde o frontera positivo) <br> * Se intenta cambiar el perfil <br> * Se valida que cambió correctamente|X|
|9|Cambiar password con 3000 caracteres|Credenciales. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa al perfil <br> * Se genera con ayuda de faker una contraseña de 3000 caracteres tratando de generar error por límite de caracteres <br> * Se ingresa la contraseña anterior y la nueva <br> * Se intenta cambiar la contraseña <br> * Se valida que cambió correctamente|X|
|10|Realizar multiples logueos fallidos y uno exitoso|Credenciales. | En este escenario se realizan los siguientes pasos: <br> * Se realizan 5 intentos de ingresar al sistema con datos aleatorios generados con faker <br> * en el intento 6 se ingresan datos correctos <br> * Se ingresa correctamente al sistema <br> * Se cierra sesión <br> * Se intenta ingresar nuevamente con contraseña aleatoria <br> * Se confirma que no permite ingresar nuevamente |X|
|11|Editar nombre blog|Propiedades Blog. |En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se ingresa a la opción de configuración <br> * Se genera un nombre aleatorio con ayuda de faker <br> * Se cambia el nombre del blog <br> * Se valida que se cambió corectamente.|X|
|12|Crear Miembro Superando máximo de caracteres.|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se genera un nombre, un correo y un texto aleatorio con ayuda de faker superando en 1 caracter el máximo permitido (Pruebas de borde o frontera) <br> * Se valida que no exista el miembro <br> * Se ingresan los datos del miembro <br> * Se valida que genera error indicando que superó el máximo de caracteres de cada uno de los campos. |X|
|13|Crear Miembro al máximo de caracteres permitidos|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se genera un nombre, un correo y un texto aleatorio con ayuda de faker con el máximo de caracteres permitidos (Pruebas de borde o frontera positivo)<br> * Se valida que no exista el miembro <br> * Se crea el miembro <br> * Se carga la lista de miembros <br> * Se valida que el miembro se creó correctamente. |X|

#### PLAYWRIGHT

| POOL DE DATOS A-PRIORI |
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Playwright|
|-|----------------|--------------|------------|------|
|1|Prueba el login con un correo inexistente|Credenciales|Se ingresa un correo obtenido del archivo json descargado y se intenta hacer login en la aplicación|x|
|2|Prueba el login con una contraseña incorrecta|Credenciales|Se ingresa una contraseña obtenida del archivo json descargado y se intenta hacr login|x|
|3|Editar el titulo de un post existente con mas de 255 caracteres|Editar post|Se ingresa un texto del archivo json obtenido y se intenta cambiar el titulo del post con dicho texto|x|
|4|Editar el titulo de un post existente con 255 caracteres|Editar post|Se ingresa un texto del archivo json obtenido y se intenta cambiar el titulo del post con dicho texto|x|
|5|Editar el titulo de una pagina existente con mas de 255 caracteres|Editar pagina|Se ingresa un texto del archivo json obtenido y se intenta cambiar el titulo de la pagina con dicho texto|x|
|6|Editar el titulo de una pagina existente con 255 caracteres|Editar pagina|Se ingresa un texto del archivo json obtenido y se intenta cambiar el titulo de la pagina con dicho texto|x|
|7|Editar el titulo de un tag existente con mas de 191 caracteres|Editar tag|Se ingresa un texto del archivo json obtenido y se intenta cambiar el titulo del tag con dicho texto|x|
|8|Editar el titulo de un tag existente con 191 caracteres|Editar tag|Se ingresa un texto del archivo json obtenido y se intenta cambiar el titulo del tag con dicho texto|x|
|9|Editar el "slug" de un tag existente con mas de 191 caracteres|Editar tag|Se ingresa un texto del archivo json obtenido y se intenta cambiar el "slug" del tag con dicho texto|x|
|10|Editar el "slug" de un tag existente con 191 caracteres|Editar tag|Se ingresa un texto del archivo json obtenido y se intenta cambiar el "slug" del tag con dicho texto|x|

| POOL DE DATOS (PSEUDO) ALEATORIO DINÁMICO|
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Playwright|
|-|----------------|--------------|------------|------|
|1|Editar la descripción del tag con mas de 500 caracteres |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar la descripción del slug en el tag |x|
|2|Editar la descripción del tag con 500 caracteres |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar la descripción del slug en el tag |x|
|3|Editar el titulo de la meta data del tag con mas de 300 caracteres |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar el titulo de la meta data del tag |x|
|4|Editar el titulo de la meta data del tag con 300 caracteres |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar el titulo de la meta data del tag |x|
|5|Editar la descripción de la meta data del tag con mas de 500 caracteres |Editar tag|Se ingresa un texto de la api con Mockaroo y se intenta cambiar la descripción de la meta data del tag |x|
|6|Editar la descripción de la meta data del tag con 500 caracteres |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar la descripción de la meta data del tag |x|
|7|Editar la url canonica de la meta data del tag con un texto aleatorio |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar la url canonica de la meta data del tag |x|
|8|Editar la url canonica de la meta data del tag con url valida |Editar tag|Se ingresa un texto obtenido de la api con Mockaroo y se intenta cambiar la url canonica de la meta data del tag |x|
|9|Crear nuevo miembro con una descripcion con mas de 500 caracteres |Crear miembro|Se ingresa un texto obtenido de la api con Mockaroo y se intenta crear miembro añadiendo añadiendo una descripcion con el texto del json |x|
|10|Crear nuevo miembro con una descripcion con  500 caracteres |Crear miembro|Se ingresa un texto obtenido de la api con Mockaroo y se intenta crear miembro añadiendo añadiendo una descripcion con el texto del json |x|


| ESCENARIO ALEATORIO|
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Playwright|
|-|----------------|--------------|------------|------|
|1|Crear un post y verificar su correcta creación añadiendo un texto aleatorio|Crear post|Se ingresa un texto obtenido aleatoriamente con faker y se intenta crear un post|x|
|2|Editar un post existente y verificar su correcta edición con un texto aleatorio|Editar post|Se ingresa un texto obtenido aleatoriamente con faker y se intenta editar un post|x|
|3|Eliminar un post existente y verificar su correcta eliminación|Eliminar post|Elimina el post creado usado con el texto aleatorio con faker|x|
|4|Crear una pagina y verificar su correcta creación añadiendo un texto aleatorio|Crear pagina|Se ingresa un texto obtenido aleatoriamente con faker y se intenta crear una pagina|x|
|5|Editar una pagina existente y verificar su correcta edición con un texto aleatorio|Editar pagina|Se ingresa un texto obtenido aleatoriamente con faker y se intenta editar una pagina|x|
|6|Eliminar una pagina existente y verificar su correcta eliminación|Eliminar pagina|Elimina la pagina creada usada con el texto aleatorio con faker|x|
|7|Crear un tag y verificar su correcta creación añadiendo un texto aleatorio|Crear tag|Se ingresa un texto obtenido aleatoriamente con faker y se intenta crear un tag|x|
|8|Editar un tag existente y verificar su correcta edición con un texto aleatorio|Editar tag|Se ingresa un texto obtenido aleatoriamente con faker y se intenta editar un tag|x|
|9|Eliminar un tag existente y verificar su correcta eliminación|Eliminar tag|Elimina el tag creado usado con el texto aleatorio con faker|x|
|10|Prueba el login con correo y contraseña validos|Credenciales|Se intenta hacer login a ghost con las credenciales|x|

