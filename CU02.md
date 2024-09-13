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