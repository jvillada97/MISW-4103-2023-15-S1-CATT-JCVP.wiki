Integrantes:


Nombre | Correo
-- | --
Juan Camilo Villada Peñaranda | j.villadap@uniandes.edu.co
Carlos Andres Tiguaque Tocora | c.tiguaque@uniandes.edu.co


### Escenarios semana 7

| POOL DE DATOS A-PRIORI |
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Kraken|Playwright|
|-|----------------|--------------|------------|------|----------|
|1|Ingresar correo incorrecto y contraseña vacía| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X||
|2|Ingresar correo vacío y contraseña vacía| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X||
|3|Ingresar correo incorrecto y contraseña incorrecta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X||
|4|Ingresar correo vacío y contraseña incorrecta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X||
|5|Ingresar correo correcto y contraseña incorrecta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que no permita ingresar|X||
|6|Ingresar correo correcto y contraseña correcta| Credenciales. | Se ingresan datos obtenidos del archivo datos.csv y se da click en Sign in esperando como resultado que permita ingresar|X||

| POOL DE DATOS (PSEUDO) ALEATORIO DINÁMICO|
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Kraken|Playwright|
|-|----------------|--------------|------------|------|----------|
|1|Publicar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/post.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista el post cargado <br> * Se crea el post con la información cargada <br> * Se carga la lista de post <br> * Se valida que el post se creó correctamente. |X||
|2|Editar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/post.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que exista el post creado anteriormente <br> * Se modifica el titulo del post <br> * Se carga la lista de post <br> * Se valida que el post se modificó correctamente. |X||
|3|Eliminar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista el post creado con el Pool de datos aleatorio dinámico <br> * Se elimina el post <br> * Se carga la lista de post <br> * Se valida que el post se eliminó correctamente.|X||
|4|Publicar Página.|Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/page.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista la página cargada <br> * Se crea la página con la información cargada <br> * Se carga la lista de páginas <br> * Se valida que la página se creó correctamente. |X||
|5|Editar Página.|Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/page.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que exista la página creada anteriormente <br> * Se modifica el titulo de la página <br> * Se carga la lista de páginas <br> * Se valida que la página se modificó correctamente. |X||
|6|Eliminar Página.|Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista la página creada con el Pool de datos aleatorio dinámico <br> * Se elimina la página <br> * Se carga la lista de páginas <br> * Se valida que la página se eliminó correctamente.|X||
|7|Crear Tag.|Tags.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/tag.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista el tag cargado <br> * Se crea el tag con la información cargada <br> * Se carga la lista de tag <br> * Se valida que el tag se creó correctamente. |X||
|8|Editar Tag.|Tags.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/tag.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que exista el tag creado anteriormente <br> * Se modifica el tag <br> * Se carga la lista de tag <br> * Se valida que el tag se modificó correctamente. |X||
|9|Eliminar Tag.|Tags.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista el tag creado con el Pool de datos aleatorio dinámico <br> * Se elimina el tag <br> * Se carga la lista de tag <br> * Se valida que el tag se eliminó correctamente.|X||
|10|Despublicar Post.|Post.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/post.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista el post <br> * Se crea el post <br> * Se carga la lista de post <br> * Se valida que el post se creó y publicó correctamente <br> * Se despublica el Post <br> * Se valida que el Post quedó en draf|X||
|11|Despublicar Pagina. |Páginas.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se cargan datos de https://my.api.mockaroo.com/page.json?key=20041390 <br> * Se selecciona uno de los datos cargados <br> * Se valida que no exista la página <br> * Se crea la página <br> * Se carga la lista de páginas <br> * Se valida que la página se creó y publicó correctamente <br> * Se despublica la página <br> * Se valida que la página quedó en draf|X||

| ESCENARIO ALEATORIO|
|----------------------------------------------------------------|

|#|Nombre Escenario| Funcionalidad| Descripción|Kraken|Playwright|
|-|----------------|--------------|------------|------|----------|
|1|Crear Miembro.|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se genera un nombre, un correo y un texto aleatorio con ayuda de faker <br> * Se valida que no exista el miembro <br> * Se crea el miembro <br> * Se carga la lista de miembros <br> * Se valida que el miembro se creó correctamente. |X||
|2|Eliminar Miembro.|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se valida que exista el miembro con nombre aleatorio generado con faker <br> * Se elimina el miembro <br> * Se carga la lista de miembro <br> * Se valida que el miembro se eliminó correctamente. |X||
|3|Cambiar password con 1 caracter|Credenciales. ||X||
|4|Cambiar password con 9 caracter|Credenciales. ||X||
|5|Cambiar password con 10 caracteres|Credenciales. ||X||
|6|Cambiar perfil con datos obligatorios vacíos|Credenciales. ||X||
|7|Cambiar perfil con datos obligatorios superando limite de caracteres|Credenciales. ||X||
|8|Cambiar perfil con datos obligatorios al máximo de caracteres|Credenciales. ||X||
|9|Cambiar password con 3000 caracteres|Credenciales. ||X||
|10|Realizar multiples logueos fallidos y uno exitoso|Credenciales. ||X||
|11|Editar nombre blog|Propiedades Blog. ||X||
|12|Crear Miembro Superando máximo de caracteres.|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se genera un nombre, un correo y un texto aleatorio con ayuda de faker superando en 1 caracter el máximo permitido (Pruebas de borde o frontera) <br> * Se valida que no exista el miembro <br> * Se ingresan los datos del miembro <br> * Se valida que genera error indicando que superó el máximo de caracteres de cada uno de los campos. |X||
|13|Crear Miembro al máximo de caracteres permitidos|Miembros.|En este escenario se realizan los siguientes pasos: <br> *  Se ingresa correctamente a GHOST <br> * Se genera un nombre, un correo y un texto aleatorio con ayuda de faker con el máximo de caracteres permitidos (Pruebas de borde o frontera positivo)<br> * Se valida que no exista el miembro <br> * Se crea el miembro <br> * Se carga la lista de miembros <br> * Se valida que el miembro se creó correctamente. |X||
