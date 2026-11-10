# Memoria Técnica — Práctica 3.1: Sitio Web Restaurante Gourmet

- **Asignatura:** Implantación de Aplicaciones Web (IAW 26_27 - 2CFS ASIR)
- **Alumno:** Joel Martínez López
- **Proyecto:** Brasa & Raíz — Bistró Gourmet
- **Dominio local:** `[http://brasayraiz.bistro:8082](http://brasayraiz.bistro:8082)`

---
# Índice

- [Memoria Técnica — Práctica 3.1: Sitio Web Restaurante Gourmet](#memoria-técnica--práctica-31-sitio-web-restaurante-gourmet)
- [Índice](#índice)
  - [1. Infraestructura backend y despliegue con Docker Compose](#1-infraestructura-backend-y-despliegue-con-docker-compose)
    - [1.1. Arquitectura de la solución](#11-arquitectura-de-la-solución)
    - [1.2. Puesta en marcha](#12-puesta-en-marcha)
    - [1.3. Configuración de los servicios](#13-configuración-de-los-servicios)
      - [WordPress y Apache](#wordpress-y-apache)
      - [MariaDB](#mariadb)
      - [phpMyAdmin](#phpmyadmin)
    - [1.4. Red y persistencia](#14-red-y-persistencia)
    - [1.5. Inicialización de WordPress y prefijo de tablas](#15-inicialización-de-wordpress-y-prefijo-de-tablas)
    - [1.6. Límites de PHP para las subidas](#16-límites-de-php-para-las-subidas)
    - [1.7. Seguridad frente a `php2shell`](#17-seguridad-frente-a-php2shell)
      - [Actualización de la imagen de WordPress](#actualización-de-la-imagen-de-wordpress)
      - [Configuración del archivo vhost.conf](#configuración-del-archivo-vhostconf)
  - [2. Configuración inicial de WordPress](#2-configuración-inicial-de-wordpress)
    - [2.1. Identidad y tema](#21-identidad-y-tema)
    - [2.2. Paleta de colores, tipografía y cabecera](#22-paleta-de-colores-tipografía-y-cabecera)
  - [3. Usuarios, roles y permisos](#3-usuarios-roles-y-permisos)
  - [4. Estructura de contenidos](#4-estructura-de-contenidos)
    - [4.1. Categorías y etiquetas](#41-categorías-y-etiquetas)
    - [4.2. Páginas y menú principal](#42-páginas-y-menú-principal)
    - [4.3. Entradas y tipo de contenido personalizado `Platos`](#43-entradas-y-tipo-de-contenido-personalizado-platos)
  - [5. Widgets y configuración del tema](#5-widgets-y-configuración-del-tema)
    - [5.1. Pie de página y barra lateral](#51-pie-de-página-y-barra-lateral)
  - [6. Plugins y funcionalidades](#6-plugins-y-funcionalidades)
  - [7. Sindicación RSS](#7-sindicación-rss)
    - [7.1. Feed propio](#71-feed-propio)
    - [7.2. Feeds externos](#72-feeds-externos)
  - [8. Localización y página de contacto](#8-localización-y-página-de-contacto)
  - [9. Copias de seguridad y exportación](#9-copias-de-seguridad-y-exportación)
    - [9.1. Copia con UpdraftPlus](#91-copia-con-updraftplus)
      - [Importación a wordpress.com](#importación-a-wordpresscom)
    - [9.2. Exportación XML](#92-exportación-xml)
  - [10. Conclusiones](#10-conclusiones)
    - [10.1. Verificación final](#101-verificación-final)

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

El archivo Compose utiliza variables como `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_ROOT_PASSWORD` y `PROYECTO_ID`. Deben estar definidas en el entorno o en un archivo `.env` local; las contraseñas no deben publicarse en el repositorio.

### 1.3. Configuración de los servicios

#### WordPress y Apache

El servicio `pr3_wordpress` parte de la imagen `wordpress:php8.5-apache`. La correspondencia de puertos `"8082:80"` significa que las peticiones que llegan al puerto `8082` del equipo se redirigen al puerto HTTP `80` del contenedor. `container_name` construye un nombre reconocible a partir de `PROYECTO_ID`.

La variable `WORDPRESS_CONFIG_EXTRA` fija `WP_HOME` y `WP_SITEURL` con el dominio local del proyecto. Así, WordPress genera los enlaces internos con la misma dirección desde la que se visita el sitio.

#### MariaDB

El servicio `pr3_bd_wp` usa `mariadb:11.4`. Las variables `MYSQL_DATABASE`, `MYSQL_USER` y `MYSQL_PASSWORD` crean la base de datos y el usuario de la aplicación durante la primera inicialización. `MYSQL_ROOT_PASSWORD` establece la contraseña de administración de MariaDB.

#### phpMyAdmin

El servicio `pr3_phpmyadmin` utiliza `phpmyadmin:5.2-apache`, publica el puerto `8083` y recibe `PMA_HOST: pr3_bd_wp`. Para administrar la base de datos se accede a [http://localhost:8083](http://localhost:8083) e introducen las credenciales definidas para `DB_USER` y `DB_PASSWORD`.

### 1.4. Red y persistencia

Todos los servicios declaran la red `wp_network` con controlador `bridge`. Dentro de esta red, Compose resuelve automáticamente los nombres de servicio y permite que WordPress y phpMyAdmin localicen MariaDB mediante `pr3_bd_wp`.

Se declaran dos volúmenes con nombre:

| Volumen | Montaje | Finalidad |
| --- | --- | --- |
| `wp_content` | `/var/www/html/wp-content` | Conserva plugins, temas y archivos subidos por WordPress. |
| `bd_datos` | `/var/lib/mysql` | Conserva las tablas y los datos de MariaDB. |

El Compose monta además dos archivos del proyecto dentro del contenedor de WordPress:

- `./infraestructura_docker/wpbrasa/uploads.ini` se monta en `/usr/local/etc/php/conf.d/uploads.ini` para aplicar los límites de PHP.
- `./infraestructura_docker/wpbrasa/vhost.conf` se monta en `/etc/apache2/sites-enabled/000-default.conf` para aplicar la configuración de Apache.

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

### 1.7. Seguridad frente a `php2shell`

#### Actualización de la imagen de WordPress

La reciente vulnerabilidad de PHP exige utilizar imágenes con PHP actualizado para mitigarla.
La forma más sencilla es volver a descargar la imagen de WordPress desde Docker Hub. En este caso se ha utilizado la imagen [wordpress:php8.5-apache](./infraestructura_docker/wpbrasa/docker-compose.yml#L4), ya que, si se especificaba una versión concreta de WordPress, no se actualizaba la imagen de PHP.

Se puede comprobar la versión de php del contenedor con los siguientes comandos:
```bash
docker ps
docker exec 'nombre del contenedor' php -v
```
Para utilizar la última versión de la imagen, habría que descargarla y recrear el contenedor de WordPress:
```bash
docker compose pull
docker compose up -d --force-recreate pr3_wordpress
docker exec wpBrasa_y_raiz php -v
```

De esta forma se puede mitigar la vulnerabilidad de `php2shell`. Además, se puede mejorar la seguridad contra esta amenaza desactivando la ejecución de scripts dentro de las subidas multimedia de WordPress.

#### Configuración del archivo vhost.conf
El archivo [vhost.conf](./infraestructura_docker/wpbrasa/vhost.conf) se monta como configuración principal de Apache.
[Este archivo](./infraestructura_docker/wpbrasa/vhost.conf#L1-L5) permite cambiar el nombre con el que se accede a la web para no tener que utilizar `localhost`.
```apache
    ServerName brasayraiz.bistro
    DocumentRoot /var/www/html
```

Además, también permite bloquear la ejecución de scripts en la subida de archivos a WordPress dentro de `wp-content/uploads`:

```apache
<Directory "/var/www/html/wp-content/uploads">
    <FilesMatch "(?i)\.(php|phtml|php[0-9]|phar)$">
        Require all denied
    </FilesMatch>
</Directory>
```

De esta forma, un archivo PHP subido como contenido multimedia no se puede ejecutar desde Apache. La medida complementa la revisión de la imagen de PHP y mitiga el riesgo de una carga maliciosa relacionada con `php2shell`.

---

## 2. Configuración inicial de WordPress

Una vez disponibles los contenedores, la configuración funcional del sitio se realiza desde `/wp-admin` con la cuenta de administración. Esta sección describe los ajustes realizados en el backend; la presentación visual final se documentará aparte.

### 2.1. Identidad y tema

- **Tema instalado:** Astra.
- **Título del sitio:** `Brasa & Raíz | Restaurante Gourmet`.
- **Descripción corta:** `Cocina de autor, producto local y maridaje selecto`.
- **Logotipo e icono del sitio:** emblema circular personalizado sin fondo.
![Configuración del logotipo e icono del sitio](./imágenes/2.1.2.png)
![Identidad y tema de WordPress](./imágenes/2.1.png)

### 2.2. Paleta de colores, tipografía y cabecera
- **Paleta de colores:**
  - Fondo crema suave: `#FAF8F5`
  - Texto principal gris carbón: `#1E1E1E`
  - Acentos y botones terracota: `#B85D3B`
- **Tipografía:** *Playfair Display* para encabezados y *Lato* para cuerpo de texto.

- **Cabecera:** Configuración mediante el maquetador de WordPress con una imagen destacada optimizada (< 200 KB).
![Configuración de la cabecera](./imágenes/2.2.png)
## 3. Usuarios, roles y permisos

Se crearon cuatro cuentas y se comprobó el acceso de cada una iniciando sesión por separado en `/wp-admin`:

| Usuario | Rol | Permisos comprobados |
| --- | --- | --- |
| `admin_joel` | Administrador | Gestiona apariencia, plugins, usuarios, herramientas y copias de seguridad. |
| `chef_joel` | Autor | Crea, edita y publica sus propias recetas y entradas. |
| `recepcion_joel` | Colaborador | Redacta borradores y consulta reservas, pero no puede publicar. |
| `cliente_joel` | Suscriptor | Lee el sitio público y edita únicamente su perfil. |

La asignación se realiza desde **Usuarios > Añadir nuevo** y el rol determina las capacidades disponibles en el panel. La verificación se hizo comprobando que cada cuenta solo mostrase las opciones correspondientes a sus permisos.
![Listado de usuarios y roles](./imágenes/3.png)
![Configuración del administrador](./imágenes/3.1.png)
![Configuración del autor](./imágenes/3.2.png)
![Configuración del colaborador](./imágenes/3.3.png)
![Configuración del suscriptor](./imágenes/3.4.png)

## 4. Estructura de contenidos

### 4.1. Categorías y etiquetas

Las entradas se organizaron con las siguientes taxonomías:

- **Categorías:** `Promociones`, `Eventos` y `Novedad`.

![Configuración de categorías](./imágenes/4.1.1.png)
- **Etiquetas:** `vino`, `menú`, `degustación`, `ofertas` y `singluten`.

![Configuración de etiquetas](./imágenes/4.1.2.png)

### 4.2. Páginas y menú principal

Se crearon las páginas que forman la estructura funcional del sitio y se incorporaron al menú principal:

1. **Inicio**, con la información de entrada y accesos a las funciones principales.
2. **Carta**, destinada a los platos y la encuesta.
3. **Reservas**, con la información y el formulario de reserva.
4. **Noticias**, como página de entradas.
5. **Contacto**, con los datos y el formulario de consulta.
6. **Sobre nosotros**, como página adicional creada con elementor.

![Páginas y menú principal](./imágenes/4.2.png)

### 4.3. Entradas y tipo de contenido personalizado `Platos`

Se publicaron tres entradas de noticias con sus categorías y etiquetas:

1. *Estrenamos nuestro Risotto Cremoso de Boletus y Trufa Negra* — `Novedad`; `menú`, `singluten`.
2. *Semana Gastronómica: 20% de descuento en experiencia de mediodía* — `Promociones`; `ofertas`, `menú`, `degustación`.
3. *Cena de Cata Privada: Grandes Reservas de Ribera y Rioja* — `Eventos`; `vino`, `degustación`.

Con **Custom Post Type UI** se registró el tipo de contenido personalizado `Platos`, con slug `platos` y soporte para **Título**, **Editor**, **Extracto** e **Imagen destacada**. Se publicaron:

- *Vieiras a la brasa con parmentier de coliflor trufada* — 22 €.
- *Solomillo de vaca madurada con reducción de vino tinto* — 28 €.
- *Texturas de chocolate 70% con AOVE y sal Maldon* — 9 €.

![Tipo de contenido personalizado Platos](./imágenes/4.3.png)

## 5. Widgets y configuración del tema

### 5.1. Pie de página y barra lateral

- Se añadió un widget de pie de página con el texto `Restaurante Gourmet Joel - 2025`.
![Widgets del pie de página y la barra lateral](./imágenes/5.1.png)
- En la barra lateral se incorporaron los widgets de **Buscador** y **Últimas entradas**.
- También se reservaron bloques RSS para mostrar contenidos externos de gastronomía.

## 6. Plugins y funcionalidades

Los plugins se instalaron y activaron desde **Plugins > Añadir nuevo**. Cada uno se configuró para una función concreta del sitio:

| Plugin o herramienta | Configuración realizada |
| --- | --- |
| **Smush** | Compresión automática de imágenes y activación de *Lazy Load*. Se comprobó la subida de archivos superiores a 2 MB después de ajustar `uploads.ini`. |
| **GTranslate / Weglot** | Selector de idioma con traducción automática al inglés. |
| **WP-Polls** | Encuesta «¿Cuál es tu plato favorito?» con cinco respuestas, insertada en `Carta` mediante `[poll id="1"]`. |
| **WPForms** | Formulario de contacto con Nombre, Apellidos, Edad, Correo electrónico y Mensaje. |
| **Five Star Restaurant Reservations** | Formulario de reservas con fecha, hora, número de comensales y datos de contacto. |
| **Elementor** | Edición de la página `Sobre nosotros` mediante bloques y contenedores. |
| **Custom Post Type UI** | Registro y gestión del CPT `Platos`, descrito en el apartado 4.3. |

![Plugins instalados y configurados](./imágenes/6.png)

## 7. Sindicación RSS

### 7.1. Feed propio

WordPress genera el feed nativo en [http://brasayraiz.bistro:8082/feed/](http://brasayraiz.bistro:8082/feed/). Se verificó que devuelve XML e incluye las tres entradas publicadas. El enlace se añadió al pie de página mediante el icono RSS.

### 7.2. Feeds externos

En **Apariencia > Widgets > Barra lateral principal** se configuraron dos bloques RSS externos, mostrando tres entradas de cada fuente:

- [Velocidad Cuchara](https://www.velocidadcuchara.com/feed/).
- [Directo al Paladar](https://feeds.weblogssl.com/directoalpaladar).

## 8. Localización y página de contacto

Desde el editor de la página **Contacto** se añadió un mapa de Google Maps centrado en:

`C/ Dolores Ibarruri 32, 46920, Mislata (Valencia)`

También se configuraron los datos de contacto y el horario del restaurante. La posición y el aspecto final del mapa se tratarán en la documentación de frontend.

## 9. Copias de seguridad y exportación

### 9.1. Copia con UpdraftPlus

Se instaló y configuró **UpdraftPlus**, vinculándolo con Google Drive. Se generó una copia completa que incluye:

- Base de datos.
- Plugins.
- Temas.
- Archivos subidos.

![Configuración de la copia de seguridad](./imágenes/9.png)
#### Importación a wordpress.com

Se ha importado la copia de seguridad a una página web con wordpress.com en la página [restaurante-jml.blog](http://restaurante-jml.blog)

![Configuración de la copia de seguridad](./imágenes/9.1.png)

### 9.2. Exportación XML

Desde **Herramientas > Exportar** se generó el [archivo XML](./copias_seguridad/brasaamprazbistrgourmet.WordPress.2026-11-06.xml) nativo de WordPress, incluyendo las entradas del sitio para facilitar su migración a otra instalación. El archivo XML se entrega junto con la práctica.

## 10. Conclusiones

La práctica deja desplegado un sitio WordPress funcional y documentado sobre Docker Compose. Se configuraron los servicios, usuarios, contenidos, plugins, formularios, feeds RSS y copias de seguridad, incorporando además medidas básicas de protección para las subidas multimedia. La exportación XML y los volúmenes persistentes permiten conservar y trasladar la información del sitio.

### 10.1. Verificación final

- Sitio web disponible en el puerto `8082`.
- phpMyAdmin disponible en el puerto `8083`.
- Formularios de contacto y reservas configurados.
- Feed RSS propio y feeds externos incorporados.
- Copia de seguridad y exportación XML generadas correctamente.