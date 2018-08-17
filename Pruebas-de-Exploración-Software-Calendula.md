## Pruebas de exploración Calendula

**Calendula** es una aplicación movil creada para brindar al usuario la posibilidad de gestionar y calendarizar el suministro de medicamentos farmaceuticos, permite configurar diferentes usuarios, la gestión de horarios, administra los medicamentos recetados con control de inventario, genera eventos de notificación para la toma del medicamento y permite descargar una base de datos de medicamentos para facilitar la carga del botiquin.


### Arquitectura y tipo de aplicación

Es una aplicación movil desarrollada para Android, la preparación del ambiente contituyo en la descarga del codigo fuente y la exploracion visual de sus componentes.  Para preparar el ambiente se realizo la descarga y configuración de las siguientes herramientas:

* Android Studio IDE
* Android SDK Tools and Android SDK Platform-tools
* Android SDK Build-Tools 26.0.2.
* Android 7.1 (API Level 25) SDK Platform.
* Android Support Repository
* gradlew
* JDK 8

Para el momento de la elaboracion de esta entrega se presentaron inconvenientes en la configuración de la maquina virtua y el IDE debido a falta de capacidad de almacenamiento de la maquina virtual.

### Motivadores Funcionalidades

1. **Pacientes.** Calendula permite gestionar la medicacion de varios pacientes, con su propio botiquin, rutinas y pautas.  Unificando y visualizando en la pantalla principal las dosis pendientes para cada paciente.
2. **Botiquin.**  Control de todos los medicamentos y acceso ágil a sus prospectos en la Agencia Española de Medicamentos.
3. **Rutinas.**  Configuración de momentos del dia en que habitualmente se debe tomar algún medicamento. Agrupando todas las tomas en un unico aviso.
4. **Pautas.** Definición de un calendario de tomas usando el editor de pautas.
5. **Recordatorios.** Calendula recuerda todas las tomas configuradas, utiliza repeticiones cuando no se confirma el recordatorio.

Se encuentra pendiente la configuración de la línea base de herramientas para aumentar las pruebas de exploración de la aplicación.

### Casos de prueba 

https://www.dropbox.com/s/2haehskgcestt45/ExploracionCalendula.pdf?dl=0
