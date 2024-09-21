**Identificacion**
---------------------------------------------
Campo | Información
-- | --
Autor | Sam
Nombre | Cancelar reserva
Descripción | El cliente solicita la cancelación de una reserva existente.
Datos de entrada | Número de reserva
Datos de salida | Confirmación de cancelación, reembolso (solo si aplica)
Actor | Cliente
Requerimiento base | Permitir que el cliente cancele una reserva.
Precondiciones | La reserva debe estar en estado "pendiente" o "confirmada".
Postcondiciones | La reserva se marca como cancelada en el sistema. Se inicia el proceso de reembolso si corresponde. El cliente recibe una notificación de cancelación.
Mockup | N/A

**Flujo**
----------------------

Actor | Sistema
-- | --
Accede a su lista de reservas | Muestra las reservas del cliente
Selecciona la reserva que desea cancelar | Verifica si la reserva está en estado "pendiente" o "confirmada"
Confirma la cancelación | 
  |Actualiza el estado de la reserva a "Cancelada"
Recibe la confirmación de cancelación |  



**Excepciones**
---------------------------------------
Paso| Solucion
--|--
El cliente intenta cancelar una reserva inexistente | Mostrar un mensaje indicando que no se encontró la reserva
Falla la conexión al intentar cancelar la reserva| Mostrar un mensaje de error de conexión