## Semana 1

Durante la semana 1 se realizáron las siguientes actividades:

* Se formó el grupo de trabajo.
* Se creó el repositorio en Github.
* Se creó la el home de la Wiki.
* Se escogieron las aplicaciones a probar durante el semestre.

## Semana 2

En la semana 2 se realizo el micro-sprint 1 en el que se planeó la estrategia de pruebas decidiendo hacer pruebas de sistema para la funcionalidad de las aplicaciones. Así mismo para cada aplicación se hizo pruebas exploratorias.

## Semana 3

El primer día de la semana el equipo decidió realizar el taller 2 de manera individual para capacitarse sobre las herramientas sugeridas para pruebas "end to end".  La estrategia del equipo se orienta hacia la ejecución de pruebas a nivel de sistema sobre la aplicación web PrestaShop, para lo cual se decide realizar primero pruebas exploratorias para conocer las funcionalidades de la aplicación; con este fin cada miembro del equipo inicia la instalación de la aplicación en sus equipos.  La versión instalada de prestashop es la 1.7.4.2.

## Semana 4

El equipo se reunió el dia 28 de agosto para coordinar cual va ser la estructura de la aplicación. Se decidió utilizar una pagina web en la que el usuario pueda subir un archivo javascript con sus pruebas personalizadas y la plataforma las ejecuta por debajo haciendo uso de Cypress para luego mostrarle al usuario un reporte con los resultados. Se pensó utilizar mocha como generador de estos reportes de cypress.  

El día jueves de esta semana escogimos utilizar Nightwatch como alternativa a Cypress ya que esta permite correr los E2E tests de forma headless y paralela por medio de varios browsers, mientras que Cypress solo permite un browser a la vez. Por otro lado escogimos mocha y mochaawesome como reporter generando htmls de resultados para set de pruebas en cada browser (Chrome, Firefox, Safari, Edge)

## Semana 5

Para esta semana se realizaron pruebas del tipo random para las aplicaciones móviles y las web. Por otro a partir de la retroalimentación recibida en la semana 4 procedimos a empezar a implementar contenedoras de docker en la que podamos correr las pruebas E2E. Logramos crear una contenedora de docker que tuviera en su ambiente Cypress y chrome instalado al igual que una archivo de pruebas que se ejecuta al ser creada. 

## Semana 6

Esta semana realizamos BDD Testing para las aplicaciones móviles y web haciendo uso de calabash y cucumber. Por otro lado continuamos con nuestro desarrollo con docker haciendo una contenedora en la que podemos desplegar pruebas E2E con Nightwatch. Usamos Nightwatch ya que como decidimos en la semana 2, vamos utilizar este framework ya que nos facilita correr pruebas en diferentes browsers.

## Semana 7

Esta semana realizamos el montaje de más contenedores de dockers usando webdriver para BDT, Random Testing y E2E para aplicaciones web. Por otro lado hubo bastantes problemas al intentar correr emuladores de android en docker lo cual llevo a que no se pudiera a cumplir en la totalidad con los objetivos propuestos para plataformas moviles, uno de los problemas es que las imagenes pesan más de 1 GB lo cual lleva a que probar sea demasiado demorado y se pierda bastante tiempo en imagenes que no funcionan. Sin embargo, desplegando los dockers en las maquinas virtuales de la universidad y probando se pudo aprovechar el ancho de banda para poder correr pruebas monkey testing en una contenedora de docker.

## Semana 8

Esta semana se realizo más pruebas sobre la imagen de docker tracer0tong/android-emulator para poder desplegar un emulador de android dentro de un contenedor y poder correr monkey testing. Así mismo dentro del feedback recibido en clase por la entrega del sprint se propone entonces complementar las contenedoras que se tienen actualmente con reporteros para webdriver dado que la idea que se tenia anteriormente de guardar los logs de la consola de nuestra aplicación en nodejs en MongoDB para luego mostrarla en un HTML personalizado no fue posible dado que estos logs muchas veces no representan de buena manera el resultado de las pruebas.

## Semana 9

Esta semana agregamos pruebas de generación de datos utilizando Mockaroo y Webdriverio a una contenedora de docker. Por otro lado pudimos implementar noVNC para complementar la contenedora de docker para random testing en android y así poder ver la ejecución de la prueba en tiempo real.

## Semana 10

Esta semana se sustento el Sprint 3 en el cual se realizo la demostración del avance de la semana que fue poder correr calabash-android en una contenedora de docker para correr pruebas de tipo BDT haciendo uso noVNC para verificar visualmente que si se están ejecutando las pruebas correctamente.

## Semana 11

Esta semana se estuvo revisando como implementar de forma correcta mutation testing sobre las aplicaciones utilizadas en la herramienta de pruebas sin embargo no hubo éxito dado que stryker no funciono correctamente con pruebas que tienen como test runner karma.

## Semana 12

Para esta semana se reformo la forma en que se corren las pruebas, ahora se tiene que hacer uso de un archivo JSON donde se encuentra la configuración sobre que tipo de pruebas correr. También se habilito la opción de correr varias pruebas seguidas una vez especificadas en el JSON. Finalmente se realizo un generador VRT que crea un archivo html con la plantilla que va a tener el reporte VRT.

## Semana 13

Esta semana se agrego mutation testing para aplicaciones móviles con MutAPK a una contenedora de docker y luego a la herramienta de pruebas. Así mismo se empezó a hacer uso de MongoDB para guardar un historial de las ejecuciones realizadas por el usuario al igual que el estado de la misma, una vez completada la ejecución se procede a mover todos los reportes generados a una sola carpeta unificada para cada ejecución dentro de la carpeta /reports pensando a futuro unificar donde estos reportes se van a mostrar en un solo index.html.