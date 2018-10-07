Se debe descargar e instalar docker en el equipo de pruebas.

https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-16-04-es

Una vez instalado y configurado el servicio instalar docker-compose

> sudo apt install docker-compose

Descargar el repositorio y ubicarse en la carpeta docker

> sudo docker-compose run cypress ./node_modules/.bin/cypress run --browser chrome


NOTA: las versiones de chrome pueden descargarse de la siguiente URL y modificar el archivo dockerfile-cypress

https://www.slimjet.com/chrome/google-chrome-old-version.php

## docker-gremlins (Web Random Testing)

Ir a la carpeta **/TesterInk/testerink-tool/docker/docker-gremlins** y hacer build de el contenedor con el comando:

```
docker-compose build gremlins
```

Para correr las pruebas correr el comando:

```
docker-compose run gremlins npm test
```

## docker-bdt (Web BDD Testing)

Ir a la carpeta **/TesterInk/testerink-tool/docker/docker-bdt** y hacer build de el contenedor con el comando:

```
docker-compose build bdt
```

Para correr las pruebas correr el comando:

```
docker-compose run bdt npm test
```

## docker-webdriverio (Web E2E Testing)

Ir a la carpeta **/TesterInk/testerink-tool/docker/docker-webdriverio** y hacer build de el contenedor con el comando:

```
docker-compose build webdriverio
```

### Matriz de pruebas

Para correr las pruebas en chrome 800x600 correr el siguiente comando:

```
docker-compose run e2e npm run test_small_chrome
```

Para correr las pruebas en chrome 1024x768 correr el siguiente comando:

```
docker-compose run e2e npm run test_medium_chrome
```

Para correr las pruebas en chrome 2048x1536 correr el siguiente comando:

```
docker-compose run e2e npm run test_large_chrome
```

Para correr las pruebas en firefox correr el siguiente comando:

```
docker-compose run e2e npm run test_firefox
```