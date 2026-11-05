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
