**Identificacion**
---------------------------------------------

Campo | Información
-- | --
Autor | Sam
Nombre | Reservar vehículo
Descripción | El cliente selecciona un vehículo disponible y realiza una reserva, proporcionando los datos necesarios para la transacción.
Datos de entrada | ID del vehículo, nombre del cliente, apellido, correo electrónico, número de teléfono, dirección de entrega, forma de pago, fecha de entrega deseada.
Datos de salida | Número de reserva, confirmación de la reserva, fecha estimada de entrega.
Actor | Cliente
Requerimiento base | Permitir que el cliente realice una reserva.
Precondiciones | El cliente debe estar registrado en el sistema y haber iniciado sesión, el vehículo seleccionado debe estar disponible.
Postcondiciones | Se crea una nueva reserva en el sistema con los datos proporcionados por el cliente. El estado de disponibilidad del vehículo se actualiza a "Reservado". El cliente recibe una confirmación de la reserva y podrá descargarla.
Mockup | N/A


**Flujo**
-----------------------------------

Actor | Sistema
-- | --
Selecciona un vehículo disponible |  
Ingresa sus datos personales y la información de la reserva | Registra la reserva en el sistema
  | Envía la confirmación de la reserva al cliente
  | El concesionario revisa la reserva y verifica la disponibilidad del vehículo en el catálogo del fabricante
Recibe la confirmación de la reserva | Actualiza el estado del vehículo a "Reservado" si está disponible, o solicita al fabricante si no lo está

**Excepciones**
---------------------------------------
Paso| Solución
--|--
El cliente proporciona los datos incorrectos para una reserva | Marcar los campos donde estan los datos incorrectos, para que los vuelva a digitar de una manera correcta
