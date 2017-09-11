# Timeouts

El servidor esta configurado con Heroku, por lo cual esta frente un reverse proxy. Este mismo tiene un _timeout_  menor al de Odoo, por lo tanto las solicitudes que rebasan de cierta duración son desconectadas por el reverse proxy antes de concluir la operación.

Para mitigar esto, se dividió el archivo completo en partes individuales, las cuales fueron importadas secuencialmente. Adjunto un script de bash con esta finalidad:

```sh
#!/bin/sh

# Usage: 
# ./split.sh all.csv
#                  ^ full list of users, formatted with Odoo fields

# Create output directory
mkdir $PWD/parts

# Clean output in case script has previously been run
rm -f $PWD/parts/*

# Pass a file in as the first argument on the command line
file=$1

# Get the header file out
header=$(head -1 $file)

# Separate the data from the header
tail -n +2 $file > output.data

# Split the data into 1000 lines per file
split -l 125 --additional-suffix=.csv output.data parts/part_

# Append the header back into each file from split
for part in `ls -1 parts/part_*`
do
  printf "%s\n%s" "$header" "`cat $part`" > $part
done

# Clean up
rm $PWD/output.data
```

# Limites

Al momento de recibir más información, ya sea una lista más extensa o con columnas adicionales, se debe ajustar el limite de `125` filas por división. Por cada columna que se agrega, menos filas se pueden gestionar por división.

# Actualización

Afortunadamente, al volver a subir la información no se crean entradas duplicadas. El sistema de importación de Odoo verifica si el campo de `id` existe, en caso de que lo encuentre solo actualiza los valores al momento de importar en vez de crear entradas nuevas.