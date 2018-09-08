## Monkey Testing Applications

### Web

#### Prestashop

A esta aplicación web se le realizacon pruebas de Monkey Testing utilizando Gremlin.JS, tal y como estaba solicitado en el taller se realizó la personalización del Gremlin haciendo que solo se hiciera entrada de texto en campos de ingreso(TextArea, TextInput y Number) y clicks, también se le dió prioridad al Gremlin de Clicks sobre el de ingreso de texto.

Un pequeño video de la ejecución de esta prueba se puede observar en 


<a href="http://www.youtube.com/watch?feature=player_embedded&v=MAuD2CqBeDQ
" target="_blank"><img src="http://img.youtube.com/vi/MAuD2CqBeDQ/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="440" height="320" border="10" /></a>

### Móvil

Para las aplicaciones móviles se realizaron pruebas de monkey testing haciendo uso de el SDK de android descargado gracias a Android Studio al igual que adb. Las pruebas se realizaron en un Nexus 5 con Android Oreo. Para iniciar la maquina virtual se corrió el siguiente comando en la ruta  ***~/Library/Android/sdk/tools***:

````
./emulator -avd NOMBRE_VIRTUAL_DEVICE
````

Y para ver los nombres de virtual devices disponibles se corrió el siguiente comando:

````
./emulator -list-avds
````
#### Calendula

Para iniciar las pruebas sobre la aplicación Calendula con 10000 eventos se corrió el siguiente comando:

````
adb shell monkey -p es.usc.citius.servando.calendula -v 10000
````

Un video de ejemplo de la ejecución de las pruebas sobre la aplicación se muestra a continuación:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=RUPkAGgR0y8
" target="_blank"><img src="http://img.youtube.com/vi/RUPkAGgR0y8/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="440" height="320" border="10" /></a>

#### Loop Habit Tracker

Para iniciar las pruebas sobre la aplicación Loop Habit Tracker con 10000 eventos se corrió el siguiente comando:

````
adb shell monkey -p org.isoron.uhabits -v 10000
````

Un video de ejemplo de la ejecución de las pruebas sobre la aplicación se muestra a continuación:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=YuVDI5jFGcM
" target="_blank"><img src="http://img.youtube.com/vi/YuVDI5jFGcM/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="440" height="320" border="10" /></a>
