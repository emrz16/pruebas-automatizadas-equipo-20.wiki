## Video:

https://uniandes-my.sharepoint.com/:v:/g/personal/m_guapacha_uniandes_edu_co/EdzREhZfBc9IjfwBlPuff_IBE40qF2NAXRy9vBsd8cs8NA?e=od4kuP

## Resemble 
### Pro
* La configuración fue sencilla
* El código base fue entendible 
* Nos puede dar unas métricas al realizar las comparaciones por imágenes
 
### Contra 
* Los resultados arrojados pueden ser ambiguos, ya que las imágenes se superponen para visualizar las diferencias.

## Backstop.js 
### Pro
* Ejecución rápida
* Fácil de configurar
* Se pueden hallar diferencias entre imágenes con buena exactitud
 
### Contra 
* El proceso puede variar según la herramienta a utilizar.


## Después de modificar los scripts para realizar los screenshots 
### Cypress- pro
* Se puede ser muy especifico a la hora de tomar los screenshot
### Cypress - contra 
* Si inicialmente de escribir las pruebas no se tiene en cuenta esto, se debe realizar grandes modificaciones de código

### Kraken - Pro
* Automáticamente se toman los screenshot
* Se caracteriza por ser mucho más veloz que cypress, y se puede ejecutar pruebas simultáneamente (Depende del procesador de tu máquina)
### Kraken - contra
* Los screenshot pueden ser muy aleatorios, y repetidos


## Antes de modificar los scripts para realizar los screenshots
* Es rápido a la hora de ejecutar en comparación de cypress. 
* Utiliza como base web drive IO lo que permite realizar búsqueda en internet para ayudarse a resolver situaciones de selectores.
* Los códigos de escenarios de prueba se crean con mayor facilidad que en cypress.
* Los resultados obtenidos son bastante robustos y claros.

## Kraken - Contra

* No se encuentra mucha documentación en la internet.
* No hay documentación de como correr varios archivos .feature
* Su instalación en Windows no es tan intuitiva comparada con Cypress. 
* Su configuración es un poco tediosa. 

## Cypress - Pro

* Crea video de la ejecución de las pruebas, permite saber en que momento falla la prueba, y adicional se puede ver en vivo la ejecución
* Se encuentra documentación en internet con facilidad. 
* Se instala con facilidad en sistemas operativos Windows.
* Se necesitan conocimientos base para la creación del código de los escenarios de prueba.
* Muy cercano al lenguaje JavaScript, lo cual facilita el aprendizaje.


## Cypress - Contra

* Es más lento en comparación de kraken
* El tiempo de respuesta puede no ser tan rápido en el desarrollo de las pruebas.
* La descripción de los errores algunas veces no es clara.