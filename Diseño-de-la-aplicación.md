# DIAGRAMA DE CONTEXTO FUNCIONAL

![](https://image.ibb.co/b2b4ip/Modelo-Dominio.png)
https://image.ibb.co/b2b4ip/Modelo-Dominio.png


Con la herramienta TesterInk-Tool los analistas de pruebas podrán crear sus scripts de automatización en archivos JS y registrar sus pruebas en la aplicación especificando entre otros el framework que ejecuta la prueba, el conjunto de servidores Web objetivo para la prueba, el tipo de prueba (Headed o Headless), paralelismo y resolución de la pantalla.    En el momento de configuración de la prueba se instalaran/clonaran las herramientas y navegadores necesarios para su ejecución y al final se consolidarán los resultados generados, exponiendolos para consumo y descarga del analista de pruebas.  La aplicación deberá ser instalada y ejecutada en una ambiente local, por ahora la única restricción es que el sistema operativo debe ser un Linux.

En esta versión inicial la TesterInk-Tool ejecutará pruebas WEB de tipo end to end con Cypress y NightWatch, los navegadores soportados por Cypress serán las versiones disponibles por Chrome, Chromiun y Canary. En el caso de NightWatch los navegadores soportados serán las versiones disponibles por Chrome y Firefox.  Las pruebas registradas no están restringidas a una URL predeterminada, la aplicación objetivo de pruebas es configurada en el script de automatización, lo que permite tener un mayor alcance en las pruebas que pueden realizarse.


***

# DIAGRAMA DE ARQUITECTURA

![](https://i.ibb.co/pnmky7D/Arquitectura-V3.png)
https://i.ibb.co/pnmky7D/Arquitectura-V3.png

*Front*. Componente utilizado para la interface gráfica de la aplicación, en este componente se presentaran la capa visual para registrar, configurar pruebas y consultar resultados.  Tiene dependencia con el TesterInk Core para acceso a datos y el Reporter para consulta de reportes generados.

*TesterInkCore*. Componente que proporciona la capa de acceso a datos y la lógica de negocio para la configuración de las pruebas.  Se comunica con el Aprovisionador para realizar las tareas de instalación de los frameworks de pruebas necesarios y utiliza el TesterInkDB para registro de datos.

*Ejecutor*. Componente encargado de ejecutar las pruebas de registradas.

*Aprovisionar*. Componente encargado de instalar en la maquina los framework de pruebas necesarios y los browser registrados en cada set de automatización.


***

# ESQUEMA EJECUCIÓN FUNCIONAL

![](https://image.ibb.co/c6qGUU/Ejecucion.png)


