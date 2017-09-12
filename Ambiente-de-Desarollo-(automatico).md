# Inicio

1. Instalar [requisitos](#requisitos).

2. Descargar el repositorio

    ```sh
    git clone git@github.com:Prescrypto/odoo.git && cd oodo
    ```

3. Levantar ambiente con `docker-compose`

    ```sh
    docker-compose up -d
    ```

# Requisitos

### Docker

**Mac**

1. Descargar [Docker for Mac][docker].

1. Abrir la descarga e instalar.

1. Esperar a que termine de iniciar la maquina virtual.

1. Crear una cuenta en [Docker Hub][hub].

1. Iniciar sesión en la aplicación.

1. Abrir una terminal y correr el comando `docker login`.

1. Introducir el nombre de usuario (no el correo electrónico).

1. Introducir contraseña.

```

# Herramientas Adicionales

## Gestión gráfica de Docker

Docker es una herramienta poderosa, pero complicada. El uso de un ambiente gráfico ayudara a diagnosticar y a entender el ambiente Docker de una manera sencilla. En este caso, utilizaremos [Portainer][portainer].

1. Abrir una terminal.

2. Descargar la imagen.

    ```sh
    docker pull portainer/portainer
    ```

3. Correr la aplicación.

    ```sh
    docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer
    ```

4. Abrir http://localhost:9000/ en un navegador.

5. Seguir las indicaciones.

## Gestión gráfica de PostgreSQL

Instalaremos [pgAdmin 4][pgadmin] para administrar la base de datos local.

1. Abrir una terminal.

2. Descargar la imagen.

    ```sh
    docker pull thajeztah/pgadmin4
    ```

3. Correr la aplicación.

    ```sh
    docker run -d -p 5050:5050 --name pgadmin --net odoo thajeztah/pgadmin4
    ```

4. Abrir http://localhost:5050/ en un navegador.

5. Conectarse a la base de datos.


[docker]: https://docs.docker.com/docker-for-mac/install/#what-to-know-before-you-install
[hub]: https://hub.docker.com/
[portainer]: https://portainer.io/
[node]: http://nodejs.org/
[npm]: https://www.npmjs.com/
[pgadmin]: https://www.pgadmin.org/