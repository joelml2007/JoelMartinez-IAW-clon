# UD4.2 · Trabajo cooperativo con suites SaaS: Consultoría Alpha ⇄ Beta

- **Módulo:** Implantación de Aplicaciones Web (IAW) — 2º ASIR (CIPFP Mislata · Curso 2026-27)
- **Alumno:** Joel Martínez López
- **Compañero/a de pareja (Beta):** `[COMPLETAR: Nombre y apellidos de tu compañero/a]`
- **Pareja cliente (Alpha · Google Workspace):** `[COMPLETAR: Nombres de los miembros de Alpha]`
- **Suite asignada:** Microsoft 365 (Excel Online / OneDrive)
- **Fecha de realización:** `[COMPLETAR: DD/MM/2026]`
- **Archivo Excel entregado:** [`archivos/Costes_y_plazos.xlsx`](./archivos/Costes_y_plazos.xlsx)

---

## Escenario y resumen del trabajo realizado

En esta práctica simulamos una consultoría entre dos parejas que trabajan con suites SaaS distintas: **Alpha** (Google Workspace) encarga a **Beta** (Microsoft 365) una aplicación de pedidos.

Como pareja **Beta**, hemos elaborado y compartido el presupuesto y cronograma del proyecto en Microsoft 365 (`Costes_y_plazos.xlsx`), aplicando fórmulas dinámicas, validación de datos, protección parcial de celdas y representación gráfica. Asimismo, documentamos la interacción colaborativa con los documentos de Alpha y la auditoría de permisos en ventana de incógnito.

---

## B1 · Hoja de costes con datos propios y cálculos automáticos (3 p)

### Contexto
Se ha creado el libro `Costes_y_plazos.xlsx` en **Excel de Microsoft 365** utilizando datos propios de tareas, perfiles y tarifas. El libro se estructura en dos hojas diferenciadas:

1. **Hoja `Tarifas` (`A1:B5`):** tabla maestra con los perfiles técnicos y su precio/hora.
2. **Hoja `Costes` (`A1:H8`):** desglose del proyecto donde únicamente se introducen manualmente las columnas `A` (Tarea), `B` (Perfil), `C` (Horas) y `F` (Semanas). El resto de columnas se calculan automáticamente mediante fórmulas:
   - **Columna `D` (`€/hora`):** `=BUSCARX(B2; Tarifas!$A$2:$A$5; Tarifas!$B$2:$B$5; "")`
   - **Columna `E` (`Coste`):** `=C2*D2`
   - **Columna `G` (`% coste`):** `=E2/$E$8`
   - **Columna `H` (`Aviso`):** `=SI(C2>40; "Revisar"; "OK")`
   - **Fila `8` (`TOTAL`):** `=SUMA(C2:C7)`, `=SUMA(E2:E7)`, `=SUMA(F2:F7)` y `=SUMA(G2:G7)`.

*(Nota: si modificaste las tareas o precios respecto a la propuesta base, actualiza los valores de la tabla siguiente).*

| Tarea | Perfil | Horas | €/hora | Coste | Semanas | % coste | Aviso |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Análisis de arquitectura y BD | Arquitecto Cloud | 20 | 55 € | 1.100 € | 1 | 11,94 % | OK |
| Prototipado de pantallas de pedidos | Especialista UI/UX | 30 | 38 € | 1.140 € | 1,5 | 12,38 % | OK |
| Desarrollo Backend y API REST | Desarrollador Full-Stack | 55 | 42 € | 2.310 € | 2,5 | 25,08 % | Revisar |
| Desarrollo Frontend y carrito | Desarrollador Full-Stack | 45 | 42 € | 1.890 € | 2 | 20,52 % | Revisar |
| Integración pasarela y despliegue | Arquitecto Cloud | 30 | 55 € | 1.650 € | 1,5 | 17,92 % | OK |
| Pruebas funcionales y de carga | Ingeniero QA | 35 | 32 € | 1.120 € | 1,5 | 12,16 % | OK |
| **TOTAL** | | **215** | | **9.210 €** | **10** | **100,00 %** | |

### Evidencia

![Hoja Costes con datos propios y fórmulas visibles](./img/B1_hoja_calculos.png)

*La hoja muestra las tareas, tarifas y cálculos automáticos del presupuesto.*

### Deducción técnica
Centralizar los precios por hora en la hoja `Tarifas` y enlazarlos con `BUSCARX` utilizando referencias absolutas (`$A$2:$A$5` y `$E$8`) elimina la duplicidad de datos y evita errores al arrastrar fórmulas. Ante cualquier ajuste de horas o actualización de tarifas, el coste por tarea, el presupuesto total, el peso porcentual y la alerta automática de tareas críticas (> 40 h) se recalculan de forma inmediata y coherente.

---

## B2 · Lista desplegable de perfiles (1,5 p)

### Contexto
Para evitar errores tipográficos al asignar perfiles en la hoja `Costes`, se ha aplicado una regla de **Validación de datos** de tipo *Lista* sobre el rango `B2:B7`, apuntando dinámicamente al rango `=Tarifas!$A$2:$A$5`.

### Evidencia

![Lista desplegable de perfiles en la columna B](./img/B2_lista_desplegable.png)

*El menú desplegable permite seleccionar un perfil válido para cada tarea.*

### Deducción técnica
La validación mediante lista desplegable impone integridad referencial entre ambas hojas. Si un colaborador o el cliente Alpha intentara escribir manualmente un perfil inexistente o con una errata (por ejemplo, un espacio extra o una mayúscula distinta), Excel rechaza la entrada y evita que `BUSCARX` devuelva celdas vacías o errores de cálculo en el presupuesto.

---

## B3 · Hoja protegida salvo columnas A, B, C y F (1,5 p)

### Contexto
Con el objetivo de compartir el libro con permiso de **editor** sin exponer la lógica de cálculo, se han desbloqueado únicamente las columnas de entrada de datos (`A2:C7` y `F2:F7`) en *Formato de celdas → Protección*, manteniendo bloqueadas las columnas con fórmulas (`D`, `E`, `G`, `H`) y la fila de totales (`8`). A continuación se activó **Revisar → Proteger hoja** y se realizaron dos comprobaciones: intentar sobrescribir manualmente el coste en `E4` y modificar las horas en `C2`.

### Evidencia


![Aviso de Excel al intentar modificar una celda protegida](./img/B3_hoja_protegida.png)

*Excel bloquea la edición de una celda que contiene una fórmula protegida.*

### Deducción técnica
Al proteger la hoja de forma selectiva, Excel impide cualquier alteración accidental o intencionada sobre los precios por hora, las fórmulas y los totales, mientras permite editar los campos de entrada (`Tarea`, `Perfil`, `Horas` y `Semanas`) recalculando automáticamente el resultado. De este modo, el cliente puede simular distintos escenarios de esfuerzo y plazo sin riesgo de romper el modelo presupuestario.

---

## B4 · Gráfico circular del coste por tarea y su lectura (1,5 p)

### Contexto
Se ha insertado un gráfico circular 2D vinculado a los rangos `A2:A7` (Tarea) y `E2:E7` (Coste) para ofrecer una lectura ejecutiva e inmediata del reparto económico del proyecto (presupuesto total de **9.210 €** y **215 horas** distribuidas en **10 semanas**).

### Evidencia

![Gráfico circular de distribución del coste por tarea](./img/B4_grafico_circular.png)

*El gráfico compara el peso de cada tarea en el coste total del proyecto.*

### Deducción y lectura de datos

El gráfico evidencia que **Desarrollo Backend y API REST** es la partida de mayor impacto económico con **2.310 € (25,08 % del total)**, seguida de **Desarrollo Frontend y carrito** con **1.890 € (20,52 %)**. Entre ambas tareas de desarrollo absorben casi la mitad del presupuesto (**45,60 %**) y coinciden con las únicas partidas marcadas con el aviso `"Revisar"` por superar las 40 horas. En contraste, el análisis inicial (**11,94 %**) y las pruebas QA (**12,16 %**) representan una fracción menor. Esto indica que cualquier desviación en la fase de desarrollo tendrá el mayor efecto sobre el coste y el plazo, por lo que conviene validar bien los requisitos con Alpha antes de comenzar la implementación.

---

## B5 · Compartición, reunión en Meet y colaboración en los documentos de Alpha (1,5 p)

### Contexto

Para coordinar el trabajo entre ambas parejas y completar las fases de colaboración entre Microsoft 365 y Google Workspace, se han llevado a cabo las siguientes acciones:

1. **Compartición de la hoja de cálculo `Costes_y_plazos.xlsx`:** desde Microsoft 365 se ha compartido el libro con el grupo Alpha asignando el rol de **editor** y restringiendo el acceso únicamente a sus cuentas específicas.
2. **Creación y compartición de la reunión en Google Meet:** se ha creado el evento/reunión en Google Meet para el `14:00`, configurando la invitación con aviso previo, adjuntando el enlace a la hoja de costes y compartiendo la convocatoria con los integrantes de Alpha y Beta (conectándose los 4 miembros).
3. **Documento `Requisitos del software`:** se ha revisado el documento de Alpha y publicado un comentario con `@mención` dirigido a `Carlos Vlad` preguntando/aclarando: *«`La duración de la fase 1 en los requisitos`»*.
4. **Acta `Acuerdo de colaboración`:** se ha activado el **modo sugerencia** en el acta y se ha propuesto la siguiente modificación en el acuerdo nº `3`: *«`Acortar la ventana de tiempo para responder al formulario de seguimiento`»*.
5. **Formulario de Google Forms:** cada miembro de Beta ha respondido a las 4 preguntas del formulario enviado por Alpha.

### Evidencias

![Hoja Costes_y_plazos.xlsx compartida con permiso de editor a Alpha](./img/B5a_compartir_excel.png)

*La captura muestra el libro compartido con el grupo Alpha como editor.*

![Evento en Google Calendar con enlace a la hoja de costes](./img/B5e_evento_calendario.png)

*El evento de Calendar incluye la convocatoria y el enlace a la hoja de costes.*

![Reunión en Google Meet creada y compartida con el grupo Alpha](./img/B5b_reunion_meet.png)

*La reunión de Meet se creó y compartió con los participantes de ambos grupos.*

![Comentario con mención en Requisitos del software](./img/B5c_comentario_mencion.png)

*El comentario incluye una mención para consultar un requisito con su responsable.*

![Cambio propuesto en modo sugerencia en el acta Acuerdo de colaboración](./img/B5d_sugerencia_acta.png)

*La propuesta de cambio queda registrada en el acta como sugerencia.*

![Formulario completado por los miembros de Beta](./img/B5f_formulario_seguimiento_1.jpeg)

*Primera captura de las respuestas de Beta al formulario de seguimiento.*

![Formulario completado por los miembros de Beta](./img/B5f_formulario_seguimiento_2.jpeg)

*Segunda captura de las respuestas de Beta al formulario de seguimiento.*

![Notas en keep](./img/B5g_notas_keep.jpeg)

*Las notas de Keep recogen información útil para coordinar el trabajo.*

### Deducción técnica

Compartir `Costes_y_plazos.xlsx` de forma restringida con permiso de editor permite a ambos equipos trabajar sobre una única fuente de verdad sin duplicar archivos por correo, manteniendo intactas las fórmulas gracias a la protección de la hoja. La creación y compartición del evento de Google Meet centraliza la convocatoria y los enlaces de trabajo en un solo punto, facilitando la coordinación síncrona. Por último, la `@mención` vincula cada duda a un fragmento exacto del documento notificando al responsable de Alpha, mientras que el **modo sugerencia** permite negociar cambios en el acta mostrando exactamente qué se añade o elimina sin sobrescribir el texto original hasta su aprobación explícita.


---

## B6 · Prueba de permisos en ventana de incógnito (1 p)

### Contexto
Para verificar el control de acceso sobre `Costes_y_plazos.xlsx` en Microsoft 365, se ejecutó una auditoría en tres fases utilizando el enlace del excel (https://1drv.ms/x/c/983e0915c8dfc212/IQDzwGN4l51oRpu12RJqfwg5Af3raw2Qz8mdOBy-mFmRm1k):
1. Apertura del enlace del archivo **restringido** (solo cuentas autorizadas) en una ventana de incógnito del navegador.
2. Cambio temporal de la configuración del vínculo a **«Cualquier persona que tenga el vínculo»** y repetición del acceso desde la ventana de incógnito. Se debe crear un vinculo nuevo de tipo enlace público para poder hacer este paso. 
3. Reversión inmediata de los permisos a **restringido** (solo personas específicas).

### Evidencias

![Acceso denegado o solicitud de inicio de sesión en incógnito estando restringido](./img/B6a_incognito_restringido.png)

*Con el acceso restringido, la ventana de incógnito solicita iniciar sesión o deniega el acceso.*

![Acceso abierto sin autenticación en incógnito con cualquiera con el enlace](./img/B6b_incognito_publico.png)

*Al habilitar el enlace público, el archivo se abre sin autenticación.*

![Borrado de los permisos de enlace público](./img/B6c_permisos_borrados.png)

*Se elimina el vínculo público para retirar el acceso anónimo.*

![Confirmación de permisos restaurados a acceso restringido](./img/B6d_permisos_restringidos.png)

*La configuración final confirma que el archivo vuelve a estar restringido.*

### Deducción técnica (riesgo de «cualquiera con el enlace»)
Al habilitar la opción **«cualquiera con el enlace»**, la seguridad del archivo deja de basarse en la identidad autenticada del usuario y pasa a depender únicamente de que la URL no se filtre. Si el enlace se reenvía por error, queda guardado en un historial compartido o se expone en un chat, cualquier persona ajena a la organización puede consultar información confidencial (como tarifas internas y costes del proyecto) sin iniciar sesión. Si además se otorgó permiso de edición, un tercero anónimo podría alterar o destruir datos sin dejar constancia de autoría real en el historial de versiones.

---

## Autoevaluación

1. **¿Qué diferencia hay entre rol *comentarista* y *modo sugerencia*?**
   El rol **comentarista** es un *permiso de acceso* asignado a un usuario sobre un archivo que le impide editar el texto directamente (solo puede dejar comentarios o proponer cambios). El **modo sugerencia** es un *modo de trabajo* dentro del editor que puede activar incluso un usuario con permiso de **editor** para proponer modificaciones visibles y reversibles que no alteran el documento definitivo hasta que el autor las acepta o rechaza.

2. **¿Qué riesgo tiene «cualquiera con el enlace»?**
   Elimina el requisito de autenticación: cualquier persona que reciba o intercepte la URL puede acceder al contenido de forma anónima, provocando fugas de información confidencial (presupuestos, contratos o datos personales) y, en caso de habilitar edición, modificaciones no autorizadas sin trazabilidad de quién realizó el cambio.

3. **¿Qué haría falta para no depender de Google ni de Microsoft?**
   Habría que desplegar una **infraestructura propia autoalojada** (en un servidor local o VPS controlado por la organización) utilizando software de **código abierto** como **Nextcloud Hub** u **ownCloud** para el almacenamiento y gestión de usuarios, integrado con un motor ofimático web libre como **ONLYOFFICE Docs** o **Collabora Online**. Además, la organización debería asumir la administración técnica: dominio, certificados SSL/TLS, actualizaciones de seguridad, gestión de permisos y copias de seguridad.

---

## Estructura de la entrega en Git

```text
UD4/UD4.2_Alpha-Beta/
├── README.md
├── img/
│   ├── B1_hoja_calculos.png
│   ├── B2_lista_desplegable.png
│   ├── B3_hoja_protegida.png
│   ├── B4_grafico_circular.png
│   ├── B5a_comentario_mencion.png      # (o B5_compartido_con_alpha.png en Opción B)
│   ├── B5b_sugerencia_acta.png         # (o B5_intento_contacto_alpha.png en Opción B)
│   ├── B6a_incognito_restringido.png
│   ├── B6b_incognito_publico.png
│   └── B6c_permisos_restringidos.png
└── archivos/
    └── Costes_y_plazos.xlsx
```