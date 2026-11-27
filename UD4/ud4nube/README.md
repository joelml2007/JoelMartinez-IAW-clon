# UD4.3 · Sesión 1 · Nube privada con Nextcloud en Docker

- **Módulo:** Implantación de Aplicaciones Web (IAW) — 2.º ASIR
- **Alumno:** Joel Martínez López
- **Entorno:** Docker Compose en Linux
- **Acceso a Nextcloud:** [http://localhost:8080](http://localhost:8080)
- **Configuración entregada:** [`archivos/compose.yaml`](./archivos/compose.yaml)

## Objetivos

En esta práctica se despliega Nextcloud con Docker Compose y se comprueba:

1. El estado de los servicios y la disponibilidad de Nextcloud.
2. El uso de `occ`, la consola de administración de Nextcloud.
3. La diferencia entre los archivos almacenados en el volumen y sus metadatos en MariaDB.
4. La persistencia que proporcionan los volúmenes de Docker.

## Arquitectura desplegada

El archivo `compose.yaml` define tres servicios activos en esta sesión:

| Servicio | Función | Acceso |
| --- | --- | --- |
| `app` | Nextcloud, servido por Apache y PHP. | Publica el puerto `8080` del equipo hacia el `80` del contenedor. |
| `db` | MariaDB, donde Nextcloud guarda los metadatos y datos de la aplicación. | Sin puerto publicado al equipo; accesible desde la red interna. |
| `redis` | Caché y bloqueo de archivos. | Sin puerto publicado al equipo; accesible desde la red interna. |

Los servicios se comunican por la red privada `nube`. La aplicación encuentra MariaDB mediante el nombre de servicio `db` y Redis mediante `redis`. Los datos de MariaDB y Nextcloud se conservan en los volúmenes con nombre `db` y `nextcloud`, respectivamente. El `compose.yaml` también contempla Collabora bajo el perfil `office`, que no forma parte del arranque normal de esta sesión.

### Preparación y arranque

Se preparó el directorio de trabajo con el Compose y el archivo de entorno local, y se consultó la dirección IP del equipo. Para crear el archivo local a partir de la plantilla:

```bash
cp archivos/env.example archivos/.env
```

Antes de arrancar, se deben sustituir en `.env` la IP y todos los valores `CHANGE_ME_BEFORE_USE` por valores propios. `.env` contiene credenciales y no debe publicarse; el directorio incluye un `.gitignore` para excluirlo junto con las copias de seguridad y volcados SQL.

```bash
docker compose up -d
docker compose ps
docker compose logs -f app
```

La aplicación se abrió en `http://localhost:8080`. Desde Nextcloud se subió el archivo `informe-joel.pdf` para utilizarlo en las comprobaciones posteriores.

## Evidencias y comprobaciones

### Preparación del entorno

**Contexto.** Antes de levantar los servicios, se consultaron las interfaces de red y se comprobó el contenido del directorio de recursos de la práctica.

![Interfaces de red del equipo consultadas con hostname -I](./img/ip-hostname-i.png)

*La salida muestra las direcciones asignadas a las interfaces de red. `HOST_IP` se utiliza en la configuración del Compose para identificar el equipo.*

**Deducción.** La dirección del anfitrión y las direcciones internas de Docker pertenecen a interfaces distintas. Para entrar desde el propio equipo se usa `localhost:8080`; la IP del anfitrión sirve para acceder desde otros equipos de la red cuando la configuración lo permite.

**Contexto.** Se listó el directorio de recursos antes de iniciar la práctica.

![Contenido del directorio de recursos](./img/contenido-directorio-recursos.png)

*Se ven el Compose, el archivo `.env` local y la carpeta de copias de seguridad.*

**Deducción.** El archivo de entorno está separado del Compose para no escribir contraseñas directamente en la configuración. No se debe añadir `.env` ni las copias de seguridad al repositorio.

### E1 · Estado de los contenedores

**Contexto.** Se inició el proyecto con `docker compose up -d` y, a continuación, se consultó `docker compose ps`.

![Estado de los servicios mostrado por docker compose ps](./img/estado-contenedores-compose-ps.png)

*MariaDB aparece como `healthy`; Nextcloud y Redis están en ejecución. Solo `app` publica el puerto `8080` al anfitrión.*

**Deducción.** El *healthcheck* confirma que MariaDB está preparada para aceptar conexiones, y `depends_on` permite que Nextcloud espere a esa condición. MariaDB y Redis no exponen puertos al equipo, por lo que su acceso queda limitado a la red interna de Docker.

### E2 · Nextcloud en funcionamiento y consola `occ`

**Contexto.** Tras arrancar los contenedores, se revisaron los registros de `app` mientras Apache y PHP inicializaban Nextcloud.

![Registros de inicio del servicio app](./img/logs-nextcloud-app.png)

*Los registros muestran la inicialización de PHP y Apache y peticiones atendidas por la aplicación.*

**Deducción.** El servicio web está activo y procesando solicitudes. Los avisos de Apache sobre el nombre de dominio no impiden que el acceso local de la práctica funcione.

**Contexto.** Se accedió a Nextcloud en el navegador con la cuenta de administración y se comprobó el archivo subido.

![Panel de Nextcloud con el archivo informe-joel.pdf](./img/panel-nextcloud-pdf.png)

*El panel de Nextcloud muestra `informe-joel.pdf` entre los archivos recomendados.*

**Deducción.** La aplicación permite iniciar sesión y acceder a los archivos del usuario. La presencia del PDF en la interfaz confirma que la subida se completó.

**Contexto.** Se seleccionó el PDF en la interfaz para identificarlo antes de comprobar su almacenamiento desde el contenedor.

![Archivo informe-joel.pdf seleccionado en Nextcloud](./img/seleccion-pdf-nextcloud.png)

*La selección resalta el mismo archivo en la lista de Nextcloud.*

**Deducción.** La captura identifica el archivo usado en las comprobaciones siguientes; por sí sola no muestra su ruta física ni los metadatos guardados en la base de datos.

**Contexto.** Se ejecutaron `occ status` y `occ user:list` dentro del contenedor, como el usuario `www-data`.

![Resultado de occ status y occ user:list](./img/occ-status-y-usuarios.png)

*`occ status` informa de la versión y el estado de Nextcloud; `occ user:list` muestra la cuenta `admin`.*

**Deducción.** La instalación de Nextcloud está operativa y la consola `occ` puede consultar su estado y usuarios. La opción `-u www-data` ejecuta la consola con el usuario propietario de los archivos de Nextcloud.

### E3 · Archivo en el volumen y metadatos en MariaDB

**Contexto.** Se listó el directorio de datos de Nextcloud desde `app` después de subir el PDF.

![Archivos visibles en el directorio de datos de Nextcloud](./img/archivos-volumen-nextcloud.png)

*La salida de `ls` muestra `informe-joel.pdf` dentro de `/var/www/html/data/admin/files/`.*

**Deducción.** El contenido físico del PDF está en el almacenamiento de Nextcloud, dentro del volumen montado en `/var/www/html`. Este almacenamiento es distinto de la base de datos, que mantiene información descriptiva sobre los archivos.

**Contexto.** Se abrió una sesión de MariaDB en `db` y se consultó la tabla `oc_filecache` con las columnas `fileid`, `path` y `size`.

![Consulta de rutas y tamaños en oc_filecache](./img/consulta-metadatos-oc_filecache.png)

*La consulta devuelve registros de la caché de archivos con identificador, ruta y tamaño.*

**Deducción.** La salida ilustra que MariaDB guarda metadatos del almacenamiento, mientras que el archivo en sí permanece en el volumen de Nextcloud. La captura muestra los registros devueltos por la consulta, no una fila visible para `informe-joel.pdf`; la existencia de ese archivo queda acreditada en la captura del listado del directorio.

### E4 · Persistencia de los datos

**Contexto.** El Compose declara volúmenes con nombre para MariaDB (`db`) y Nextcloud (`nextcloud`). La captura de arranque muestra la creación e inicio de los servicios.

![Arranque de los servicios con docker compose up -d](./img/arranque-docker-compose.png)

*Docker Compose crea la red y arranca los contenedores de la aplicación, la base de datos y Redis.*

**Deducción.** `docker compose down` elimina los contenedores y la red del proyecto, pero conserva los volúmenes con nombre; al volver a ejecutar `docker compose up -d`, los datos persisten. En cambio, `docker compose down -v` elimina también esos volúmenes y, por tanto, puede borrar los datos persistidos. No se debe ejecutar `down -v` si se quiere conservar la instalación.

> **Evidencia pendiente:** en las capturas disponibles no aparece el ciclo explícito `docker compose down` seguido de `docker compose up -d`. La captura incluida documenta el arranque, pero no sustituye esa comprobación visual solicitada para E4.

### Perfil opcional de Collabora

**Contexto.** Se descargaron las imágenes del perfil `office` con `docker compose --profile office pull`.

![Descarga de imágenes del perfil office](./img/descarga-perfil-office-collabora.png)

*La salida indica que se descargó la imagen de Collabora junto con las imágenes necesarias del proyecto.*

**Deducción.** `collabora` está asociado al perfil `office`; por eso no se inicia en el arranque normal. El perfil permite reutilizar el mismo Compose y activar el servicio ofimático solo cuando se necesita.

## Conclusiones

La práctica deja Nextcloud desplegado mediante Docker Compose, con la base de datos y Redis aislados en una red interna. La consola `occ` permite consultar el estado de la instalación y los usuarios, y las comprobaciones distinguen el archivo almacenado en el volumen de los metadatos registrados en MariaDB. Los volúmenes con nombre permiten conservar los datos al recrear contenedores; eliminarlos con `down -v` supone perder esa persistencia.

## Estructura de la entrega

```text
UD4/ud4nube/
├── README.md
├── .gitignore
├── img/
└── archivos/
    ├── compose.yaml
    ├── env.example
    └── .env               # local; no subir al repositorio
    └── backups/           # local; no subir al repositorio
```

La plantilla [`archivos/env.example`](./archivos/env.example) no contiene credenciales reales. Si las credenciales de un `.env` se publicaron anteriormente, deben considerarse comprometidas y cambiarse; añadir el archivo a `.gitignore` no las elimina de los commits históricos.
