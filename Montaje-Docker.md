Se debe descargar e instalar docker en el equipo de pruebas.

https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-16-04-es

Una vez instalado y configurado el servicio instalar docker-compose

> sudo apt install docker-compose

Descargar el repositorio y ubicarse en la carpeta docker

> sudo docker-compose run cypress ./node_modules/.bin/cypress run --browser chrome


NOTA: las versiones de chrome pueden descargarse de la siguiente URL y modificar el archivo dockerfile-cypress

https://www.slimjet.com/chrome/google-chrome-old-version.php
