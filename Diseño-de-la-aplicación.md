# DIAGRAMA DE CONTEXTO FUNCIONAL

![](https://image.ibb.co/cDNSL9/Marketing_Funnel.png)

Con la herramienta TesterInk-Tool los analistas de pruebas podrán crear sus scripts de automatización en archivos JS y registrar sus pruebas en la aplicación especificando entre otros el framework que ejecuta la prueba, el conjunto de servidores Web objetivo para la prueba, el tipo de prueba (Headed o Headless), paralelismo y resolución de la pantalla.    En el momento de configuración de la prueba se instalaran/clonaran las herramientas y navegadores necesarios para su ejecución y al final se consolidarán los resultados generados, exponiendolos para consumo y descarga del analista de pruebas.  La aplicación deberá ser instalada y ejecutada en una ambiente local, por ahora la única restricción es que el sistema operativo debe ser un Linux.

En esta versión inicial la TesterInk-Tool ejecutará pruebas WEB de tipo end to end con Cypress y NightWatch, los navegadores soportados por Cypress serán las versiones disponibles por Chrome, Chromiun y Canary. En el caso de NightWatch los navegadores soportados serán las versiones disponibles por Chrome y Firefox.  Las pruebas registradas no están restringidas a una URL predeterminada, la aplicación objetivo de pruebas es configurada en el script de automatización, lo que permite tener un mayor alcance en las pruebas que pueden realizarse.


***

# DIAGRAMA DE ARQUITECTURA

![](https://image.ibb.co/bAK0Qz/Untitled_Diagram.png)