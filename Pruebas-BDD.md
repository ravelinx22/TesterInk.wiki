## Behavior Driven Development

### Web

#### Prestashop

Para Prestashop se utilizo Cucumber de forma similar a como se realizo para el Taller, las pruebas y configuracion de Cucumber estan en ***~/TesterInk/Prestashop/BDT/cucumber-webdriverio***


Un video de estar pruebas esta en :

<a href="http://www.youtube.com/watch?feature=player_embedded&v=WiNX7RygvyI
" target="_blank"><img src="http://img.youtube.com/vi/WiNX7RygvyI/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="440" height="320" border="10" /></a>

### Móvil

Para las aplicaciones móviles se realizaron pruebas de BDD haciendo uso de el SDK de android descargado gracias a Android Studio al igual que calabash-android. Las pruebas se realizaron en un Nexus 5 con Android Oreo. Para iniciar la maquina virtual se corrió el siguiente comando en la ruta  ***~/Library/Android/sdk/tools***:

````
./emulator -avd NOMBRE_VIRTUAL_DEVICE
````

Y para ver los nombres de virtual devices disponibles se corrió el siguiente comando:

````
./emulator -list-avds
````

Las versiones que se usaron para realizar las pruebas fueron las siguientes:

* calabash-android: 0.9.5
* Ruby 2.3.1
* Android API 26

#### Calendula

Para Calendula se hicieron pruebas sobre la creación de pacientes y de rutinas en la aplicación al igual que su eliminación. Para iniciar las pruebas sobre la aplicación se tiene que correr el siguiente comando en la carpeta ***~/TesterInk/Calendula/BDT***:

```
calabash-android run ../Calendula.apk
```

Un video de ejemplo de la ejecución de las pruebas sobre la aplicación se muestra a continuación:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=l1oL4XIICwA
" target="_blank"><img src="http://img.youtube.com/vi/l1oL4XIICwA/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="440" height="320" border="10" /></a>

#### Loop Habit Tracker

Para Loop Habit Tracker se hicieron pruebas sobre la creación y modificación de un habito. Para iniciar las pruebas sobre la aplicación se tiene que correr el siguiente comando en la carpeta ***~/TesterInk/LoopHabitTracker/BDT***:

```
calabash-android run ../LoopHabit.apk
```

Un video de ejemplo de la ejecución de las pruebas sobre la aplicación se muestra a continuación:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=l7xOtc1rIfY
" target="_blank"><img src="http://img.youtube.com/vi/l7xOtc1rIfY/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="440" height="320" border="10" /></a>
