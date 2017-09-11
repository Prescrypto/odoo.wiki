# Inicio

1. Instalar [requisitos](#requisitos).

2. Abrir el directorio de Odooku en una terminal.

    ```sh
    cd ~/ruta/a/odooku
    ```

3. Correr servicios requeridos en Docker.

    ```sh
    # PostgreSQL
    docker run --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=odoo -e POSTGRES_USER=odoo -e POSTGRES_DB=postgres -d --net odoo postgres:9.5 

    # Redis
    docker run --name redis -p 6379:6379 -d --net odoo redis:latest

    # S3 local
    docker run --name s3 -p 4469:4469 -d --net odoo lphoward/fake-s3:latest -r /fakes3_root -p 4469 -H localhost
    ```

4. Cargar valores de ambiente.

    ```sh
    source .env
    ```

5. Edita `rules.json` para remover la redirección de https.

    ```json
    {}
    ```

6. Correr Odoo local.

    ```sh
    odooku wsgi 8100 --dev
    ```

7. Abrir http://localhost:8100/ y siga las instrucciones en pantalla.

# Requisitos

Odooku requiere de los siguientes requisitos instalados en su sistema:

- [ ] Docker
- [ ] Node
- [ ] Less
- [ ] Python
- [ ] Odooku CLI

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

### Node

**Mac**

1. Instalar [node][node].

    ```sh
    brew install node
    ```

2. Actualizar [npm][npm].

    ```sh
    npm install --global npm
    ```

### Less

**Mac, Linux**

```sh
npm install --global less
```

### Python

**Mac**

1. Instalar Python 2.7.10

    ```sh
    brew install python
    ```

2. Instalar las dependencias de Python requeridas.

    ```sh
    # pip & virtualenv
    sudo easy_install pip virtualenv

    # setuptools & update pip
    pip install --upgrade setuptools pip
    ```

### Odooku

**Mac, Linux**

1. Descargar el repositorio

    ```sh
    git clone git@github.com:Prescrypto/odooku.git && cd oodoku
    ```

2. Crear ambiente de Python.

    ```sh
    # Crear virtualenv
    virtualenv -p /usr/bin/python2.7 prescrypto

    # Activar virtualenv
    source prescrypto/bin/activate
    ```

3. Instalar herramienta de Odooku.

    ```sh
    # Instalar Odooku
    pip install odooku

    # Instalar addons de Odooku
    pip install odooku-odoo-addons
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

5. Conectarse a la base de datos. La dirección IP de PostgreSQL puede encontrarse de la siguiente forma. El usuario y contraseña son `odoo`.

    ```sh
    # PostgreSQL estaria en 172.18.0.2:5432
    $ docker inspect postgres | grep '"IPAddress"' 
                "IPAddress": "",
                        "IPAddress": "172.18.0.2",
    ```


[docker]: https://docs.docker.com/docker-for-mac/install/#what-to-know-before-you-install
[hub]: https://hub.docker.com/
[portainer]: https://portainer.io/
[node]: http://nodejs.org/
[npm]: https://www.npmjs.com/
[pgadmin]: https://www.pgadmin.org/