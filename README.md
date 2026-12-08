# Hola, soy Daniel Pérez

**Desarrollador de sistemas de gestión y logística** · VBA · SQL Server · C# · PHP · Python · Odoo — Mollet del Vallès (Barcelona)

Llevo más de 15 años desarrollando. Empecé casi por necesidad: hacía falta una herramienta para ubicar los productos del almacén y acabé haciéndola yo en Access. Desde entonces no he parado. Hoy soy el responsable de IT de la empresa y el único perfil técnico, así que me toca de todo: desarrollo, sistemas, redes, soporte a los compañeros y a los clientes que usan mis aplicaciones, y el mantenimiento de equipos y servidores.

Mi base es Access/VBA y SQL Server, y sobre ella he construido APIs, servicios en C#, aplicaciones para PDAs, integraciones con Hacienda (VeriFactu) y la implantación de Odoo 18. Trabajo con asistentes de IA para escribir código más rápido; el diseño, la revisión y la validación de todo lo que llega a producción son míos.

Estoy abierto a nuevas oportunidades en desarrollo y consultoría técnica (ERP, integraciones, Odoo), en la zona de Barcelona o en remoto.

---

### Proyectos

**Servicio de facturación VeriFactu** — C# · .NET · Odoo 18 · *en desarrollo*

Con VeriFactu, las facturas tienen que llegar a Hacienda, y las nuestras salen de un ERP en Access 97 que no se puede rehacer de un día para otro. Así que he montado un servicio de Windows con cola que las lleva hasta la AEAT: Access → servicio Windows → Odoo → VeriFactu → AEAT. Por el camino respeta la numeración correlativa de cada serie y recoge la respuesta de Hacienda. Es el proyecto del que más orgulloso estoy, y el que más capas tiene.

**Integración de expediciones con la central de transporte** — C# · .NET · multihilo · *en producción*

Una aplicación de escritorio conectada al web service de la red de transporte. Las expediciones entran por tres vías: a mano, con drag and drop de ficheros o con una importación automática por temporizador que se ejecuta cada cierto tiempo, en directo o en diferido. Para leer cada fichero, la aplicación usa filtros configurables: filtros de mapeo que definen qué dato del fichero corresponde a cada campo de la expedición, tanto en el drag and drop como en el temporizador. Se cargan y se modifican por la UI, así que la aplicación se adapta según la necesidad. También permite eliminar y reetiquetar expediciones y seguir su trazabilidad. Está hecha por capas, es multihilo y se actualiza sola con su propio sistema de actualizaciones automáticas, para que todos los puestos estén en la última versión. Funciona desde marzo de 2026 en cuatro equipos de la empresa y en seis puestos de distintos clientes, y el número sigue creciendo.

**API de integración de pedidos** — PHP · SQL Server · MySQL · Firebase · *en producción*

Por aquí entran los pedidos: los que manda por cola el ERP de un cliente y los del portal B2B de la empresa. La API valida los datos, controla el stock, calcula el coste del envío, guarda el pedido en nuestra base de datos y avisa a las PDAs del almacén con una notificación. Funciona cada día. Creció a medida que hacía falta, y si la hiciera hoy la organizaría de otra forma.

**App de almacén para PDAs** — C# · Xamarin.Forms · SQL Server · *en producción*

La aplicación que usan los operarios en las PDAs para las salidas de mercancía: stock, ubicaciones, etiquetas y tracking. La hice yo solo, a base de buscar y probar, y sigue en producción.

**Implantación de Odoo 18** — Python · Odoo 18 · XML · *desde enero de 2026, ahora en pausa*

Empecé llevando la implantación como responsable interno del proyecto y enlace técnico con el proveedor externo. Por el camino, la empresa decidió hacer el desarrollo internamente y me tocó a mí, aprendiendo sobre la marcha. Hasta ahora he hecho la personalización de contactos (res.partner) y productos (product.template) con herencia de modelos y vistas, y había empezado con los permisos de los usuarios del portal web. Está en pausa hasta terminar VeriFactu, que ahora es la prioridad.

**Mantenimiento y migración de sistemas heredados** — Access 97 · VBA · SQL Server · PHP · *en curso*

También mantengo código que no escribí yo. El ERP de facturación del anterior informático, en Access 97: me he leído su código (genera las series de facturas a partir de las líneas de pedido) y lo estoy pasando a Access actual con SQL Server. Las tablas de facturas ya están en tablas espejo en SQL Server, que es de donde tira el servicio de VeriFactu. Y el portal B2B, en PHP 5.6, del que estoy haciendo la versión nueva en PHP 8, esta vez bien estructurada.

**Sistema de almacén y orquestación** — Access/VBA · SQL Server · Python · *desde 2007*

Por aquí empezó todo, en 2007. Empecé haciendo una herramienta para ubicar productos y, con el tiempo, fue creciendo: control de stock, ubicaciones, validación de pedidos, importaciones e integración con el portal mediante ODBC y MySQL. Hoy es el motor logístico de la empresa y sigue evolucionando: también calcula los costes que se facturan de los pedidos que entran por la API. En 2025 le añadí la importación de pedidos por OCR para la empresa de transporte, con scripts en Python integrados con la central, que quitan mucho trabajo manual. Ahora estoy validando un motor nuevo para las tarifas de transporte.

**[ERP de suministros informáticos](https://github.com/Dperez0209/erp-suministros-flask)** — Python · Flask · SQLAlchemy · MySQL · *código disponible*

Proyecto personal de formación en Python: una aplicación web para gestionar productos, proveedores y usuarios con roles, que avisa cuando un producto baja de su stock mínimo. Es el único proyecto con el código a la vista; el resto pertenece a la empresa.

> El código de los proyectos de la empresa no es público, pero cualquiera de ellos lo puedo explicar con detalle en una entrevista.

---

### Tecnologías

- **Principal:** VBA · Access · SQL Server · SQL
- **Uso habitual:** C# · .NET · PHP · Python
- **En proyectos concretos:** Xamarin.Forms · Flask · Odoo · Firebase · Docker
- **Herramientas:** Git · APIs REST / XML-RPC · asistentes de IA (Copilot, Claude) · Visual Studio Code · Visual Studio 2026

### Formación

- Programación en Python · Tokio School (2026)
- Cisco Networking Academy · Essentials 1

---

### Contacto

Si crees que puedo encajar en tu equipo, escríbeme a [pereznavarrodaniel@gmail.com](mailto:pereznavarrodaniel@gmail.com). También tienes mi web en [dperez0209.github.io](https://dperez0209.github.io).
