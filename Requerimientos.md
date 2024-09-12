Requerimientos
| Código| Descripción|  Rol |Usuario Funcional|
| ------------- | ------------- | -------|-------|
| RQ-1 | Permitir a los usuarios registrarse ingresando un nombre de usuario único y una contraseña. Además, deberán seleccionar su rol: Cliente, Concesionario Importador o Casa Matriz, lo que definirá las funcionalidades disponibles. Si alguno de los campos no cumple los requisitos, se mostrará un mensaje de error indicando el campo que necesita corrección. | Cliente   |Concesionario |
|RQ-2|Permitir a los usuarios registrados iniciar sesión ingresando su nombre de usuario y contraseña. Si las credenciales son correctas, se redirigirá al usuario al panel correspondiente a su rol. Si son incorrectas, se mostrará un mensaje de error. |Cliente    |Concesionario|
| RQ-3  | Poder buscar y visualizar vehículos disponibles filtrándolos por diferentes criterios como marca, modelo, año de fabricación, rango de precios, tipo de combustible y país de origen. |  Cliente |Concesionario|
| RQ-4 | Seleccionar un vehículo disponible en el catálogo y proceder a reservar su compra. El usuario podrá revisar las características del vehículo elegido, confirmar su disponibilidad y, tras seleccionarlo, completar la reserva proporcionando datos personales y de contacto. Una vez realizada la reserva, se generará un comprobante que confirmará la operación y el usuario podrá consultar el estado de la reserva en cualquier momento. |Cliente    | Concesionario|
| RQ-5 | Generar un comprobante la reserva realizada por el usuario, el cual incluirá la información del vehículo seleccionado, el monto de la reserva, la fecha y hora de la transacción, y los datos personales del cliente. Este comprobante podrá ser descargado o enviado por correo electrónico, proporcionando al cliente una confirmación oficial de su reserva. |Cliente    |Concesionario |
| RQ-6 | Consultar el estado actual de su reserva, incluyendo detalles sobre el progreso de la transacción y el estado del vehículo en proceso de importación o preparación. Además, el sistema mostrará la fecha estimada de entrega | Cliente   |Concesionario |
| RQ-7 | Poder asignar manualmente un vehículo específico del inventario a una reserva realizada. | Concesionario   | Concesionario|
| RQ-8 | Gestión de pagos  en cuotas para los vehículos reservados. | Concesionario   | Concesionario|
| RQ-9 |Poder consultar el historial de transacciones y reservas de cada cliente.  | Concesionario   | Concesionario|
| RQ-10 | Proceso para gestionar solicitudes de cancelación de reservas o devoluciones de dinero. |Concesionario    | Concesionario|
| RQ-11 | Conexión con proveedores de logística para coordinar la importación y entrega de vehículos. | Concesionario   | Concesionario|
| RQ-12 |  Registro y seguimiento de las garantías de cada vehículo vendido.|Casa Matriz    |Concesionario |
| RQ-13 | Generar reportes sobre las ventas y reservas realizadas por los concesionarios importadores. |Casa Matriz    |Concesionario |
| RQ-14 | Administración de campañas promocionales o descuentos para los vehículos. |Casa Matriz    |Concesionario |
| RQ-15 | Posibilidad de actualizar de manera centralizada las características, precios o disponibilidad de los vehículos. | Casa Matriz   |Concesionario |
|RQ-16|  Gestión de inspecciones y control de calidad antes de enviar los vehículos al concesionario importador.|Casa Matriz   |Concesionario |