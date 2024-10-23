# Implementación de Replicación Síncrona tipo Streaming
## Servidor Primario
### Paso 1. Creación del Rol de replicación
El primer paso es la creación de un rol específico que tenga privilegios para llevar a cabo la replicación. Este rol necesita permisos de inicio de sesión y debe estar configurado para replicar los datos del servidor primario al servidor secundario. Esto se puede lograr mediante el siguiente comando SQL:

```sql
CREATE ROLE [replica_user] REPLICATION LOGIN PASSWORD '[password]';
```
> Sustituye `[replica_user]` por el nombre del usuario deseado y `[password]` por una contraseña segura para ese usuario.

Este rol actuará como el intermediario para la replicación, asegurando que solo los usuarios con este permiso puedan ejecutar acciones relacionadas con la replicación.

### Paso 2. Configuración de Parámetros de PostgreSQL
La configuración del servidor primario es crucial para habilitar y controlar la replicación. Es necesario modificar el archivo `postgresql.conf` con los siguientes parámetros para asegurar que el entorno esté listo para la replicación síncrona:

```shell
listen_addresses = '*'                     # Permite conexiones externas.
wal_level = replica                        # Nivela el registro de transacciones para la replicación.
synchronous_commit = on                    # Garantiza confirmación síncrona.
wal_log_hints = on                         # Facilita la recuperación en caso de fallas.
archive_mode = on                          # Activa la archivación de logs de transacciones.
archive_command = 'cp %p /mnt/pg_server/archive/%f'  # Comando para archivar los WALs.
max_wal_senders = 5                        # Número máximo de procesos de replicación.
max_replication_slots = 5                  # Controla el número de conexiones de replicación.
wal_keep_segments = 32                     # Mantiene segmentos WAL para la replicación.
synchronous_standby_names = '{app_name}'   # Define los servidores standby sincronizados.
hot_standby = on                           # Permite consultas en el servidor secundario.
log_replication_commands = on              # Registro de comandos de replicación.
log_temp_files = -1                        # Controla la cantidad de archivos temporales a registrar.

```
> - `wal_level`: En caso de que se quisera agregar una réplica tipo lógica a este servdor, es necesario modificar este paránetro a `logical`.
> - `archive_command`: Se puede copiar a un servidor remoto para una mejor recuperación ante desastres.
> - `max_wal_senders` y `max_replication_slots`: Se recomienda ajustar considerando el número de servidores que se replicarán, dejando un margen adicional para una gestión eficiente de las conexiones de replicación.
> - `wal_keep_segments`: Se puede ajustar el valor según la cantidad de espacio que se quiera reservar para archivos WAL. Un valor más alto es útil si se espera grandes cargas de trabajo o tiempos de desconexión más largos entre el primario y el secundario.
> - `synchronous_standby_names`: Para la replicación síncrona, es recomendable usar dos o más servidores replicando. En caso de que 

Despues se crean los directorios que van a contener los WAL archivados. [^1]
```shell
sudo mkdir -p /mnt/pg_server/archive/
sudo chown postgres:postgres /mnt/pg_server/archive/
```

Después de haber hecho estos modificaciones, es necesario recargar la configuración de PostgreSQL con el siguiente comando.
```bash
psql -c “SELECT pg_reload_config()”
```

### Paso 3. Configuración del Archivo de Autenticación
Luego se debe permitir que el servidor se conecte al primario. Para ello se debe agregar una línea en el arhivo de autenticación `pg_hba.conf` para el rol que se creó previamente. La línea a agregar es la siguiente.

```plaintext
host  replication   {replica_user}   {ip_secundario}/{mascara_red}   md5
```

Después de hacer esta modificación, se debe reiniciar el servicio de PostgreSQL para que todos los cambios tengan efecto.

```bash
systemctl restart postgresql.service
```

## Servidor secundario
### Paso 1. Limpiar el Directorio de Datos
Primero, se debe borrar todo el contenido del directorio de datos de PostgreSQL en el servidor secundario. Esto se puede hacer con el siguiente comando.

```bash
rm -r /usr/local/pgsql/data/*
```

Este comando eliminará de forma permanente todos los datos existentes en el servidor secundario, por lo que es necesario asegurarse de que no haya información importante antes de ejecutarlo.

### Paso 2. Copia de Datos desde Servidor Primario
Se utilizará la herramieta `pg_basebackup` para copiar el directorio de datos del servidor primario al secundario. El comando a ejecutar es el siguiente:

```bash 
pg_basebackup -h {ip_prmario} -p {port} -U {replica_user} -D {data/dir} -Fp -Xs -R
```

### Paso 3. Configuración de recovery.conf
Para que el servidor secundario se sincronice correctamente con el primario, se necesita configurar el archivo `recovery.conf`. Este archivo indica al servidor secundario cómo conectarse al primario. Se debe agregar el parámetro `application_name` a `primary_conninfo`, que debe coincidir con el atributo `synchronous_standby_names` configurado en el servdor primario. La entrada a agregar es la siguiente:

```plaintext
primary_conninfo = 'application_name={app_name} ...'
```

### Paso 4. Reiniciar servicio de PostgreSQL
Para finalizar, se debe reiniciar el servicio de PostgreSQL en el servidor secundario.

```bash
systemctl restart postgresql.service
```

## Verficiación de la Configuración
Para asegurar de que la configuración de la replicación tipo streaming síncrona haya sido exitosa, se ejecuta el siguiente comando en el servidor primario.

```sql
SELECT pid,usename,application_name,state,sync_state FROM pg_stat_replication;
```

Este comando muestra el estado de la replicación. Se debe buscar que el `application_name` sea igual al que se configuró, el `state` esté en `streaming`, y el `sync_state` indique que es síncrono. Si estos criterios se cumplen, podemos confirmar que la replicación se ha configurado correctamente.

[^1]: Hola que tal