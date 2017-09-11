# Requisitos

## Docker

### Mac

1. Descargar [Docker for Mac][docker].

1. Abrir la descarga e instalar.

1. Esperar a que termine de iniciar la maquina virtual.

1. Crear una cuenta en [Docker Hub][hub].

1. Iniciar sesión en la aplicación.

1. Abrir una terminal y correr el comando `docker login`.

1. Introducir el nombre de usuario (no el correo electrónico).

1. Introducir contraseña.

## LessCSS

## Mac

1. Instalar [node][node].

```sh
brew install node
```

2. Actualizar [npm][npm].

```sh
npm install --global npm
```

3. Instalar `lessc`

```sh
npm install --global less
```

# Herramientas Adicionales

## Gestión gráfica de PostgreSQL

## Gestión gráfica de Docker

Docker es una herramienta poderosa, pero complicada. El uso de un ambiente gráfico ayudara a diagnosticar y a entender el ambiente Docker de una manera sencilla. En este caso, utilizaremos [Portainer][portainer].

1. Abrir una terminal.

2. Descargar la imagen.

```sh
$ docker pull portainer/portainer
```

3. Correr la aplicación.

```sh
$ docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer
```

4. Abrir http://localhost:9000/ aplicación en un navegador.

5. Seguir las indicaciones.

[docker]: https://docs.docker.com/docker-for-mac/install/#what-to-know-before-you-install
[hub]: https://hub.docker.com/
[portainer]: https://portainer.io/
[node]: http://nodejs.org/
[npm]: https://www.npmjs.com/