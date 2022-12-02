## Escenarios
Se seleccionaron 20 escenarios para realizar pruebas tanto con Kraken como con Cypress
|Id Escenario| Funcionalidad | Escenario | Tipo de Escenario |
|-| ------------- | ------------- | ------------- |
|1| Crear Página | **Crear una pagina con un titulo mayor a 255 caracteres:** Realizar login de la aplicación, clic en la opción del menú de la izquierda, Page, luego en el botón new Page, ingresar un titulo de página con más de 255 caracteres, ingresar un contenido del cuerpo correcto y publicar, esperar a que salga el mensaje de validación | Negativo|
|2| Crear Página | **Crear una pagina con un titulo y contenido valido de forma exitosa:** Realizar login de la aplicación, clic en la opción del menú de la izquierda, Page, luego en el botón new Page, ingresar un titulo de página correcto, ingresar un contenido del cuerpo correcto y publicar, clic en el botón continuar publicando y final review  | Positivo|
|3| Crear Página | **Crear página con titulo y cuerpo contenido correcto adjuntando imagen con extensión correcta:** Realizar login de la aplicación, clic en la opción del menú de la izquierda, Page, luego en el botón new Page, ingresar un titulo de página correcto, ingresar un contenido del cuerpo correcto y adjuntar imagen con extensión correcta y publicar, clic en el botón continuar publicando y final review | Positivo |
|4| Crear Página | **Crear página con titulo y cuerpo contenido correcto adjuntando imagen con extensión incorrecto:**  Realizar login de la aplicación, clic en la opción del menú de la izquierda, Page, luego en el botón new Page, ingresar un titulo de página correcto, ingresar un contenido del cuerpo correcto y adjuntar imagen con extensión incorrecta, se mostrar un mensaje de validación  | Negativo|
|5| Crear Post | **Crear un post con formato de fecha incorrecto:** Realizar login de la aplicación, clic en el menú Post, clic new post, crear titulo y body validos, click en post settings, click en el campo de la hora, digitar 25:00 y mostrar mensaje de validación | Negativo|
|6| Crear Post | **Crear un post con formato de fecha correcto:** Realizar login de la aplicación, clic en el menú Post, clic new post, crear titulo y body validos, click en post settings, click en el campo de la hora, digitar hora valida, click en post settings, click en publicar, click en continuar publicando y final review  | Positivo|
|7| Crear Post | **Crear un post modificando la fecha con una fecha posterior:** Realizar login de la aplicación, clic en el menú Post, clic new post, crear titulo y body validos, click en post settings, click en el campo de la hora, digitar una hora posterior a la actual y mostrar mensaje de validación | Negativo|
|8| Crear Post | **Crear un post modificando la fecha con una fecha pasada:** Realizar login de la aplicación, clic en el menú Post, clic new post, crear titulo y body validos, click en post settings, click en el campo de la hora, digitar una hora anterior a la actual, click en post settings, click en publicar, click en continuar publicando y final review  | Positivo|
|9| Validar Panel Admin|  | |
|10| Validar Panel Admin | | |
|11| Validar Panel Admin |  | |
|12| Validar Panel Admin |  | |
|13| Buscar Miembro |  | |
|14| Buscar Miembro |  | |
|15| Buscar Miembro |  | |
|16| Buscar Miembro |  | |
|17| Validar Login Ghost Admin | **Login con entrada vacía de e-mail:** Iniciar la aplicación, en la entrada de e-mail dejar la entrada vacía, ingresar la contraseña correcta en la entrada de contraseña, click en Sign in, el Login no es exitoso.| Negativo|
|18| Validar Login Ghost Admin | **Login con la contraseña incorrecta:** Iniciar la aplicación, en la entrada de e-mail escribir el correo electrónico correcto, en la entrada de contraseña escribir la contraseña incorrecta, click en Sign in, el Login no es exitoso. | Negativo |
|19| Validar Login Ghost Admin | **Login con formato de e-mail sin dominio:** Iniciar la aplicación, en la entrada de e-mail escribir el correo electrónico sin el dominio, ingresar la contraseña correcta, click en Sign in, el Login no es exitoso. |Negativo |
|20| Validar Login Ghost Admin | **Login con formato de e-mail sin "@":** Iniciar la aplicación, en la entrada de e-mail escribir el correo electrónico sin el "@", ingresar la contraseña correcta, click en Sign in, el Login no es exitoso.  | Negativo |
