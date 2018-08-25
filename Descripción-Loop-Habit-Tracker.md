![Loop Habit Tracker](https://github.com/iSoron/uhabits/raw/dev/screenshots/thumbs/uhabits1.png)
![Loop Habit Tracker](https://github.com/iSoron/uhabits/raw/dev/screenshots/thumbs/uhabits3.png)

### Descripción

Loop habit tracker es una aplicación Android que permite al usuario crear una lista de metas que a largo plazo se quieren convertir en hábitos. Mediante la aplicación se puede llevar un historial diario del cumplimiento de cada meta al igual que observar estadísticas relacionadas al cumplimiento de las mismas. 

Ademas de la interfaz principal Loop habit tracker cuenta con diferentes widgets que pueden ser agregados a la pantalla principal del smartphone.

Código fuente: [Link](https://github.com/iSoron/uhabits) 

### Arquitectura y tipo de aplicación

La aplicación esta desarrollada en Kotlin 1.2.41. haciendo uso del patron arquitectónico MVC. Se utiliza SQLite como base de datos dentro del teléfono y un servidor con el cual se hace Sync por medio de sockets. Se necesitan los siguientes permisos:

* android.permission.VIBRATE
* android.permission.RECEIVE_BOOT_COMPLETED
* android.permission.INTERNET
* android.permission.ACCESS_NETWORK_STATE

La instalación se realizo haciendo uso de las siguientes herramientas:

* Android Studio IDE
* Android SDK Tools and Android SDK Platform-tools
* Android SDK Build-Tools
* Android Support Repository
* JDK 8

### Motivadores Funcionalidades

1. Crear un nuevo hábito.
2. Cambiar estado de hábito a completado para el dia actual o un dia futuro.
3. Ver score de un hábito.
4. Ver historial de un hábito por mes, semana, cuarto de año y año completo.
5. Editar estado de un hábito para un día pasado especifico.
6. Ver cual es el mayor numero de días completados seguidos. (Best streak)
7. Ver la frecuencia de un hábito en un mes.
8. Editar información básica de un hábito (Nombre, pregunta, etc).
9. Compartir un hábito especifico en redes sociales (Archivo Zip).
10. Eliminar un hábito.
11. Ordenar lista de hábitos.
12. Esconder hábitos archivados o completados.
13. Exportar backup de los hábitos como Zip o CSV.
14. Importar datos de un backup.
15. Reparar base de datos.
16. Ver información asociada a la aplicación

### Casos de prueba

[[Pruebas de exploración Loop Habit Tracker]]
