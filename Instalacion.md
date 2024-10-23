# Instalacion de PostgreSQL en Ubuntu
## Prerrequisitos
Antes de proceder con la instalación de PostgreSQL desde el código fuente, es necesario asegurarse de que las librerías y herramientas de compilación necesarias estén instaladas en el sistema. Estas librerías son esenciales para la correcta configuración y compilación de PostgreSQL:
- `build-essential`: Incluye herramientas básicas de compilación como `gcc`, `g++`, y `make`.
- `libicu-dev`: Necesaria para el soporte de la internacionalización y manejo avanzado de caracteres.
- `pkg-config`: Facilita la búsqueda de librerías y paquetes durante la compilación.
- `libreadline-dev`: Proporciona funcionalidad para la edición de línea de comandos en psql.
- `zlib1g-dev`: Necesaria para la compresión y descompresión de datos dentro de PostgreSQL.

Primero, se actualizan los paquetes del sistema, para que asegurar de que se tienen las versiones mas recientes.
```shell
sudo apt update
sudo apt upgrade
```
Luego, se instalan las dependencias necesarias.
```shell
sudo apt install build-essential libicu-dev pkg-config libreadline-dev zlib1g-dev
```
Si se requieren librerías adicionales durante la instalación o configuración, estas deberán ser instaladas conforme a las necesidades del sistema.


## Instalación de Postgres

Para una instalación desde el código fuente en un servidor Ubuntu, primero se accede a la página oficial de [PostgreSQL](https://www.postgresql.org/ftp/source/), donde se encuentran las versiones  de este.  
Primero, se crea un directorio donde se almacenará el archivo descargado y donde se descomprimirá el contenido:
```shell
wget https://ftp.postgresql.org/pub/source/{version}/postgresql-{version}.tar.gz
```
Se descomprime el archivo descargado.
```shell
tar -xvf postgresql-{version}.tar.gz
```
Una vez descomprimido, se navega al directorio correspondiente y se ejecuta el script de configuración. Este comando verifica que el sistema cumpla con los requisitos necesarios y prepara el entorno para la instalación:
```shell
./configure
```
Luego, se procede con la compilación del código fuente, lo cual compila todos los componentes necesarios para ejecutar PostgreSQL con el siguiente comando:
```shell
make
```
Finalmente, para instalar PostgreSQL en el sistema, es necesario tener privilegios de superusuario. Se ejecuta el siguiente comando para instalar el software compilado:
```shell
sudo make install
```
## Configurando entorno 
Para garantizar la seguridad y evitar ejecutar el servidor de bases de datos con privilegios de `root`, es recomendable crear un usuario del sistema dedicado para PostgreSQL:
```shell
sudo adduser postgres
```
Posteriormente, se crea un directorio donde se almacenarán los datos de las bases de datos, y se asignan los permisos correspondientes al nuevo usuario `postgres`:
```shell
sudo mkdir -p /usr/local/pgsql/data
sudo chown postgres /usr/local/pgsql/data
```
Es importante asegurarse de que los binarios de PostgreSQL estén en el PATH del sistema, para que se puedan ejecutar sin necesidad de especificar rutas completas. Para ello, se añade la ruta de los binarios al archivo `/etc/environment`, lo que garantiza que esté disponible para todos los usuarios:
```plaintext
PATH="... :/usr/local/pgsql/bin"
```
<!-- ```shell
echo 'export PATH=/usr/local/pgsql/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
``` -->
Hecho esto, se aplican los cambios con el siguiente comando:
```shell
source /etc/environment
```

Con el entorno configurado, se inicializa el clúster de bases de datos, que es el conjunto de directorios donde PostgreSQL almacenará toda la información de las bases de datos. Este proceso se realiza utilizando el usuario `postgres`:
```shell
sudo -u postgres initdb -D /usr/local/pgsql/data
```

### Configuracion de PostgrSQL con `systemd`
Para gestionar PostgreSQL como un servicio en el sistema, se crea un archivo de servicio para `systemd` en el directorio `/etc/systemd/system/` llamado `postgresql.service`. Esto facilita la administración del ciclo de vida del servidor PostgreSQL (start, stop y restart/reload).  
El contenido del archivo debe ser el siguiente:
```ini
[Unit]
Description=PostgreSQL database server
Documentation=man:postgres(1)
After=network-online.target
Wants=network-online.target

[Service]
User=postgres
ExecStart=/usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data
ExecReload=/bin/kill -HUP $MAINPID
KillMode=mixed
KillSignal=SIGINT
TimeoutSec=infinity

[Install]
WantedBy=multi-user.target
```

Para que el sistema reconozca este nuevo servicio, se recargan los demonios de `systemd` y se habilita el servicio para que se inicie automáticamente:
```shell
sudo systemctl daemon-reload
sudo systemctl enable postgresql.service
```

### Configuración de Logs y Rotación de Registros
Para un manejo adecuado de los logs, se recomienda activar la recolección de logs en el archivo de configuración de PostgreSQL. Además, se puede definir una estrategia de rotación y compresión de logs para evitar que ocupen demasiado espacio en el disco.  
Primero se crea el directorio donde se gurdaran los logs y sus rotaciones, y asegurarse de que los permisos sean correctos:

```shell
sudo mkdir -p /var/log/postgresql
sudo chown postgres:postgres /var/log/postgresql
```

Después, se deben modificar las siguientes líneas en el archivo de configuración de PostgreSQL, ubicado en `/usr/local/pgsql/data/postgresql.conf`:
```conf
logging_collector = on
log_directory = '/var/log/postgresql'
log_filename = 'postgresql.log'
log_rotation_age = 30d
log_rotation_size = 0
```

También es recomendable configurar `logrotate` para gestionar la rotación de los logs de forma automática. Se crea un archivo de configuración llamado `postgresql` en `/etc/logrotate.d/` con el siguiente contenido:
```conf
/var/log/postgresql/postgresql.log {
    monthly                   
    rotate 12
    compress
    delaycompress
    missingok
    notifempty
    create 640 postgres postgres
    postrotate
        /usr/bin/killall -HUP postgres
    endscript
}
```

## Iniciando Postgres

Finalmente, se inicia el servidor PostgreSQL utilizando el servicio `postgresql.service` que se configuró previamente:
```shell
sudo systemctl start postgresql.service
```

Una vez que el servidor está en ejecución, se puede crear una nueva base de datos con el siguiente comando:
```shell
createdb -U postgres db_name
```
Finalmente, para interactuar con la base de datos, se puede utilizar el cliente `psql`:
```shell
psql -U postgres -d db_name
```
Si se puede acceder al cliente `psql` y se muestra el prompt de PostgreSQL, esto confirma que la instalación y configuración del servidor han sido exitosas.
