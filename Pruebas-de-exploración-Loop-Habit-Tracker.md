### Casos de prueba

| Caso de prueba      | Crear una lista de hábitos que exceda el tamaño de la pantalla |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           |   Se crearon 20 hábitos sin error, la aplicación maneja scrolling por lo que no quedan entradas ocultas en la lista. Para crear un hábito el único campo obligatorio es el nombre. |
| Imagen              |<a href="url"><img src="https://image.ibb.co/mQFhoK/Screenshot_20180816_195926.png" align="left" height="450" width="250" ></a> <a href="url"><img src="https://image.ibb.co/dZofaz/Screenshot_20180816_200034.png" align="left" height="450" width="250" ></a> |

| Caso de prueba      | Cambiar estado de hábitos a completado en varios días |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se completaron los hábitos en algunos días sin error. Algunas veces se demora un poco y se muestra una linea de espera demostrando que la aplicación esta trabajando.   |
| Imagen              | <a href="url"><img src="https://image.ibb.co/jP6Bhe/Screenshot_20180816_200526.png" align="left" height="450" width="250" ></a> |


| Caso de prueba      | Ver historial de un hábito una vez se haya completado varias días |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos |1 Celular Android, 1 Ingeniero                                                               |
| Resultado           | Se genero el historial correctamente.                  |
| Imagen              | <a href="url"><img src="https://image.ibb.co/mjahoK/Screenshot_20180816_200942.png" align="left" height="450" width="250" ></a>  |

| Caso de prueba      | Eliminar 10 hábitos |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           |  Se eliminaron los hábitos correctamente, cada vez se pregunta al usuario si esta seguro de que quiere eliminar el hábito      |
| Imagen              | <a href="url"><img src="https://image.ibb.co/fak42e/Screenshot_20180816_201144.png" align="left" height="450" width="250" ></a>  |

| Caso de prueba      | Eliminar y volver a instalar aplicación |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se elimino la aplicación correctamente sin embargo se perdió toda la información que se tenia antes de borrarla, esto dado que no hay un mecanismo para manejo de usuarios.  |
| Imagen              | <a href="url"><img src="https://image.ibb.co/dXd2oK/Screenshot_20180816_201301.png" align="left" height="450" width="250" ></a> <a href="url"><img src="https://image.ibb.co/bLO2oK/Screenshot_20180816_201423.png" align="left" height="450" width="250" ></a>    |

| Caso de prueba      | Exportar una lista larga de hábitos |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se creo archivo Zip correctamente y se envió por gmail        |
| Imagen              | <a href="url"><img src="https://image.ibb.co/m1UmFz/Screenshot_20180816_203412.png" align="left" height="450" width="250" ></a>  |

| Caso de prueba      | Importar una lista larga de hábitos |
|---------------------|---------------------------------------------------------------|
| Recursos requeridos | 1 Celular Android, 1 Ingeniero                                                              |
| Resultado           | Se selecciona el archivo Zip sin embargo no se importan los datos en la aplicación |
| Imagen              | <a href="url"><img src="https://image.ibb.co/dq3faz/Screenshot_20180816_203920.png" align="left" height="450" width="250" ></a>  <a href="url"><img src="https://image.ibb.co/d7wYvz/Screenshot_20180816_203717.png" align="left" height="450" width="250" ></a> |