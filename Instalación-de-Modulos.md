# Instalación

## Odooku

### Codigo fuente sin repositorio

1. Crear un feature branch

    ```sh
    git checkout -b instalar-plugin
    ```

1. Agregar carpeta de `/addons` al repo de [Odooku][odooku] en caso de que no exista.

    ```sh
    mkdir addons
    ```

1. Copiar modulo a la carpeta recién creada.

    ```sh
    cp -R ~/Downloads/un-modulo-descargado addons/
    ```

1. Agregar los cambios al repositorio.

    ```sh
    git add addons/
    git commit -m 'Agregar un-modulo-descargado'
    git push -u origin instalar-plugin
    ```

1. Hacer deploy con Heroku.

# Activación

1. Abrir Odoo después del deploy
1. Ir a _Configuración_.
1. Seleccionar _Activar modo desarrollador_.
1. Ir a _Aplicaciones_.
1. Seleccionar _Actualizar lista de aplicaciones_.
1. Borra el filtro de _Aplicaciones_ en el campo de busqueda.
1. Buscar el module por nombre
1. Oprimir sobre el boton de _Instalar_ para activar el modulo.

[odooku]: https://github.com/Prescrypto/odooku