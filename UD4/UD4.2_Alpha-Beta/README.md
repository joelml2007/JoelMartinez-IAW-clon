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

> 📸 **[COMPLETAR: Sustituir por tu captura en `img/B1_hoja_calculos.png` donde se vea la hoja `Costes` completa y la barra de fórmulas mostrando `BUSCARX`, `% coste` con `$` o `SI`]**

![Hoja Costes con datos propios y fórmulas visibles](./img/B1_hoja_calculos.png)

### Deducción técnica
Centralizar los precios por hora en la hoja `Tarifas` y enlazarlos con `BUSCARX` utilizando referencias absolutas (`$A$2:$A$5` y `$E$8`) elimina la duplicidad de datos y evita errores al arrastrar fórmulas. Ante cualquier ajuste de horas o actualización de tarifas, el coste por tarea, el presupuesto total, el peso porcentual y la alerta automática de tareas críticas (> 40 h) se recalculan de forma inmediata y coherente.

---

## B2 · Lista desplegable de perfiles (1,5 p)

### Contexto
Para evitar errores tipográficos al asignar perfiles en la hoja `Costes`, se ha aplicado una regla de **Validación de datos** de tipo *Lista* sobre el rango `B2:B7`, apuntando dinámicamente al rango `=Tarifas!$A$2:$A$5`.

### Evidencia

> 📸 **[COMPLETAR: Sustituir por tu captura en `img/B2_lista_desplegable.png` con el menú desplegable abierto en la columna B mostrando los perfiles de `Tarifas`. Opcionalmente añade una segunda captura del aviso de error al escribir un perfil inexistente.]**

![Lista desplegable de perfiles en la columna B](./img/B2_lista_desplegable.png)

### Deducción técnica
La validación mediante lista desplegable impone integridad referencial entre ambas hojas. Si un colaborador o el cliente Alpha intentara escribir manualmente un perfil inexistente o con una errata (por ejemplo, un espacio extra o una mayúscula distinta), Excel rechaza la entrada y evita que `BUSCARX` devuelva celdas vacías o errores de cálculo en el presupuesto.

---

## B3 · Hoja protegida salvo columnas A, B, C y F (1,5 p)

### Contexto
Con el objetivo de compartir el libro con permiso de **editor** sin exponer la lógica de cálculo, se han desbloqueado únicamente las columnas de entrada de datos (`A2:C7` y `F2:F7`) en *Formato de celdas → Protección*, manteniendo bloqueadas las columnas con fórmulas (`D`, `E`, `G`, `H`) y la fila de totales (`8`). A continuación se activó **Revisar → Proteger hoja** y se realizaron dos comprobaciones: intentar sobrescribir manualmente el coste en `E4` y modificar las horas en `C2`.

### Evidencia

> 📸 **[COMPLETAR: Sustituir por tu captura en `img/B3_hoja_protegida.png` mostrando el aviso de Excel al intentar editar una celda con fórmula (columna D, E, G o H).]**

![Aviso de Excel al intentar modificar una celda protegida](./img/B3_hoja_protegida.png)

### Deducción técnica
Al proteger la hoja de forma selectiva, Excel impide cualquier alteración accidental o intencionada sobre los precios por hora, las fórmulas y los totales, mientras permite editar los campos de entrada (`Tarea`, `Perfil`, `Horas` y `Semanas`) recalculando automáticamente el resultado. De este modo, el cliente puede simular distintos escenarios de esfuerzo y plazo sin riesgo de romper el modelo presupuestario.

---

## B4 · Gráfico circular del coste por tarea y su lectura (1,5 p)

### Contexto
Se ha insertado un gráfico circular 2D vinculado a los rangos `A2:A7` (Tarea) y `E2:E7` (Coste) para ofrecer una lectura ejecutiva e inmediata del reparto económico del proyecto (presupuesto total de **9.210 €** y **215 horas** distribuidas en **10 semanas**).

### Evidencia

> 📸 **[COMPLETAR: Sustituir por tu captura en `img/B4_grafico_circular.png` donde se vea el gráfico circular junto a la tabla de costes.]**

![Gráfico circular de distribución del coste por tarea](./img/B4_grafico_circular.png)

### Deducción y lectura de datos
*(Nota: ajusta los nombres de tareas y porcentajes si cambiaste los datos del Excel).*

El gráfico evidencia que **Desarrollo Backend y API REST** es la partida de mayor impacto económico con **2.310 € (25,08 % del total)**, seguida de **Desarrollo Frontend y carrito** con **1.890 € (20,52 %)**. Entre ambas tareas de desarrollo absorben casi la mitad del presupuesto (**45,60 %**) y coinciden con las únicas partidas marcadas con el aviso `"Revisar"` por superar las 40 horas. En contraste, el análisis inicial (**11,94 %**) y las pruebas QA (**12,16 %**) representan una fracción menor. Esto indica que cualquier desviación en la fase de desarrollo tendrá el mayor efecto sobre el coste y el plazo, por lo que conviene validar bien los requisitos con Alpha antes de comenzar la implementación.

---

## B5 · Colaboración en los documentos de Alpha (1,5 p)

> ⚠️ **[INSTRUCCIÓN ANTES DE ENTREGAR: Conserva únicamente la Opción A si la pareja Alpha te compartió sus documentos, o borra la Opción A y conserva la Opción B si Alpha no respondió.]**

### Opción A · Colaboración completada con Alpha (Google Workspace)

#### Contexto
Tras compartir nuestro libro `Costes_y_plazos.xlsx` con permiso de **editor** únicamente para las cuentas de Alpha, hemos participado en sus recursos compartidos de Google Workspace:
1. **Documento `Requisitos del software`:** se ha revisado el contenido y publicado un comentario con `@mención` dirigido a `[COMPLETAR: @nombre_compañero_Alpha]` preguntando/aclarando: *«`[COMPLETAR: copia aquí el texto de tu comentario]`»*.
2. **Reunión y acta `Acuerdo de colaboración`:** tras asistir a la videollamada en Google Meet el `[COMPLETAR: fecha y hora]` con los 4 integrantes conectados, se activó el **modo sugerencia** en el acta y se propuso la siguiente modificación en el acuerdo nº `[COMPLETAR: 1, 2 o 3]`: *«`[COMPLETAR: explica brevemente el cambio propuesto]`»*.
3. **Formulario de Google Forms:** cada miembro de Beta respondió a las 4 preguntas del formulario enviado por Alpha.

#### Evidencias

> 📸 **[COMPLETAR: Sustituir por tus capturas en `img/B5a_comentario_mencion.png` (comentario con `@mención` en Requisitos) y `img/B5b_sugerencia_acta.png` (cambio propuesto en modo sugerencia en el Acta).]**

![Comentario con mención en Requisitos del software](./img/B5a_comentario_mencion.png)

![Cambio propuesto en modo sugerencia en el acta Acuerdo de colaboración](./img/B5b_sugerencia_acta.png)

#### Deducción técnica
La `@mención` dentro del comentario vincula la consulta directamente a un fragmento concreto del documento y notifica al responsable de Alpha, manteniendo la trazabilidad dentro del propio archivo sin dispersar conversaciones por correo. Por su parte, el **modo sugerencia** permite negociar modificaciones en un documento de acuerdos mostrando exactamente qué se añade o elimina sin sobrescribir el texto original hasta que el autor lo apruebe o rechace de forma explícita.

---

### Opción B · Contingencia: documentación del intento (si Alpha no responde)

#### Contexto
Desde la pareja Beta se ha completado la compartición de `Costes_y_plazos.xlsx` con permiso de **editor** para las cuentas de Alpha y se ha contactado con ellos el `[COMPLETAR: fecha y hora]` a través de `[COMPLETAR: correo electrónico / Teams / Aules]` solicitando acceso a los documentos *«Requisitos del software»* y *«Acuerdo de colaboración»*, así como el enlace a la reunión de Meet y al formulario, sin haber recibido acceso ni respuesta antes del cierre de la entrega.

#### Evidencias

> 📸 **[COMPLETAR: Sustituir por tus capturas en `img/B5_compartido_con_alpha.png` (panel de compartir de Excel mostrando el permiso de editor enviado a Alpha) y `img/B5_intento_contacto_alpha.png` (mensaje/correo enviado con fecha y hora visibles solicitando acceso).]**

![Excel compartido con permiso de editor a la pareja Alpha](./img/B5_compartido_con_alpha.png)

![Solicitud de acceso enviada a la pareja Alpha](./img/B5_intento_contacto_alpha.png)

#### Deducción técnica
Aunque las suites SaaS permiten coedición en tiempo real entre equipos, el trabajo colaborativo depende de la gestión oportuna de permisos y de la coordinación entre ambas partes. Documentar la compartición de nuestro archivo y la solicitud de acceso en plazo acredita la disponibilidad operativa de Beta para ejecutar las fases de revisión, sugerencia y respuesta.

---

## B6 · Prueba de permisos en ventana de incógnito (1 p)

### Contexto
Para verificar el control de acceso sobre `Costes_y_plazos.xlsx` en Microsoft 365, se ejecutó una auditoría en tres fases:
1. Apertura del enlace del archivo **restringido** (solo cuentas autorizadas) en una ventana de incógnito del navegador.
2. Cambio temporal de la configuración del vínculo a **«Cualquier persona que tenga el vínculo»** y repetición del acceso desde la ventana de incógnito.
3. Reversión inmediata de los permisos a **restringido** (solo personas específicas).

### Evidencias

> 📸 **[COMPLETAR: Sustituir por tus 3 capturas: `img/B6a_incognito_restringido.png`, `img/B6b_incognito_publico.png` e `img/B6c_permisos_restringidos.png`.]**

![Acceso denegado o solicitud de inicio de sesión en incógnito estando restringido](./img/B6a_incognito_restringido.png)

![Acceso abierto sin autenticación en incógnito con cualquiera con el enlace](./img/B6b_incognito_publico.png)

![Confirmación de permisos restaurados a acceso restringido](./img/B6c_permisos_restringidos.png)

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