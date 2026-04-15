Ingeniero de RQ | Usuario Funcional | Revisado | Fecha
-- | -- | -- | --
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 02/17/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 02/19/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 02/24/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 02/3/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/5/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/10/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/12/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/17/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/19/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/17/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/24/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/26/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 03/31/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 04/02/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 04/07/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez | Si | 04/10/2026
Diego Alejandro Fernández Rodríguez | Diego Alejandro Fernández Rodríguez |  | 04/14/2026

## Requerimientos Funcionales

Código | Nombre | Descripción | Prioridad
-- | -- | -- | --
RF001 | Registro de usuarios | El sistema debe permitir el registro de usuarios según su rol (campesino, gobernación, empresa, persona natural). | Alta
RF002 | Inicio de sesión | El sistema debe permitir a los usuarios autenticarse mediante correo y contraseña. | Alta
RF003 | Gestión de roles | El sistema debe asignar y gestionar roles de usuario para controlar accesos. | Alta
RF004 | Gestión de perfil | El sistema debe permitir a los usuarios actualizar su información personal o institucional. | Alta
RF005 | Publicación de productos | El sistema debe permitir a los campesinos registrar productos agrícolas con sus características. | Alta
RF006 | Edición de productos | El sistema debe permitir modificar la información de los productos publicados. | Alta
RF007 | Eliminación de productos | El sistema debe permitir eliminar productos no disponibles. | Media
RF008 | Consulta de productos | El sistema debe mostrar un catálogo de productos disponibles. | Alta
RF009 | Filtrado de productos | El sistema debe permitir filtrar productos por ubicación, precio y categoría. | Alta
RF010 | Creación de pedidos | El sistema debe permitir a los usuarios crear pedidos de productos agrícolas. | Alta
RF011 | Cálculo de total de pedido | El sistema debe calcular automáticamente el valor total de los pedidos. | Alta
RF012 | Gestión de pedidos | El sistema debe permitir visualizar, actualizar y gestionar pedidos. | Alta
RF013 | Estados de pedido | El sistema debe manejar estados como pendiente, aceptado, rechazado, entregado. | Alta
RF014 | Compras institucionales | El sistema debe permitir a gobernaciones realizar compras a campesinos. | Alta
RF015 | Historial de pedidos | El sistema debe mostrar el historial de pedidos por usuario. | Alta
RF016 | Reportes de ventas | El sistema debe generar reportes sobre ventas realizadas. | Media
RF017 | Reportes por región | El sistema debe generar reportes por departamento y municipio. | Media
RF018 | Gestión de usuarios (admin) | El administrador debe poder visualizar y gestionar usuarios del sistema. | Alta
RF019 | Activación/desactivación de usuarios | El sistema debe permitir al administrador activar o bloquear usuarios. | Alta
RF020 | Auditoría del sistema | El sistema debe registrar acciones relevantes para trazabilidad. | Alta
RF021 | Gestión de ubicación | El sistema debe manejar departamentos y municipios asociados a usuarios y productos. | Alta
RF022 | Notificaciones | El sistema debe notificar cambios relevantes (pedidos, estados, etc.). | Media

## Requerimientos No funcionales
Código | Nombre | Descripción | Prioridad
-- | -- | -- | --
RNF001 | Usabilidad | El sistema debe ser intuitivo, fácil de usar y accesible para todo tipo de usuario. | Alta
RNF002 | Rendimiento | El sistema debe responder a las solicitudes en tiempos menores a 3 segundos. | Alta
RNF003 | Seguridad | El sistema debe proteger datos mediante autenticación segura (JWT, bcrypt). | Alta
RNF004 | Escalabilidad | El sistema debe soportar crecimiento en usuarios y datos sin afectar el rendimiento. | Media
RNF005 | Disponibilidad | El sistema debe estar disponible al menos el 99% del tiempo. | Media
RNF006 | Compatibilidad | El sistema debe ser compatible con navegadores modernos. | Alta
RNF007 | Responsividad | El sistema debe adaptarse a dispositivos móviles, tablets y escritorio. | Alta
RNF008 | Mantenibilidad | El código debe ser estructurado y fácil de mantener. | Alta
RNF009 | Integridad de datos | El sistema debe garantizar la consistencia de la información almacenada. | Alta
RNF010 | Control de errores | El sistema debe manejar errores de forma controlada y mostrar mensajes claros. | Alta
RNF011 | Auditoría | El sistema debe registrar eventos importantes para seguimiento. | Media
RNF012 | Interfaz moderna | El sistema debe tener un diseño moderno usando TailwindCSS. | Media