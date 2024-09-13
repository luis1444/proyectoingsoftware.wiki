Campo | Información
-- | --
Autor | Sam
Nombre | Reservar vehículo
Descripción | El cliente selecciona un vehículo disponible y realiza una reserva, proporcionando los datos necesarios para la transacción.
Datos de entrada | ID del vehículo, nombre del cliente, apellido, correo electrónico, número de teléfono, dirección de entrega, forma de pago, datos de la tarjeta de crédito (si aplica), fecha de entrega deseada.
Datos de salida | Número de reserva, confirmación de la reserva, fecha estimada de entrega.
Actor | Cliente
Requerimiento base | Permitir que el cliente realice una reserva.
Precondiciones | El cliente debe estar registrado en el sistema y haber iniciado sesión, el vehículo seleccionado debe estar disponible.
Postcondiciones | Se crea una nueva reserva en el sistema con los datos proporcionados por el cliente. El estado de disponibilidad del vehículo se actualiza a "Reservado". El cliente recibe una confirmación de la reserva y podrá descargarla.
Mockup | N/A