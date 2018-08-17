![Loop Habit Tracker](https://github.com/iSoron/uhabits/raw/dev/screenshots/thumbs/uhabits1.png)
![Loop Habit Tracker](https://github.com/iSoron/uhabits/raw/dev/screenshots/thumbs/uhabits3.png)

### Descripción

Loop habit tracker es una aplicación Android que permite al usuario crear una lista de metas que a largo plazo se quieren convertir en hábitos. Mediante la aplicación se puede llevar un historial diario del cumplimiento de cada meta al igual que observar estadísticas relacionadas al cumplimiento de las mismas. 

Ademas de la interfaz principal Loop habit tracker cuenta con diferentes widgets que pueden ser agregados a la pantalla principal del smartphone.

Código fuente: [Link](https://github.com/iSoron/uhabits) 

### Arquitectura

La aplicación esta desarrollada en Kotlin 1.2.41. haciendo uso del patron arquitectónico MVC. Se utiliza SQLite como base de datos dentro del teléfono y un servidor con el cual se hace Sync por medio de sockets. Se necesitan los siguientes permisos:

* android.permission.VIBRATE
* android.permission.RECEIVE_BOOT_COMPLETED
* android.permission.INTERNET
* android.permission.ACCESS_NETWORK_STATE

### Funcionalidades

* Crear un nuevo hábito.
* Cambiar estado de hábito a completado para el dia actual o un dia futuro.
* Ver score de un hábito.
* Ver historial de un hábito por mes, semana, cuarto de año y año completo.
* Editar estado de un hábito para un día pasado especifico.
* Ver cual es el mayor numero de días completados seguidos. (Best streak)
* Ver la frecuencia de un hábito en un mes.
* Editar información básica de un hábito (Nombre, pregunta, etc).
* Compartir un hábito especifico en redes sociales (Archivo Zip).
* Eliminar un hábito.
* Ordenar lista de hábitos.
* Esconder hábitos archivados o completados.
* Exportar backup de los hábitos como Zip o CSV.
* Importar datos de un backup.
* Reparar base de datos.
* Ver información asociada a la aplicación