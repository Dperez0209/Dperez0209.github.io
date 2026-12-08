# Hola, soy Daniel Pérez

**Desarrollador de sistemas de gestión y logística** · VBA · SQL Server · C# · PHP · Python · Odoo — Mollet del Vallès (Barcelona)

Llevo más de 15 años desarrollando. Empecé casi por necesidad: hacía falta una herramienta para ubicar los productos del almacén y acabé haciéndola yo en Access. Hoy soy el único perfil técnico de la empresa: desarrollo, sistemas, redes y soporte a compañeros y clientes.

Entre 2022 y 2024 trabajé como capataz en una empresa de transporte terrestre, sin dejar la colaboración técnica externa con Flash & Iris; de ahí me quedó el conocimiento del transporte. Desde 2024 estoy de nuevo en plantilla y, desde mayo de 2025, como técnico de sistemas y desarrollo.

Mi base es Access/VBA y SQL Server, y sobre ella he construido APIs, servicios en C#, aplicaciones para PDAs, integraciones con Hacienda (VeriFactu) y la implantación de Odoo 18. Trabajo con asistentes de IA para escribir código más rápido; el diseño, la revisión y la validación de todo lo que llega a producción son míos.

Estoy abierto a nuevas oportunidades en desarrollo y consultoría técnica (ERP, integraciones, Odoo), en la zona de Barcelona o en remoto.

---

### Proyectos

**Servicio de facturación VeriFactu** — C# · .NET · Odoo 18 · SQL Server · Docker · *en desarrollo*

Las facturas de la empresa salen de un SIF (sistema informático de facturación) en Access 97 que no se puede rehacer de un día para otro, y con VeriFactu tienen que llegar a Hacienda. Un servicio de Windows en C# las envía una a una, en cola, a Odoo 18 por XML-RPC, y el módulo de VeriFactu las remite a la AEAT. Después recoge los resultados y los guarda en SQL Server.

Además de enviarlas, cumple la normativa fiscal:

- Elige el impuesto correcto en Odoo según el país del cliente y el régimen fiscal, incluida una serie sin IVA (0 %)
- Trata suplidos y facturas simplificadas
- Genera rectificativas con su factura de referencia
- Respeta la numeración correlativa de cada serie y, si cae el servicio o el servidor de Odoo, comprueba y recupera las facturas huérfanas

Los criterios fiscales los he cerrado directamente con la gestoría, y las pruebas ya se ejecutan contra un entorno en Docker.

**Integración de expediciones con la central de transporte** — C# · .NET · multihilo · *en producción*

Aplicación de escritorio conectada al web service de la red de transporte, para grabar expediciones y seguir su trazabilidad.

- Entrada a mano, por drag and drop o con importación automática por temporizador (en directo o en diferido)
- Filtros de mapeo configurables desde la UI, según el formato del fichero
- Por capas, multihilo y con actualizaciones automáticas

En producción desde marzo de 2026 en cuatro equipos de la empresa y seis puestos de clientes, y creciendo.

**API de integración de pedidos** — PHP · SQL Server · MySQL · Firebase · *en producción*

Recibe los pedidos del ERP de un cliente (por cola) y del portal B2B de la empresa: valida los datos, controla el stock, calcula el coste del envío, los guarda y avisa a las PDAs del almacén. Funciona cada día. Creció a medida que hacía falta, y si la hiciera hoy la organizaría de otra forma.

**App de PDAs para el SGA** — C# · Xamarin.Forms · SQL Server · *en producción*

La usan los operarios en las PDAs para las salidas de mercancía: stock, ubicaciones, etiquetas y tracking. La hice yo solo en C# y Xamarin.Forms, sobre SQL Server. Empecé a desarrollarla en mis ratos entre 2022 y 2024, durante mi etapa de colaboración técnica externa.

**Implantación de Odoo 18** — Python · Odoo 18 · XML · *desde enero de 2026, en curso*

La implantación la empezó un agente externo; cuando esa relación terminó, la empresa decidió seguir con desarrollo propio y me tocó a mí, aprendiendo sobre la marcha. He personalizado contactos y productos con herencia de modelos y vistas. Hoy trabajo en paralelo con el proveedor actual del cloud de Odoo, que configura la parte fiscal y migra la contabilidad desde Sage, y con la gestoría, que marca los criterios fiscales.

**Mantenimiento y migración de sistemas heredados** — Access 97 · VBA · SQL Server · PHP · *en curso*

Mantengo código que no escribí yo. El SIF del anterior desarrollador, en Access 97: lo he leído y lo estoy pasando a Access actual con SQL Server (tablas espejo de las que tira VeriFactu), sin ampliarlo. Y el portal B2B, en PHP 5.6, con una versión nueva en PHP 8 mejor estructurada.

**SGA (sistema de gestión de almacén) a medida y orquestación** — Access/VBA · SQL Server · Python · *más de 15 años en producción*

Nació para ubicar productos y hoy es el motor logístico de la empresa: etiquetas con matrícula para ubicar, verificación de pedidos por EAN, matrículas y cantidades de bultos, asignación a transportes, stock, integración con un portal B2B (ODBC y MySQL) y cálculo de los costes que se facturan de los pedidos de la API. Desde 2025 importa pedidos por OCR para el departamento de transporte, con scripts en Python lanzados por cmd. Ahora valido un motor nuevo de tarifas de transporte que también genera las líneas de facturación; va en paralelo a VeriFactu y resuelve los suplidos, entre otros casos.

**[ERP de suministros informáticos](https://github.com/Dperez0209/erp-suministros-flask)** — Python · Flask · SQLAlchemy · MySQL · *código en preparación*

Proyecto personal de formación en Python: una aplicación web para gestionar productos, proveedores y usuarios con roles, que avisa cuando un producto baja de su stock mínimo.

> El código de los proyectos de la empresa no es público, pero cualquiera de ellos lo puedo explicar con detalle en una entrevista.

---

### Tecnologías

- **Principal:** VBA · Access · SQL Server · SQL
- **Uso habitual:** C# · .NET · PHP · Python
- **En proyectos concretos:** Xamarin.Forms · Flask · Odoo · Firebase · Docker
- **Herramientas:** Git · APIs REST / XML-RPC · asistentes de IA (Copilot, Claude) · Visual Studio Code · Visual Studio 2026

### Formación

- Programación en Python · Tokio School (2026)
- Cisco Networking Academy · Python Essentials 1
- Grado inferior de Electrónica Industrial · I.E.S. Estela Ibérica (1992)

### Idiomas

- Castellano y catalán: nativos · Inglés: nivel medio

---

### Contacto

Si crees que puedo encajar en tu equipo, escríbeme a [pereznavarrodaniel@gmail.com](mailto:pereznavarrodaniel@gmail.com). También tienes mi web en [dperez0209.github.io](https://dperez0209.github.io).
