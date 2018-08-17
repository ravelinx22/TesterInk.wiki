### Casos de prueba

| Caso de prueba      | Crear una lista de hábitos que exceda el tamaño de la pantalla |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           |   Se crearon 20 hábitos sin error, la aplicación maneja scrolling por lo que no quedan entradas ocultas en la lista. Para crear un hábito el único campo obligatorio es el nombre. |
| Imagen              |                                                               |

| Caso de prueba      | Cambiar estado de hábitos a completado en varios días |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se completaron los hábitos en algunos días sin error. Algunas veces se demora un poco y se muestra una linea de espera demostrando que la aplicación esta trabajando.   |
| Imagen              |                                                               |


| Caso de prueba      | Ver historial de un hábito una vez se haya completado varias días |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos |1 Celular Android, 1 Ingeniero                                                               |
| Resultado           | Se genero el historial correctamente.                  |
| Imagen              |                                                               |

| Caso de prueba      | Eliminar 10 hábitos |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           |  Se eliminaron los hábitos correctamente, cada vez se pregunta al usuario si esta seguro de que quiere eliminar el hábito      |
| Imagen              |                                                               |

| Caso de prueba      | Eliminar y volver a instalar aplicación |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se elimino la aplicación correctamente sin embargo se perdió toda la información que se tenia antes de borrarla, esto dado que no hay un mecanismo para manejo de usuarios.  |
| Imagen              |                                                               |

| Caso de prueba      | Exportar una lista larga de hábitos |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se creo archivo CSV correctamente y se envió por gmail        |
| Imagen              |                                                               |

| Caso de prueba      | Importar una lista larga de hábitos |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se selecciona el archivo Zip sin embargo no se importan los datos en la aplicación |
| Imagen              |                                                               |