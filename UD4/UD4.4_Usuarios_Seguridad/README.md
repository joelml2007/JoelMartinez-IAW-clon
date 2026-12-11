# UD4.4: Usuarios, carpetas compartidas y 2FA

## Objetivo de la práctica

Documentar la configuración de usuarios y grupos, la asignación de cuotas y las pruebas de acceso a carpetas compartidas en Nextcloud.

## Parte A: usuarios, grupos y cuotas

### Grupos y usuarios

Se crearon los grupos `Direccion`, `Ventas` y `Tecnico`, además del usuario `dir_marta` desde la interfaz web. Los usuarios `ven_luis`, `ven_ana` y `tec_pablo` se crearon desde el terminal con el comando `occ`.

Los usuarios creados tuvieron los siguientes datos:

| Usuario | Nombre mostrado | Grupo | Cuota |
|---|---|---|---|
| `dir_marta` | Marta | `Direccion` | Sin cambio |
| `ven_luis` | Luis García | `Ventas` | Sin cambio |
| `ven_ana` | Ana | `Ventas` | 10 MB |
| `tec_pablo` | Pablo | `Tecnico` | Sin cambio |

![Cuentas y grupos creados en Nextcloud](./img/a.1.web.png)

**Contexto:** se creó `dir_marta` desde la sección de cuentas de Nextcloud y se comprobó que los grupos `Direccion`, `Ventas` y `Tecnico` estaban disponibles.

**Deducción:** la web permite crear el usuario directivo y organizar las cuentas por áreas. La separación en grupos facilitará compartir recursos con varias personas sin configurar permisos uno por uno.

![Creación de Luis por terminal](./img/a.2.user-luis.png)

**Contexto:** se añadió `ven_luis` con el nombre mostrado Luis García y se asignó al grupo `Ventas`.

**Deducción:** el usuario quedó creado correctamente y asociado al grupo. Al pertenecer a `Ventas`, podrá utilizar los recursos compartidos con ese grupo.

![Creación de Ana por terminal](./img/a.2.user-ana.png)

**Contexto:** se añadió `ven_ana` con el nombre mostrado Ana y se asignó al grupo `Ventas`.

**Deducción:** el alta por terminal muestra el usuario creado y el grupo asignado. Esta cuenta se utilizará para probar una cuota pequeña.

![Creación de Pablo por terminal](./img/a.2.user-pablo.png)

**Contexto:** se añadió `tec_pablo` con el nombre mostrado Pablo y se asignó al grupo `Tecnico`.

**Deducción:** Pablo pertenece únicamente al grupo técnico en el momento de esta prueba. Por ello no debe tener acceso automático a la carpeta `Ventas`.

### Cuota de Ana

Se configuró una cuota de 10 MB para `ven_ana`:

```bash
occ user:setting ven_ana files quota "10 MB"
occ user:info ven_ana
```

![Comprobación de la cuota de Ana](./img/a.3.quota-ana.png)

**Contexto:** después de configurar la cuota, se consultó la información de `ven_ana` con `occ`.

**Deducción:** la salida muestra la cuota de 10 MB y el grupo `Ventas`. La configuración permite comprobar el principio de cuota: Ana tiene un límite pequeño de almacenamiento, aunque pertenezca al mismo grupo que Luis.

## Parte B: carpetas compartidas

### Acceso a Ventas

Como `dir_marta`, se creó la carpeta `Ventas` y se compartió con el grupo `Ventas` con permiso de edición.

![Luis accede a Ventas](./img/b.ven_luis.crear.png)

**Contexto:** con una sesión iniciada como `ven_luis`, se abrió la carpeta compartida `Ventas`.

**Deducción:** Luis puede entrar en `Ventas`, ya que el recurso está compartido con su grupo y tiene permiso de edición. Se comprobó el acceso con una sesión independiente.

El permiso de edición es necesario para este equipo porque sus miembros pueden crear contenido dentro de la carpeta. Sin embargo, no implica que puedan modificar recursos compartidos con un nivel de permiso más restrictivo.

### Acceso de lectura a Normativa

La carpeta `Normativa` se compartió con los grupos `Ventas` y `Tecnico` únicamente con permiso de lectura.

![Luis intenta borrar Normativa](./img/b.ven_luis.borrar.png)

**Contexto:** iniciada la sesión como `ven_luis`, se seleccionó `normativa.md`, contenido dentro de `Normativa`, y se abrió el menú de acciones.

**Deducción:** Luis puede seleccionar la carpeta compartida, pero no tiene permiso para eliminar su contenido. Este resultado aplica mínimo privilegio: los comerciales pueden consultar la normativa, pero no cambiarla.

### Acceso de Pablo a la carpeta Ventas

![Pablo no tiene acceso a Ventas](./img/b.tec_pablo.png)

**Contexto:** se inició una sesión independiente como `tec_pablo` y se consultó el listado de archivos.

**Deducción:** Pablo ve `Normativa`, porque esa carpeta está compartida con el grupo `Tecnico`, pero no encuentra `Ventas`. Esto confirma que la carpeta no se compartió con `Tecnico` y que el grupo controla el acceso.

### Enlace público para Catalogo.pdf

Como `dir_marta`, se creó un enlace público protegido con contraseña para `Catalogo.pdf`.

![Enlace público protegido de Catalogo.pdf](./img/b.catalogo.png)

**Contexto:** se abrió `Catalogo.pdf` mediante un enlace público compartido.

**Deducción:** el enlace requiere acceso sin iniciar sesión en Nextcloud y ofrece la descarga a los usuarios que conozcan la contraseña. La contraseña y la caducidad son controles adecuados para compartir el catálogo con una persona ajena a la organización.

### Prueba de la cuota de Ana

![Rechazo de una subida por superar la cuota](./img/b.ven_ana.cuota.png)

**Contexto:** iniciada la sesión como `ven_ana`, se intentó subir un archivo con una versión que superaba el límite disponible.

**Deducción:** Nextcloud mostró que no había suficiente espacio libre y produjo un error durante la subida. Como la cuota de Ana es de 10 MB, no puede almacenar un archivo de 15 MB. La captura demuestra que el límite se aplica al almacenamiento real de la cuenta.

## Análisis de seguridad

### Mínimo privilegio

El principio de mínimo privilegio consiste en conceder únicamente los permisos necesarios para realizar una tarea.

En esta práctica:

- `Ventas` puede editar `Ventas`.
- `Ventas` y `Tecnico` pueden leer `Normativa`, pero no modificarla.
- `Tecnico` no tiene acceso a `Ventas`.
- El catálogo público necesita contraseña para evitar acceso anónimo sin control.

### Ventajas de compartir con grupos

Compartir con grupos evita configurar cada permiso persona por persona. Si se incorpora un nuevo comercial al grupo `Ventas`, recibe automáticamente el acceso definido para ese grupo. Si el empleado deja el equipo, retirar su cuenta elimina su acceso sin tener que revisar cada carpeta compartida.

## Comandos utilizados

```bash
occ user:add --display-name="Luis García" --group=Ventas ven_luis
occ user:add --display-name="Ana" --group=Ventas ven_ana
occ user:add --display-name="Pablo" --group=Tecnico tec_pablo
occ user:setting ven_ana files quota "10 MB"
occ user:list
occ user:info ven_ana
```