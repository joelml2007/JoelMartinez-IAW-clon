# Memoria Técnica — Práctica 3.1: Sitio Web Restaurante Gourmet

- **Asignatura:** Implantación de Aplicaciones Web (IAW 26_27 - 2CFS ASIR)
- **Alumno:** Joel Martínez López
- **Proyecto:** Brasa & Raíz — Bistró Gourmet
- **Dominio local:** `[http://brasayraiz.bistro:8082](http://brasayraiz.bistro:8082)`

---

## 1. Infraestructura backend y despliegue con Docker Compose

El entorno se levanta con [Docker Compose](./infraestructura_docker/wpbrasa/docker-compose.yml). Compose permite definir en un solo archivo los contenedores, la red, los puertos, las variables de entorno y los volúmenes necesarios para ejecutar WordPress.

### 1.1. Arquitectura de la solución

La instalación está formada por tres servicios conectados a la red privada `wp_network`:

- **WordPress (`pr3_wordpress`):** servidor web Apache con PHP 8.5. Es el servicio que entrega el sitio y publica el puerto `8082` del equipo, por lo que se accede mediante [http://brasayraiz.bistro:8082](http://brasayraiz.bistro:8082).
- **MariaDB (`pr3_bd_wp`):** base de datos de WordPress. No publica ningún puerto al equipo; WordPress y phpMyAdmin se conectan a ella usando el nombre del servicio dentro de la red Compose.
- **phpMyAdmin (`pr3_phpmyadmin`):** interfaz web para consultar y administrar MariaDB. Se publica en el puerto `8083`.

La comunicación interna no utiliza `localhost`: `WORDPRESS_DB_HOST` y `PMA_HOST` apuntan a `pr3_bd_wp`, que es el nombre DNS que Compose proporciona al contenedor de MariaDB. `depends_on` establece que WordPress y phpMyAdmin se creen después del servicio de base de datos.

### 1.2. Puesta en marcha

Desde el directorio que contiene el archivo Compose:

```bash
cd infraestructura_docker/wpbrasa
docker compose up -d
docker compose ps
```

El comando `up -d` crea la red, los volúmenes y los tres contenedores en segundo plano. `docker compose ps` permite comprobar que los servicios están activos. Para detenerlos sin borrar los datos se utiliza:

```bash
docker compose down
```

Para consultar los mensajes de arranque o diagnosticar un problema:

```bash
docker compose logs -f pr3_wordpress
docker compose logs -f pr3_bd_wp
```

El archivo Compose utiliza variables como `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_ROOT_PASSWORD` y `PROYECTO_ID`. Deben estar definidas en el entorno o en un archivo `.env` local; las contraseñas no deben publicarse en el repositorio.

### 1.3. Configuración de los servicios

#### WordPress y Apache

El servicio `pr3_wordpress` parte de la imagen `wordpress:php8.5-apache`. La correspondencia de puertos `"8082:80"` significa que las peticiones que llegan al puerto `8082` del equipo se redirigen al puerto HTTP `80` del contenedor. `container_name` construye un nombre reconocible a partir de `PROYECTO_ID`.

La variable `WORDPRESS_CONFIG_EXTRA` fija `WP_HOME` y `WP_SITEURL` con el dominio local del proyecto. Así, WordPress genera los enlaces internos con la misma dirección desde la que se visita el sitio.

#### MariaDB

El servicio `pr3_bd_wp` usa `mariadb:11.4`. Las variables `MYSQL_DATABASE`, `MYSQL_USER` y `MYSQL_PASSWORD` crean la base de datos y el usuario de la aplicación durante la primera inicialización. `MYSQL_ROOT_PASSWORD` establece la contraseña de administración de MariaDB.

No es necesario publicar el puerto `3306`, porque solo los servicios que están en `wp_network` necesitan acceder a la base de datos. Esto reduce la superficie expuesta al equipo anfitrión.

#### phpMyAdmin

El servicio `pr3_phpmyadmin` utiliza `phpmyadmin:5.2-apache`, publica el puerto `8083` y recibe `PMA_HOST: pr3_bd_wp`. Para administrar la base de datos se accede a [http://localhost:8083](http://localhost:8083) e introducen las credenciales definidas para `DB_USER` y `DB_PASSWORD`.

### 1.4. Red y persistencia

Todos los servicios declaran la red `wp_network` con controlador `bridge`. Dentro de esta red, Compose resuelve automáticamente los nombres de servicio y permite que WordPress y phpMyAdmin localicen MariaDB mediante `pr3_bd_wp`.

Se declaran dos volúmenes con nombre:

| Volumen | Montaje | Finalidad |
| --- | --- | --- |
| `wp_content` | `/var/www/html/wp-content` | Conserva plugins, temas y archivos subidos por WordPress. |
| `bd_datos` | `/var/lib/mysql` | Conserva las tablas y los datos de MariaDB. |

Estos volúmenes son independientes del ciclo de vida de los contenedores. Por eso `docker compose down` elimina los contenedores, pero permite conservar la instalación y la base de datos para el siguiente `up`. Para borrar también los datos habría que indicarlo explícitamente con `docker compose down -v`.

El Compose monta además dos archivos del proyecto dentro del contenedor de WordPress:

- `uploads.ini` se monta en `/usr/local/etc/php/conf.d/uploads.ini` para aplicar los límites de PHP.
- `vhost.conf` se monta en `/etc/apache2/sites-enabled/000-default.conf` para aplicar la configuración de Apache.

### 1.5. Inicialización de WordPress y prefijo de tablas

Las variables `WORDPRESS_DB_HOST`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD` y `WORDPRESS_DB_NAME` permiten que la imagen oficial genere `wp-config.php` automáticamente durante la primera puesta en marcha. El valor:

```yaml
WORDPRESS_TABLE_PREFIX: iaw_
```

hace que las tablas se creen con el prefijo `iaw_` en lugar del prefijo predeterminado `wp_`. Este ajuste se comprueba desde phpMyAdmin, donde deben aparecer tablas como `iaw_options`, `iaw_posts` e `iaw_users`.

El dominio local también se añade mediante:

```yaml
extra_hosts:
  - "brasayraiz.bistro:host-gateway"
```

Además, `WP_HOME` y `WP_SITEURL` se fijan en `WORDPRESS_CONFIG_EXTRA` para evitar que WordPress genere enlaces con una URL distinta a la del proyecto.

### 1.6. Límites de PHP para las subidas

El archivo [uploads.ini](./infraestructura_docker/wpbrasa/uploads.ini) se monta en el directorio de configuración de PHP. Su contenido aumenta el límite de subida para poder probar la optimización de imágenes con Smush:

```ini
file_uploads = On
memory_limit = 256M
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
```

`upload_max_filesize` limita el tamaño de cada archivo y `post_max_size` limita el tamaño total de la petición. Por eso ambos valores se establecen en `64M`; cambiar solo el primero no sería suficiente para aceptar una subida grande.

### 1.7. Protección del directorio de subidas

El archivo [vhost.conf](./infraestructura_docker/wpbrasa/vhost.conf) se monta como configuración principal de Apache. Su regla más importante bloquea la ejecución de scripts dentro de `wp-content/uploads`:

```apache
<Directory "/var/www/html/wp-content/uploads">
    <FilesMatch "(?i)\.(php|phtml|php[0-9]|phar)$">
        Require all denied
    </FilesMatch>
</Directory>
```

De esta forma, un archivo PHP subido como contenido multimedia no se puede ejecutar desde Apache. La medida complementa la revisión de la imagen de PHP y mitiga el riesgo de una carga maliciosa conocida como `php2shell`.

### 1.8. Comprobaciones del despliegue

Después de levantar el entorno se pueden verificar los puntos principales con:

```bash
docker compose ps
docker compose config
curl -I http://brasayraiz.bistro:8082
curl -I http://localhost:8083
```

La primera orden confirma el estado de los contenedores y `docker compose config` valida que las variables y la sintaxis del Compose se hayan resuelto correctamente. Las dos peticiones HTTP comprueban que Apache/WordPress y phpMyAdmin responden en sus respectivos puertos.

El servicio WordPress usa `restart: always`, igual que MariaDB y phpMyAdmin, para que Docker intente reiniciar los contenedores si se detienen inesperadamente.
